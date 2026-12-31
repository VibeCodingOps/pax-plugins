# 중요한 작업 전에 다시 인증하기 (재인증)

급여 확정·대량 내보내기·계좌 변경처럼 **되돌리기 어려운 작업 직전에** 로그인한 사람을 다시 확인하는 기능이다. pable studio 가 회사 Microsoft 계정으로 다시 인증시키고 결과를 서명된 토큰으로 준다.
"확정하기 전에 다시 로그인하게 해 줘"·"한 번 더 인증받게 해 줘"·"이 버튼은 2단계 인증을 거치게 해 줘"·"패스키로 확인하게 해 줘" 요청이면 이 문서대로 한다.

- 🚫 앱에 비밀번호 입력칸·인증번호·패스키(WebAuthn) 등록 화면을 만들지 마라. Microsoft 로 직접 보내는 코드도 만들지 마라 — 언제나 pable studio 를 거친다.
- 🚫 사용자가 요청하지 않은 작업에 미리 넣지 마라. 로그인·조회 화면에는 쓰지 않는다.
- 코드는 `sso-v2.md` 의 로그인 레시피가 **이미 들어 있는 앱**에만 더한다. `ssoProtocol: 'v1'` 앱은 만들지 말고 "pable studio 로그인을 새로 연결해야 쓸 수 있어요"라고 안내한다(`registration.md`).

## 진행 순서

1. **수준을 정한다** — 사용자 말에 2단계 인증·패스키·회사 정책이 있으면 `strong`, 아니면 `reauth`. 애매하면 질문은 하나만:
   "로그인만 다시 확인할까요, 회사가 정한 2단계 인증까지 요구할까요?"

   | 값 | 뜻 | 먼저 필요한 것 |
   |---|---|---|
   | `reauth` | 회사 계정으로 다시 로그인했다 | pable studio 의 재인증 기능이 켜져 있다 |
   | `strong` | 다시 로그인 + 회사가 정한 정책을 충족했다(2단계 인증 기록 포함) | 위 + 회사 관리자가 회사 관리 › **회사 정책 인증**을 켰다 |

2. **작업 이름을 정한다** — `payroll.confirm:2026-12` 처럼 `동작:대상`. 인증 결과는 이 작업에만, 인증한 때부터 5분 동안 쓰인다.
   영문·숫자·`.` `_` `:` `-` 로 100자까지다. 대상은 **DB 의 id** 로 적는다 — 한글·이메일·띄어쓰기를 넣으면 오류가 난다(`export.bulk:sales`, `account.change:8f2c…`).
3. 아래 파일 둘을 만들고 콜백과 로그아웃에 몇 줄을 더한다. **경로를 바꾸지 마라** — 돌아오는 주소는 로그인과 같은 `/auth/sso/callback` 만 등록돼 있다.
4. 그 작업의 **서버 코드**(server action·쓰기 라우트) 첫 줄에서 `requireStepUp()` 을 부른다. 버튼을 숨기거나 화면에서만 확인하는 것은 보호가 아니다.
   **한 번만 되어야 하는 작업**(확정·송금·발송)은 앱 DB 가 막는다 — 상태를 조건으로 바꾸고(`status = 'draft'` 인 것만) 바뀐 줄이 없으면 '이미 처리됨'이다. 재인증은 5분 안에 같은 작업을 다시 하는 것까지 막지 않는다.
5. 완료 보고에 아래 "사용자에게 전할 말"을 붙인다. 켜졌는지 AI 가 확인하는 도구는 없다.

## 코드

### `lib/step-up.ts`

```ts
/**
 * 중요한 작업 전에 다시 인증하기 — 서버 전용. 로그인과 같은 콜백(/auth/sso/callback)을 쓴다.
 * 시작: app/auth/sso/step-up/route.ts · 끝: 콜백이 부르는 finishStepUp() · 확인: 작업의 서버 코드가 부르는 requireStepUp()
 */
import { createHash } from 'node:crypto'
import { cookies } from 'next/headers'
import { NextRequest, NextResponse } from 'next/server'
import { COOKIE_NAME, cookieOptions, getSession, portalPost, readTokens, sameValue, seal, TX_PATH, unseal, verifyAccessToken, type Session } from '@/lib/sso'
import { requireLiveSession } from '@/lib/portal-token'

/** reauth = 다시 로그인 · strong = 다시 로그인 + 회사가 정한 정책(2단계 인증 포함) */
export type StepUpLevel = 'reauth' | 'strong'
export const PROOF_COOKIE = `${COOKIE_NAME}_su` // 다시 인증한 결과 — 암호화되어 있다
const PROOF_TTL = 300 // 실제로 인증한 시각부터 5분
export const STEP_UP_STATE_PREFIX = 'su.' // 로그인의 state(base64url)에는 점이 없다 — 어느 쪽이 돌아왔는지 이것으로 가른다
const ACTION_RE = /^[A-Za-z0-9][A-Za-z0-9._:-]{0,99}$/

export function isStepUpLevel(v: unknown): v is StepUpLevel {
  return v === 'reauth' || v === 'strong'
}
export function isStepUpAction(v: unknown): v is string {
  return typeof v === 'string' && ACTION_RE.test(v)
}
/** 쓸 수 없는 이름이면 개발할 때 바로 드러나게 던진다 — 그대로 두면 다시 인증하러 갈 수 없어 그 작업이 영영 막힌다 */
function checkAction(action: string): void {
  if (!isStepUpAction(action)) throw new Error('재인증 작업 이름은 영문·숫자·. _ : - 로 100자까지다(대상은 DB id 로)')
}

/** 진행 중(20분) 쿠키 — 요청마다 이름이 달라 두 탭에서 함께 해도 서로 지우지 않는다 */
export function stepUpTxCookie(state: string): string {
  return `${COOKIE_NAME}_sutx_${createHash('sha256').update(state).digest('hex').slice(0, 12)}`
}

/** 돌아갈 화면 — 이 앱 안의 경로만. 밖으로 나가는 주소(`//…`·`/\…`·https://…)면 첫 화면. 길면 검색 조건을 뺀다(쿠키는 4KB 까지다) */
export function safeReturnTo(raw: string | null, origin: string): string {
  if (!raw || !raw.startsWith('/')) return '/'
  try {
    const u = new URL(raw, origin)
    // 정리한 뒤의 경로도 본다 — `/a/..//evil.com` 은 `//evil.com` 이 되어 밖으로 나간다
    const inside = u.origin === origin && !u.pathname.startsWith('//') && !u.pathname.startsWith('/auth/')
    if (!inside || u.pathname.length > 500) return '/'
    return u.pathname.length + u.search.length <= 1000 ? `${u.pathname}${u.search}` : u.pathname
  } catch {
    return '/'
  }
}

/** 화면이 보여 줄 고정 코드(주소의 `step_up`) — pable studio 가 준 글은 옮기지 않는다 */
type StepUpResult = 'done' | 'cancelled' | 'mismatch' | 'policy' | 'off' | 'not_configured' | 'expired' | 'network' | 'unavailable' | 'failed'

function stepUpError(error: string, description: string | null): StepUpResult {
  if (description === 'user_cancelled') return 'cancelled'
  if (description === 'account_mismatch') return 'mismatch'
  if (description === 'policy_not_met') return 'policy'
  if (description === 'step_up_disabled') return 'off'
  if (description === 'strong_not_configured') return 'not_configured'
  if (description === 'network_restricted') return 'network'
  return error === 'temporarily_unavailable' ? 'unavailable' : 'failed'
}

/**
 * 콜백에서 맨 먼저 부른다 — 이 앱이 시작한 재인증이 돌아온 것이면 끝내고 응답을, 아니면(보통 로그인) null 을 돌려준다.
 * 🚫 앱 세션·토큰 쿠키를 바꾸지 않는다: 취소하거나 실패해도 로그인은 그대로고, 이 토큰의 role 로 세션을 고치지 않는다.
 */
export async function finishStepUp(req: NextRequest): Promise<NextResponse | null> {
  const q = req.nextUrl.searchParams
  const state = q.get('state') ?? ''
  if (!state.startsWith(STEP_UP_STATE_PREFIX)) return null
  const txCookie = stepUpTxCookie(state)
  const tx = await unseal(req.cookies.get(txCookie)?.value)
  // 20분이 지났거나 이미 끝난 주소를 다시 열었다 — 로그인은 살아 있으니 /login 으로 보내지 않는다
  if (!tx || tx.kind !== 'step_up_tx' || !sameValue(tx.state, state)) return NextResponse.redirect(new URL('/?step_up=expired', req.url))
  const back = (result: StepUpResult) => {
    const to = new URL(safeReturnTo(typeof tx.returnTo === 'string' ? tx.returnTo : null, req.nextUrl.origin), req.url)
    to.searchParams.set('step_up', result)
    const res = NextResponse.redirect(to)
    res.cookies.set(txCookie, '', cookieOptions(0, TX_PATH))
    return res
  }
  const error = q.get('error')
  if (error) return back(stepUpError(error, q.get('error_description')))
  const code = q.get('code')
  if (!code || typeof tx.verifier !== 'string' || typeof tx.redirectUri !== 'string') return back('failed')

  let exchanged: Awaited<ReturnType<typeof portalPost>>
  try {
    // service_session_id 를 보내지 않는다 — 보내면 로그인 유지 토큰이 새로 나와 지금 로그인의 갱신이 끊긴다
    exchanged = await portalPost('/api/sso/token', {
      grant_type: 'authorization_code', code, redirect_uri: tx.redirectUri, code_verifier: tx.verifier,
    })
  } catch {
    return back('unavailable')
  }
  if (exchanged.status === 503) return back('unavailable')
  if (exchanged.status !== 200) return back(exchanged.body.error_description === 'network_restricted' ? 'network' : 'failed')
  let payload: Awaited<ReturnType<typeof verifyAccessToken>>
  try {
    payload = await verifyAccessToken(exchanged.body.access_token) // ES256 · iss · aud · 만료
  } catch {
    return back('failed')
  }

  // 주소에 붙인 요청은 사용자가 지울 수 있다 — 토큰에 적힌 값만 믿는다
  const [session, tokens] = await Promise.all([getSession(), readTokens()])
  if (!session || payload.sub !== session.portal_sub || payload.sub !== tx.sub) return back('mismatch')
  if (!tokens || tokens.sub !== session.portal_sub) return back('failed')
  if (payload.acr !== tx.level) return back('failed') // 다시 인증하지 않은 보통 로그인 토큰에는 acr 가 없다
  // 실제로 인증한 시각부터 5분 — 토큰을 받은 때부터 세면 주소를 고쳐 옛 인증을 가져온 사람에게 시간이 더 생긴다
  const left = typeof payload.auth_time === 'number' ? payload.auth_time + PROOF_TTL - Math.floor(Date.now() / 1000) : 0
  if (left <= 0 || left > PROOF_TTL + 60) return back('failed')

  const res = back('done')
  res.cookies.set(
    PROOF_COOKIE,
    // sid = 지금 로그인. 로그아웃하고 다시 로그인하면 달라져 이 결과를 쓰지 못한다(공용 PC)
    await seal({ kind: 'step_up_proof', sub: payload.sub, sid: tokens.sid, action: tx.action, level: tx.level }, left),
    cookieOptions(left),
  )
  return res
}

/**
 * 중요한 작업의 서버 코드 첫 줄에서 부른다. ok 가 아니면 작업을 하지 않는다.
 * step_up_required = 다시 인증해야 한다(화면이 stepUpHref 로 보낸다) · 나머지는 requireLiveSession 과 같다.
 * action 은 화면이 보낸 이름을 그대로 쓰지 말고 **서버가 아는 대상**으로 만든다(`payroll.confirm:${month}`).
 */
export async function requireStepUp(action: string, level: StepUpLevel): Promise<
  { ok: true; session: Session } | { ok: false; error: 'step_up_required' | 'sso_required' | 'unavailable' | 'dev_bypass' }
> {
  checkAction(action)
  const live = await requireLiveSession({ grantsPermission: true }) // 가짜 로그인이면 거절 — 미리보기에서 중요한 작업이 실행되지 않게
  if (!live.ok) return live
  const [proof, tokens] = await Promise.all([unseal((await cookies()).get(PROOF_COOKIE)?.value), readTokens()])
  const fits = proof?.kind === 'step_up_proof' && proof.sub === live.session.portal_sub && proof.action === action
    && tokens !== null && proof.sid === tokens.sid // 다시 인증한 그 로그인에서만
    && (proof.level === level || proof.level === 'strong') // 회사 정책 인증은 다시 로그인을 포함한다
  return fits ? live : { ok: false, error: 'step_up_required' }
}

/** 작업을 마친 뒤 부른다(server action·라우트) — 같은 작업을 또 하려면 다시 인증하게. 동시에 두 번 누른 것까지 막지는 못한다(그건 앱 DB 가 막는다) */
export async function clearStepUp(): Promise<void> {
  ;(await cookies()).set(PROOF_COOKIE, '', cookieOptions(0))
}

/** 다시 인증하러 갈 주소 — 서버에서 만들어 화면에 넘긴다 */
export function stepUpHref(action: string, level: StepUpLevel, returnTo: string): string {
  checkAction(action)
  return `/auth/sso/step-up?${new URLSearchParams({ action, level, returnTo }).toString()}`
}

```

### `app/auth/sso/step-up/route.ts`

```ts
import { randomBytes } from 'node:crypto'
import { NextRequest, NextResponse } from 'next/server'
import { CLIENT_ID, cookieOptions, getSession, isConfigured, isDevBypass, pkceChallenge, PORTAL_ORIGIN, seal, TX_PATH } from '@/lib/sso'
import { isStepUpAction, isStepUpLevel, safeReturnTo, STEP_UP_STATE_PREFIX, stepUpTxCookie } from '@/lib/step-up'

/** 다시 인증 시작 — 지금 로그인한 그 사람을 pable studio 로 보낸다. 돌아오면 콜백이 returnTo 로 돌려보낸다 */
export async function GET(req: NextRequest) {
  const q = req.nextUrl.searchParams
  const returnTo = safeReturnTo(q.get('returnTo'), req.nextUrl.origin)
  const [action, level] = [q.get('action'), q.get('level')]
  const session = await getSession()
  // 로그인하지 않았거나(그 화면이 로그인을 시작한다) 가짜 로그인·설정 없음이면 다시 인증할 수 없다
  if (!session || isDevBypass() || !isConfigured() || !PORTAL_ORIGIN) return NextResponse.redirect(new URL(returnTo, req.url))
  if (!isStepUpAction(action) || !isStepUpLevel(level)) return new NextResponse('잘못된 요청입니다.', { status: 400 })

  const state = `${STEP_UP_STATE_PREFIX}${randomBytes(32).toString('base64url')}`
  const verifier = randomBytes(32).toString('base64url')
  const redirectUri = `${req.nextUrl.origin}/auth/sso/callback`
  const url = new URL('/auth/service-account', PORTAL_ORIGIN)
  url.search = new URLSearchParams({
    client_id: CLIENT_ID,
    redirect_uri: redirectUri,
    mode: 'login',
    state,
    code_challenge: pkceChallenge(verifier),
    code_challenge_method: 'S256',
    login_hint: session.portal_sub, // 필수 — 다른 사람으로는 통과하지 않는다
    acr_values: level,
    prompt: 'login', // 이 작업을 위해 반드시 다시 인증
  }).toString()
  const res = NextResponse.redirect(url)
  res.cookies.set(
    stepUpTxCookie(state),
    await seal({ kind: 'step_up_tx', state, verifier, redirectUri, sub: session.portal_sub, action, level, returnTo }, 1200),
    cookieOptions(1200, TX_PATH),
  )
  return res
}
```

### `app/auth/sso/callback/route.ts` — 두 줄을 더한다

`import { finishStepUp } from '@/lib/step-up'` 를 더하고, `GET` 의 **첫 줄**에 넣는다. 나머지 로그인 코드는 그대로 둔다.

```ts
export async function GET(req: NextRequest) {
  // 다시 인증하고 돌아온 것이면 여기서 끝낸다 — 로그인 세션은 건드리지 않는다
  const stepUp = await finishStepUp(req)
  if (stepUp) return stepUp
```

### `app/auth/logout/route.ts` — 한 줄을 더한다

`import { PROOF_COOKIE } from '@/lib/step-up'` 를 더하고, 다른 쿠키를 지우는 줄 옆에 넣는다.

```ts
  res.cookies.set(PROOF_COOKIE, '', cookieOptions(0)) // 다시 인증한 결과도 함께 지운다
```

### 작업에 붙이기 (예 — 급여 확정)

```ts
// app/payroll/actions.ts
'use server'
import { clearStepUp, requireStepUp, stepUpHref } from '@/lib/step-up'

export async function confirmPayroll(month: string) {
  if (!/^\d{4}-\d{2}$/.test(month)) return { error: 'invalid' as const }
  const action = `payroll.confirm:${month}`
  const live = await requireStepUp(action, 'strong')
  if (!live.ok) {
    return live.error === 'step_up_required'
      ? { error: live.error, href: stepUpHref(action, 'strong', `/payroll/${month}`) }
      : { error: live.error }
  }
  if (live.session.role !== 'owner') return { error: 'forbidden' as const } // 다시 인증은 권한을 주지 않는다 — 권한은 따로 본다
  // ← 앱의 DB 클라이언트로. 아직 확정하지 않은 것만 바꾼다 — 동시에 두 번 눌러도 한 번만 된다
  const { data } = await db.from('payrolls').update({ status: 'confirmed' })
    .eq('month', month).eq('tenant_id', live.session.tenant_id).eq('status', 'draft').select('id')
  if (!data?.length) return { error: 'already_done' as const }
  await clearStepUp()
  return { ok: true as const }
}
```

화면은 `step_up_required` 를 받으면 "이 작업은 다시 인증해야 해요" 확인 창을 보이고, [다시 인증하기]를 누르면 `window.location.assign(href)` 로 보낸다.
돌아온 화면은 주소의 `step_up` 을 읽어 아래 문구를 한 번 보이고, `done` 이면 사용자가 **버튼을 다시 누르게** 한다.
첫 화면(`/`)으로 돌아오는 일도 있으니(`expired`) 문구는 여러 화면이 함께 쓰는 자리(레이아웃의 알림)에서 보인다.

| `step_up` | 화면 문구 |
|---|---|
| `done` | "인증했어요. 5분 안에 확정을 눌러 주세요." |
| `cancelled` | "인증을 취소했어요." |
| `mismatch` | "앱에 로그인한 계정과 같은 계정으로 인증해 주세요." |
| `policy` | "회사 정책을 충족하지 못했어요. 회사 IT 담당자에게 문의해 주세요." |
| `off` | "재인증이 꺼져 있어요. pable studio 관리자에게 켜 달라고 요청해 주세요." |
| `not_configured` | "회사 정책 인증이 아직 꺼져 있어요. 회사 관리자에게 켜 달라고 요청해 주세요." |
| `expired` | "인증 시간이 지났어요. 하던 화면에서 다시 눌러 주세요." |
| `network` | "사내망에서만 할 수 있어요." |
| `unavailable` · `failed` | "지금은 인증을 확인할 수 없어요. 잠시 뒤 다시 시도해 주세요." |

## 지킬 것

- 🚫 `done` 으로 돌아왔다고 **자동으로 실행하지 마라**. 주소의 `step_up=done` 은 누구나 붙일 수 있는 안내용 값이고, 판단은 `requireStepUp()` 만 한다.
- 🚫 실패·취소에 로그아웃시키거나 `/login` 으로 보내지 마라. 하던 화면에 그대로 둔다.
- 떠나기 전에 작성 중이던 내용을 저장한다 — 화면이 통째로 이동한다. 저장 키에는 `portal_sub` 를 넣는다(`sso-v2.md` 규칙 14).
- **돌아오지 않을 수도 있다** — 회사 정책에 막히면 Microsoft 화면에서 끝난다. 사용자가 뒤로 와서 다시 누를 수 있게 버튼을 살려 둔다.
- 재인증 결과를 앱 세션(`signSession`)에 넣지 마라. 1시간 동안 남아 다른 작업까지 통과한다.
- `strong` 은 "방금 2단계 인증을 했다"가 아니라 "방금 로그인했고 회사 정책을 충족했다"는 뜻이다. 사용자에게도 그렇게 설명한다.
- PAX 미리보기·가짜 로그인에서는 `dev_bypass` 로 거절된다. "실제로 로그인한 배포 주소에서 해 주세요"로 안내한다.

## 사용자에게 전할 말

- 공통: "이 기능은 pable studio에서 **재인증**이 켜져 있어야 동작해요. 버튼을 눌렀을 때 '재인증이 꺼져 있어요'가 나오면 pable studio 관리자에게 켜 달라고 요청해 주세요. 켜면 앱을 고치지 않아도 바로 돼요."
- `strong` 이면 더한다: "회사 관리자가 pable studio의 회사 관리 › **회사 정책 인증**에서 회사 정책을 연결해야 해요. 정책은 회사 IT 담당자가 Microsoft Entra에서 만들어요."

## 확인

- [ ] 버튼을 누르면 다시 인증하는 화면이 나오고, 돌아와 다시 누르면 실행된다
- [ ] 취소하면 로그인이 유지된 채 하던 화면으로 돌아온다
- [ ] 주소에 `?step_up=done` 을 직접 붙이고 누르면 실행되지 않는다
- [ ] 한 대상으로 인증한 뒤 다른 대상(다른 달)을 누르면 다시 인증을 요구한다
- [ ] 실행한 뒤 한 번 더 누르면 다시 인증을 요구하거나 '이미 처리됨'이 나온다 · 한 번만 되어야 하는 작업은 DB 조건으로도 막았다
- [ ] 다시 인증한 뒤 로그아웃하고 다시 로그인하면, 5분 안이어도 다시 인증을 요구한다
