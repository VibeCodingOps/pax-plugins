# 사내 허브 — 코드 레시피

전제: 앱에 회사 계정 로그인이 있고 `lib/portal-token.ts` 의 `getAccessToken()` 과 `lib/sso.ts` 의 `getSession()` 을 쓸 수 있다(없으면 `pax-sso` 스킬부터). 설정값 `PAX_HUB_URL` 이 들어 있다(SKILL.md 규칙 1).

실제 중계 서버를 상대로 확인한 모양이다(2026-11-15 `@supabase/supabase-js` 2.100, 2026-12-27 2.112 와 2.121 — 읽기·건수·넣기·고치기·지우기·`single`·`maybeSingle`, 오류가 `error.code` 로 오는 것, 토큰을 요청마다 새로 받는 것, 실패해도 한 번만 부르는 것).

## 파일

| 파일 | 내용 |
|---|---|
| `lib/hub.ts` | `hubClient()` — 요청마다 새 클라이언트 · `hubTry()` · `hubMe()` · `hubMessage()` · `hubWriteMessage()` · `hubRef()` |
| `app/api/<기능>/route.ts` | 허브를 읽고 쓰는 라우트(브라우저는 이 라우트만 부른다) |
| 화면 | 서버 컴포넌트에서 바로 읽거나, 클라이언트 컴포넌트가 위 라우트를 `fetch` |

`package.json` 의 `dependencies` 에 `"@supabase/supabase-js": "^2.112.0"` 이상이 있어야 한다(이미 있고 더 낮으면 올린다). 2.102 부터 읽기가 실패하면 라이브러리가 스스로 세 번 더 부르고, 허브가 멈춰 있으면 화면이 몇 분 기다린다. 그것을 끄는 `db.retry` 가 2.112 에서 생겼다.

## `lib/hub.ts`

```ts
/**
 * 사내 허브 — 서버 전용. 'use client' 파일·middleware 에서 import 하지 않는다.
 * (`import 'server-only'` 는 넣지 않는다 — PAX 미리보기가 그 패키지를 찾지 못해 화면이 깨진다. 이 주석이 그 자리다.)
 * 허브는 로그인한 사람의 회사 계정 토큰으로만 열린다. 볼 수 있는 행은 사람마다 다르다.
 *  - 클라이언트를 모듈 전역에 두지 않는다(요청마다 hubClient() 를 부른다) — 전역에 두면 A 의 데이터가 B 에게 간다
 *  - 응답을 캐시하지 않는다(cache: 'no-store')
 *  - 토큰을 브라우저로 내려보내지 않는다
 */
import { createClient, type SupabaseClient } from '@supabase/supabase-js'
import { headers } from 'next/headers'
import { getAccessToken } from '@/lib/portal-token'
import { getSession } from '@/lib/sso'

/** 입구 주소 — 끝에 빗금이 붙어 있어도 뒤에 경로를 붙일 수 있게 뗀다 */
const hubUrl = () => (process.env.PAX_HUB_URL ?? '').trim().replace(/\/+$/, '')

/** 허브 응답을 기다리는 시간 — 회사 경계 장비가 연결만 받고 답이 없을 때 화면이 함수 제한 시간까지 멈춰 있지 않게 */
const HUB_TIMEOUT_MS = 10_000

/**
 * 이 요청을 보낸 사람의 접속 주소 — 허브의 접근 기록에 남는다. 허브는 이 서버의 주소만 볼 수 있어, 사람이 어디서 접속했는지는 앱이 알려 줘야 한다.
 * 앞단(Vercel)이 채우는 x-real-ip 만 읽는다 — x-forwarded-for 는 브라우저가 지어낼 수 있다. 없으면 보내지 않는다(요청은 그대로 된다).
 */
async function callerHeaders(): Promise<Record<string, string>> {
  const ip = (await headers()).get('x-real-ip')?.trim()
  return ip ? { 'X-Hub-Client-IP': ip } : {}
}

export type HubBlocked =
  | 'not_configured' // PAX_HUB_URL 이 없다
  | 'login_required' // 다시 로그인해야 한다
  | 'unavailable' // 회사 계정 확인이 잠시 안 된다
  | 'preview' // 미리보기·로컬(가짜 로그인) — 회사 토큰이 없다
  | 'other_company' // 이 서비스를 공유받아 쓰는 다른 회사 사용자

export type HubHandle = { ok: true; hub: SupabaseClient } | { ok: false; reason: HubBlocked }

type HubGate = { ok: true; url: string; token: string } | { ok: false; reason: HubBlocked }

/**
 * 허브를 부르기 전의 판정 — hubClient·hubMe 가 같이 쓴다.
 * 이 판정을 지나지 않은 요청은 허브로 나가지 않는다(토큰을 사내 입구로 보내기 전에 여기서 거른다).
 */
async function hubGate(): Promise<HubGate> {
  const url = hubUrl()
  if (!url) return { ok: false, reason: 'not_configured' }
  const session = await getSession()
  if (!session) return { ok: false, reason: 'login_required' }
  const token = await getAccessToken()
  if (!token.ok) return { ok: false, reason: token.reason === 'dev_bypass' ? 'preview' : token.reason }
  // 허브는 이 서비스를 만든 회사의 구성원만 받는다 — 공유받아 쓰는 회사의 사용자는 다시 로그인해도 열리지 않는다
  if (session.is_owner_tenant === false) return { ok: false, reason: 'other_company' }
  return { ok: true, url, token: token.token }
}

/** 요청마다 부른다. 돌려받은 hub 는 그 요청 안에서만 쓴다. */
export async function hubClient(): Promise<HubHandle> {
  const gate = await hubGate()
  if (!gate.ok) return gate
  const hub = createClient(gate.url, 'unused', {
    // 요청마다 불린다 — 60초짜리 토큰을 그때그때 받는다(getAccessToken 이 끝나기 전 것은 다시 쓴다)
    accessToken: async () => {
      const t = await getAccessToken()
      return t.ok ? t.token : ''
    },
    auth: { persistSession: false, autoRefreshToken: false, detectSessionInUrl: false },
    // 라이브러리가 스스로 다시 부르지 않게 — 켜져 있으면 허브가 멈춘 동안 읽기 하나가 몇 분을 기다린다
    db: { retry: false },
    // 캐시하지 않고, 답이 없으면 HUB_TIMEOUT_MS 뒤에 끊는다(끊기면 error 로 돌아온다 — 읽기는 hubMessage, 쓰기는 hubWriteMessage 가 안내한다)
    global: {
      headers: await callerHeaders(),
      fetch: (input, init) => fetch(input, { ...init, cache: 'no-store', signal: init?.signal ?? AbortSignal.timeout(HUB_TIMEOUT_MS) }),
    },
  })
  return { ok: true, hub }
}

/** 토큰이 막 끝난 순간에 걸리면 한 번만 다시 한다(401 은 실행되지 않은 요청이라 쓰기도 안전하다). */
export async function hubTry<T extends { error: { code?: string } | null }>(run: () => PromiseLike<T>): Promise<T> {
  const first = await run()
  if (first.error?.code !== 'hub_unauthenticated') return first
  return await run()
}

export type HubMe = {
  /** 내 번호 — 주인 칸에 들어 있는 값과 같다. '내 …' 화면의 조건에 쓴다 */
  oid: string
  service: 'allowed' | 'pending' | 'blocked'
  person: 'active' | 'blocked' | null
  /** 이름과 관리자 여부는 민감 등급 서비스에만 온다 — 클라우드 앱에는 보통 id 와 primary 뿐이다(부서 이름은 hub_org_units 데이터셋에서 읽는다) */
  units: { id: string; primary: boolean; name?: string; manager?: boolean }[]
  /** 이 서비스로 쓸 수 있는 데이터셋. read·write 는 범위 묶음: all(전체) · unit(내 부서와 아래 부서) · own(본인 것) */
  datasets: {
    key: string
    read: string[]
    write: string[]
    ownerColumn: string | null
    unitColumn: string | null
    // 아래 넷은 허브가 알려 줄 때만 온다(없으면 해당하지 않는다)
    title?: string
    ownerSettable?: boolean // 넣을 때 주인 칸을 보내야 한다
    personData?: boolean // 한 번에 한 사람의 것만 다룬다
    ownerPseudo?: boolean // 주인 칸이 가명이다 — 내 번호로 거를 수 없다
  }[]
  /** 내가 맡은 업무의 확인 상태와 그 업무로 열리는 데이터셋. waiting 이면 사내 허브 관리자가 확인하기 전이다. 허브가 알려 줄 때만 온다 */
  duties?: { id: string; state: 'waiting' | 'confirmed' | 'closed'; datasets?: string[] }[]
  /** 사람 권한은 있는데 등급 때문에 막힌 데이터셋 — 읽기 · 쓰기 */
  gradeBlocked?: string[]
  writeBlocked?: string[]
}

/** 허브의 거절 — code 로 가른다. 까닭(reason)과 요청 번호(requestId)는 허브가 줄 때만 있다 */
type HubProblem = { code?: string; reason?: string; requestId?: string }

export type HubMeResult = ({ ok: true } & HubMe) | { ok: false; problem: HubBlocked | HubProblem | null }

/**
 * 지금 로그인한 사람의 번호와, 이 서비스로 무엇을 할 수 있는지.
 * 실패하면 problem 을 그대로 hubMessage 에 넘긴다 — 로그인이 끝난 것과 잠시 안 되는 것은 안내가 다르다.
 */
export async function hubMe(): Promise<HubMeResult> {
  const first = await askMe()
  const expired = !first.ok && typeof first.problem === 'object' && first.problem?.code === 'hub_unauthenticated'
  return expired ? await askMe() : first // 토큰이 막 끝난 순간이면 한 번만 다시
}

async function askMe(): Promise<HubMeResult> {
  const gate = await hubGate()
  if (!gate.ok) return { ok: false, problem: gate.reason }
  try {
    const res = await fetch(`${gate.url}/v1/me`, {
      headers: { Authorization: `Bearer ${gate.token}`, ...(await callerHeaders()) },
      cache: 'no-store',
      signal: AbortSignal.timeout(HUB_TIMEOUT_MS),
    })
    const body = (await res.json()) as { oid?: string; hub?: Omit<HubMe, 'oid'> } & HubProblem
    if (res.ok && body.hub && typeof body.oid === 'string') return { ok: true, ...body.hub, oid: body.oid }
    return { ok: false, problem: { code: body.code, reason: body.reason, requestId: body.requestId } }
  } catch {
    return { ok: false, problem: null } // 답을 받지 못했다
  }
}

const BLOCKED_MESSAGE: Record<HubBlocked, string> = {
  not_configured: '사내 허브 주소가 아직 설정되지 않았어요.',
  login_required: '다시 로그인해 주세요.',
  unavailable: '회사 계정을 잠시 확인하지 못했어요. 잠시 뒤 다시 시도해 주세요.',
  preview: '미리보기에서는 사내 허브 데이터를 볼 수 없어요. 배포된 앱에서 회사 계정으로 로그인하면 보여요.',
  other_company: '이 데이터는 이 서비스를 만든 회사 구성원만 볼 수 있어요.',
}

const UNREACHABLE = '사내 허브에 연결할 수 없어요. 잠시 뒤 다시 시도하고, 계속 그러면 사내 허브 관리자에게 알려 주세요.'
/** 부르는 코드를 고쳐야 하는 것 — 사용자가 다시 해도 같다 */
const FIX_CODE = '이 요청은 처리할 수 없어요. 이 서비스를 만든 분에게 알려 주세요.'
const BAD_VALUE = '넣은 값이 맞지 않아요.'

/** 까닭이 함께 오면 그것으로 말한다. 여기 없는 까닭은 CODE_MESSAGE 로 간다 */
const REASON_MESSAGE: Record<string, string> = {
  service: '이 서비스에 아직 허용되지 않은 데이터이니 사내 허브 관리자에게 요청해 주세요.',
  read_only: '이 데이터는 보기만 할 수 있어요.',
  duty_waiting: '사내 허브 관리자가 담당 업무를 확인하면 열려요. 확인 목록에는 이미 올라가 있어요.',
  duty_unknown: '이 데이터를 볼 권한이 없어요. 이 업무를 맡고 있다면 이 서비스를 만든 분에게 알려 주세요.',
}

/** "잠시 뒤 다시"는 잠깐의 문제에만 쓴다 — 나머지는 다시 해도 같다 */
const CODE_MESSAGE: Record<string, string> = {
  hub_unauthenticated: '다시 로그인해 주세요.',
  hub_service_pending: '사내 허브 관리자가 이 서비스를 허용하면 쓸 수 있어요.',
  hub_service_blocked: '사내 허브 이용이 막혀 있으니 사내 허브 관리자에게 문의해 주세요.',
  hub_person_blocked: '사내 허브 이용이 막혀 있으니 사내 허브 관리자에게 문의해 주세요.',
  hub_no_permission: '이 데이터를 볼 권한이 없으니 사내 허브 관리자에게 요청해 주세요.',
  hub_forbidden: '이 작업을 할 권한이 없으니 사내 허브 관리자에게 문의해 주세요.',
  // 등급 — 사내 허브 관리자가 예외를 승인하거나 따로 허용해야 풀린다
  hub_grade_denied: '회사가 아직 승인하지 않았거나 승인 기한이 끝나 볼 수 없어요. 사내 허브 관리자에게 요청해 주세요.',
  hub_grade_write_denied: '이 서비스에서는 이 데이터를 바꿀 수 없어요.',
  // 사내 허브 관리자가 아직 확인하지 않은 칸을 이름으로 불렀다 — 코드에서 그 칸을 뺀다
  hub_column_not_reviewed: '아직 확인 중인 항목이 있으니 사내 허브 관리자에게 알려 주세요.',
  hub_owner_immutable: '작성자는 바꿀 수 없어요.',
  hub_owner_forbidden: '다른 사람의 것은 넣을 수 없어요.',
  hub_owner_required: '누구의 것인지 정하지 않아 저장하지 않았어요.',
  hub_one_person_only: '한 번에 한 사람의 것만 다룰 수 있어요.',
  hub_unit_forbidden: '내 부서가 아닌 곳에는 넣거나 옮길 수 없어요.',
  hub_unit_required: '사내 허브에 내 부서가 등록되지 않았어요. 사내 허브 관리자에게 등록을 요청해 주세요.',
  hub_person_required: '이 계정으로는 사내 허브를 쓸 수 없어요.',
  hub_person_unidentified: '이 계정으로는 사내 허브를 쓸 수 없어요.',
  hub_service_unidentified: '이 서비스로는 사내 허브를 쓸 수 없어요.',
  hub_dataset_drift: '점검이 필요한 데이터이니 사내 허브 관리자에게 알려 주세요.',
  // 방금 허용이나 권한이 바뀐 순간
  hub_service_not_allowed: '권한이 방금 바뀌었으니 한 번 더 시도해 주세요.',
  hub_person_not_allowed: '권한이 방금 바뀌었으니 한 번 더 시도해 주세요.',
  hub_denied: '권한이 방금 바뀌었으니 한 번 더 시도해 주세요.',
  hub_timeout: '조회가 오래 걸리니 조건을 좁혀 주세요.',
  hub_response_too_large: '결과가 너무 많으니 조건을 좁혀 주세요.',
  hub_body_too_large: '보내는 내용이 너무 커요.',
  hub_rate_limited: '요청이 많으니 잠시 뒤 다시 시도해 주세요.',
  hub_error: '사내 허브가 요청을 처리하지 못했어요. 계속 그러면 사내 허브 관리자에게 알려 주세요.',
  hub_unavailable: UNREACHABLE,
  hub_not_configured: UNREACHABLE,
  hub_upgrade_required: UNREACHABLE,
  hub_audit_backlog: UNREACHABLE,
  hub_server_only: FIX_CODE,
  hub_query_unsupported: FIX_CODE,
  hub_filter_required: FIX_CODE,
  hub_not_found: FIX_CODE,
  hub_method_not_allowed: FIX_CODE,
  hub_unsupported_media_type: FIX_CODE,
  PGRST116: '찾을 수 없거나 볼 수 없는 항목이에요.',
  PGRST103: '보여 줄 내용이 더 없어요.',
  PGRST124: '한 번에 바꿀 수 있는 양을 넘었어요. 조건을 좁혀 주세요.',
  '23505': '이미 같은 값이 있어요.',
  '23502': '꼭 넣어야 하는 값이 빠졌어요.',
  '23503': '다른 데이터와 이어져 있어 처리할 수 없어요. 이어진 항목을 먼저 확인해 주세요.',
}

/** 표에 없는 코드 — 값 오류(22·23 으로 시작)와 없는 칸·관계·틀린 질의(42·PGRST 로 시작)를 가른다 */
const otherMessage = (code: string): string =>
  /^2[23]/.test(code) ? BAD_VALUE : /^(42|PGRST)/.test(code) ? FIX_CODE : '지금은 이 데이터를 열 수 없으니 사내 허브 관리자에게 문의해 주세요.'

/** 허브가 준 코드인가 — 비어 있거나 라이브러리가 넣은 값(시간 초과의 '23' 등)이면 허브의 답을 받지 못한 것이다 */
const fromHub = (code: string | undefined): code is string => /^(hub_[a-z_]+|PGRST\w+|[0-9A-Z]{5})$/.test(code ?? '')

/** 화면에 보일 문장. 오류 원문(message·details)은 화면에 내지 않는다. 넣기·고치기·지우기에는 hubWriteMessage 를 쓴다. */
export function hubMessage(problem: HubBlocked | HubProblem | null | undefined): string {
  if (typeof problem === 'string') return BLOCKED_MESSAGE[problem]
  const code = problem?.code
  if (!fromHub(code)) return UNREACHABLE
  return REASON_MESSAGE[problem?.reason ?? ''] ?? CODE_MESSAGE[code] ?? otherMessage(code)
}

/** 저장됐는지 알 수 없는 답 — 허브로 넘어간 뒤에 끊겼을 수 있다 */
const UNSURE = new Set(['hub_unavailable', 'hub_error', 'hub_response_too_large'])

/** 쓰기에서 뜻이 달라지는 문장 */
const WRITE_MESSAGE: Record<string, string> = {
  hub_no_permission: '이 데이터를 바꿀 권한이 없으니 사내 허브 관리자에게 요청해 주세요.',
  hub_timeout: '처리가 오래 걸려 저장하지 않았어요. 한 번에 바꾸는 양을 줄여 주세요.',
}

/**
 * 넣기·고치기·지우기가 실패했을 때의 문장.
 * 이미 저장됐을 수도 있는 답(답을 받지 못한 것 포함)에는 "다시 시도"라고 하지 않는다 — 두 번 들어간다.
 */
export function hubWriteMessage(problem: HubBlocked | HubProblem | null | undefined): string {
  if (typeof problem === 'string') return BLOCKED_MESSAGE[problem]
  const code = problem?.code
  if (!fromHub(code) || UNSURE.has(code)) return '저장됐는지 확인하지 못했으니 새로 불러와 확인해 주세요.'
  return REASON_MESSAGE[problem?.reason ?? ''] ?? WRITE_MESSAGE[code] ?? hubMessage(problem)
}

/** 문의 번호 — 사내 허브의 접근 기록에 있는 번호의 앞 8자. 없으면 빈 글자다(화면에 아무것도 붙이지 않는다). */
export function hubRef(problem: HubBlocked | HubProblem | null | undefined): string {
  const id = problem && typeof problem === 'object' ? problem.requestId : undefined
  return typeof id === 'string' ? id.slice(0, 8) : ''
}

/** 다시 로그인으로 안내할 경우인가(화면이 로그인 링크를 함께 보인다) */
export function hubNeedsLogin(problem: HubBlocked | HubProblem | null | undefined): boolean {
  return problem === 'login_required' || (typeof problem === 'object' && problem?.code === 'hub_unauthenticated')
}
```

## 라우트 — 읽기·넣기 (`app/api/leave/route.ts` 예)

데이터셋 `leave_requests`(칸: `id`·`owner_oid`[주인 칸]·`dept_id`[부서 칸]·`starts_on`·`ends_on`·`created_at`)라고 할 때. **실제 이름과 칸은 `get_hub_dataset` 이 알려 준 것으로 바꾼다.**

```ts
import { NextResponse } from 'next/server'
import { hubClient, hubMe, hubMessage, hubNeedsLogin, hubRef, hubTry, hubWriteMessage } from '@/lib/hub'

export const dynamic = 'force-dynamic' // 사람별 결과 — 캐시하지 않는다

type Problem = Parameters<typeof hubMessage>[0]
/** ref(문의 번호)가 있으면 화면이 문장 뒤에 "(문의 번호 …)"를 붙인다. 비어 있으면 붙이지 않는다 */
const fail = (status: number, problem: Problem, text = hubMessage(problem)) =>
  NextResponse.json(
    { error: text, needsLogin: hubNeedsLogin(problem), ref: hubRef(problem) },
    // 답을 받지 못했거나(0) 회사 경계 장비가 엉뚱한 200 을 준 것도 실패로 답한다
    { status: hubNeedsLogin(problem) ? 401 : status >= 400 ? status : 502, headers: { 'Cache-Control': 'no-store' } },
  )

/** YYYY-MM-DD 이고 실제로 있는 날짜인가 */
const isDay = (v: unknown): v is string => {
  if (typeof v !== 'string' || !/^\d{4}-\d{2}-\d{2}$/.test(v)) return false
  const t = Date.parse(`${v}T00:00:00Z`)
  return !Number.isNaN(t) && new Date(t).toISOString().slice(0, 10) === v
}

/** '내 휴가' — 주인 조건을 건다. 볼 수 있는 범위가 넓은 사람에게는 다른 사람의 행도 온다 */
export async function GET() {
  const h = await hubClient()
  if (!h.ok) return fail(503, h.reason)
  const me = await hubMe()
  if (!me.ok) return fail(503, me.problem)
  const { data, error, status } = await hubTry(() =>
    h.hub.from('leave_requests').select('id, starts_on, ends_on, created_at').eq('owner_oid', me.oid).order('starts_on', { ascending: false }).limit(100),
  )
  if (error) return fail(status, error)
  return NextResponse.json({ items: data ?? [] }, { headers: { 'Cache-Control': 'no-store' } }) // 0건은 정상 — 예시 데이터를 채우지 않는다
}

export async function POST(request: Request) {
  const body = (await request.json().catch(() => null)) as Record<string, unknown> | null
  // 칸을 골라 넣는다 — 받은 입력을 통째로 넘기지 않는다. 주인 칸(owner_oid)·부서 칸(dept_id)은 보내지 않는다(허브가 채운다)
  const startsOn = body?.startsOn
  const endsOn = body?.endsOn
  if (!isDay(startsOn) || !isDay(endsOn)) return NextResponse.json({ error: '날짜를 확인해 주세요.' }, { status: 400 })
  const h = await hubClient()
  if (!h.ok) return fail(503, h.reason)
  const { data, error, status } = await hubTry(() =>
    h.hub.from('leave_requests').insert({ starts_on: startsOn, ends_on: endsOn }).select('id, starts_on, ends_on').single(),
  )
  if (error || !data) return fail(status, error, hubWriteMessage(error)) // 넣은 줄이 돌아와야 저장된 것이다
  return NextResponse.json({ item: data }, { status: 201 })
}
```

**화면 이름이 '내 …' 이면 주인 조건(`.eq('<주인 칸>', me.oid)`)을 꼭 건다.** 허브는 그 사람이 볼 수 있는 행을 다 준다. 전체나 부서를 볼 수 있는 사람에게는 '내 휴가'에 다른 사람의 휴가가 섞인다.

- 예외 — **주인 칸이 가명인 데이터셋**(가린 뷰. `get_hub_dataset` 의 주인 칸 규칙이 '가명'이라고 말한다)에는 이 조건을 걸지 않는다. 실제 사람 번호가 아니라서 늘 0건이 된다. 거기서 자기 것만 보여야 하면 사내 허브 관리자에게 '본인 것만' 권한을 부탁한다.
- 모두가 함께 보는 화면(공지, 휴일 목록 등)에는 걸지 않는다.

고치기·지우기 — 조건이 꼭 있어야 하고, **바뀐 줄이 있는지 본다**:

```ts
/** 고치기·지우기의 답 — 없는 행이나 권한이 없는 행은 오류 없이 빈 목록으로 온다. 바뀐 줄이 없으면 실패다 */
const changed = (r: { data: unknown[] | null; error: Problem; status: number }) =>
  r.error || !r.data
    ? fail(r.status, r.error, hubWriteMessage(r.error))
    : r.data.length
      ? NextResponse.json({ ok: true })
      : NextResponse.json({ error: '바꿀 수 있는 항목을 찾지 못했어요. 지워졌거나 권한이 없는 항목이에요.' }, { status: 404 })

// 고치기: 바꿀 칸만. id 는 주소에서 받은 값을 인자로(문자열 안에 끼워 넣지 않는다)
return changed(await hubTry(() => h.hub.from('leave_requests').update({ ends_on: endsOn }).eq('id', id).select('id')))
// 지우기
return changed(await hubTry(() => h.hub.from('leave_requests').delete().eq('id', id).select('id')))
```

- `app/api/leave/[id]/route.ts` 처럼 파일이 나뉘면 `fail` 과 `changed` 를 그 파일에도 둔다 — route 파일은 처리기 말고 다른 것을 내보낼 수 없다.

- **답을 못 받은 쓰기는 이미 저장됐을 수도 있다.** 넣기·고치기·지우기의 오류는 `hubWriteMessage()` 로 안내한다("저장됐는지 확인하지 못했으니 새로 불러와 확인해 주세요."). 다시 누르라고 하지 않고, 코드가 저절로 다시 보내지도 않는다.
- 내가 볼 수 없는(또는 없는) 행을 `.single()` 로 부르면 `PGRST116`(한 건이 아님)이 온다 → `hubMessage()` 가 "찾을 수 없거나 볼 수 없는 항목이에요"로 안내한다.
- **덮어쓰기(`.upsert`)는 `id` 로 겹칠 때만 쓴다.** 넣는 순간 주인이 '나'로 정해져서, 사람마다 한 줄인 표(주인 칸으로 겹치는 표)에 쓰면 다른 사람을 적어도 **내 줄이 덮인다**. 있는지 먼저 읽고 넣기와 고치기를 나눈다. 주인 칸·부서 칸은 넣지 않는다 — 부서 칸을 비워(`null`) 넣으면 그 행이 다른 부서로 옮겨질 수 있다.
- 다른 데이터셋을 딸려 읽을 때는 `select('id, starts_on, holidays(name)')` 처럼 데이터셋 이름 그대로(따옴표 없이). 별칭(`h:holidays(name)`)은 된다.
- 검색어처럼 사용자 입력이 조건에 들어가면 `.ilike('name', '%' + q.replace(/[%_]/g, '') + '%')` 처럼 **값 인자**로만 넘긴다. `.or('...' + q)`·`.filter(col, op, ...)` 의 칸·연산자 자리에 입력을 넣지 않는다. 정렬 칸은 코드의 허용 목록에서 고른다.

## 서버 컴포넌트에서 바로 읽기

```tsx
import { hubClient, hubMe, hubMessage, hubNeedsLogin, hubRef, hubTry } from '@/lib/hub'

export const dynamic = 'force-dynamic'

export default async function MyLeavePage() {
  const h = await hubClient()
  if (!h.ok) return <HubNotice problem={h.reason} />
  const me = await hubMe()
  if (!me.ok) return <HubNotice problem={me.problem} />
  const { data, error } = await hubTry(() =>
    h.hub.from('leave_requests').select('id, starts_on, ends_on').eq('owner_oid', me.oid).order('starts_on', { ascending: false }).limit(100),
  )
  if (error) return <HubNotice problem={error} />
  if (!data?.length) return <p>아직 신청한 휴가가 없어요.</p>
  return (
    <ul>
      {data.map((r) => (
        <li key={r.id}>{r.starts_on} ~ {r.ends_on}</li>
      ))}
    </ul>
  )
}

function HubNotice({ problem }: { problem: Parameters<typeof hubMessage>[0] }) {
  const no = hubRef(problem)
  return (
    <p role="status">
      {hubMessage(problem)} {no && `(문의 번호 ${no})`} {hubNeedsLogin(problem) && <a href="/auth/sso">다시 로그인</a>}
    </p>
  )
}
```

`h.hub`·토큰·`data` 원본을 클라이언트 컴포넌트의 props 로 통째로 넘기지 않는다 — 화면에 필요한 칸만 골라 넘긴다.

## 권한에 따라 버튼 보이기

```ts
const me = await hubMe()
const canWrite = me.ok && !!me.datasets.find((d) => d.key === 'leave_requests')?.write.length
```

버튼을 숨기는 용도일 뿐이다. 실제 허용·거절은 허브가 한다(숨긴 버튼의 라우트도 허브가 막는다).

## 사내 허브 관리자에게 보낼 글

서비스 ID 는 **이 앱이 지금 쓰는 설정값 `SSO_CLIENT_ID` 의 값**이다. 허브는 앱이 보낸 이 값으로 서비스를 알아보고, 중계 서버 관리 화면에도 이 값으로 보인다. `get_portal_registration` 이 알려 주는 ID 를 적되, `ssoClientIdState` 가 `dev` 면 지금 값은 `dev-` 로 시작하는 개발 단계 ID 다. 도구가 알려 주지 못하면 지어내지 말고 사용자에게 묻는다.

**정식 서비스로 올릴 앱이면 순서가 있다** — ① 먼저 올리고 ② `SSO_CLIENT_ID` 를 정식 서비스 ID 로 바꿔 다시 배포한 뒤 ③ 허용과 예외를 요청한다. 이 값이 바뀌면 허브에는 처음 보는 서비스가 되어 둘 다 다시 받아야 한다.

**서비스 허용 요청** (처음 배포한 뒤)

```
사내 허브 관리자님께,

아래 서비스가 사내 허브 데이터를 쓸 수 있게 허용을 부탁드립니다.
(서비스 화면을 한 번 열어 두었으니, 중계 서버 관리 화면의 '서비스' 탭에 허용 대기로 보일 거예요.)

- 서비스: <이름> (<배포 주소>)
- 서비스 ID: <SSO_CLIENT_ID 의 값>
- 쓸 데이터셋: <이름> (등급: 일반 / 민감) — 읽기 / 읽기·쓰기
- 쓰는 사람: <전 직원 / ○○부서>
- 보는 범위: <본인 것만 / 자기 부서 / 전체>
- 전체를 볼 사람: <이름과 부서, 맡은 업무 — 없으면 '없음'>
- 용도: <한 줄>
- 앱 밖으로 보내는 것: 없음 <있으면 무엇을 어디로 — 외부 AI, 메일 등>
```

**민감 데이터 예외 요청** (`grade` 가 `S` 인 데이터셋을 쓸 때 — 줄인 데이터셋으로 될지 먼저 본다)

```
사내 허브 관리자님께,

아래 서비스가 민감 등급 데이터를 읽을 수 있게 예외 승인을 부탁드립니다.
필요한 칸만 담은 가린 뷰로 충분하다면 그쪽이 더 좋습니다.

- 서비스: <이름> (<배포 주소>)
- 서비스 ID: <SSO_CLIENT_ID 의 값>
- 데이터셋: <이름>
- 실제로 쓰는 칸: <칸 이름들>
- 사유: <왜 원본을 읽어야 하는지>
- 보완 조치: <필요한 칸만 고른다 · 화면에 가려서 보인다 · 저장하지 않는다 등>
- 앱 밖으로 보내는 것: 없음 (외부 AI와 다른 서비스로 보내지 않습니다)
- 내려받기(CSV·엑셀): 없음 <필요하면 누가 무엇을 왜 내려받는지>
- 기간: <며칠 — 필요한 만큼만>
```

**새 데이터셋 요청** (허브에 없는 회사 공용 데이터가 필요할 때 — 표는 사내 허브 관리자가 만든다)

```
사내 허브 관리자님께,

아래 데이터를 사내 허브에 데이터셋으로 등록해 주실 수 있을까요?

- 담는 것: <무엇을 위한 데이터인지>
- 이름(제안): <영문 소문자·숫자·밑줄>
- 칸: <이름 — 종류 — 설명> …
- 민감한 내용: <사람을 알아볼 값(이름·이메일·연락처·사번)이나 인사·급여·계약 같은 내부 정보가 있는지>
- 보는 범위: 본인 것만 봐야 하면 주인 칸(uuid), 부서별로 봐야 하면 부서 칸(uuid)이 필요합니다
- 쓸 서비스: <이름>
```

등록하는 방법(참고로 덧붙여도 된다): 허브 프로젝트의 `hub_data` 스키마에 표를 만들고 `./sb hub dataset add <표> --owner-col <주인 칸> --unit-col <부서 칸>`.
