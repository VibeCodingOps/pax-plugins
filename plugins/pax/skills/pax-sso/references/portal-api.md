# pable studio API 호출 (Bearer)

SSO 로그인 후 만든 앱이 **pable studio 데이터(조직·사용자·회의실·캘린더·연락처·메일·프레즌스)를 조회/발송**하거나, **Outlook 캘린더에 일정을 등록**하거나, **알림**(pable studio 알림함·Teams)을 보내야 할 때 참조. **본인 메일함**(받은 메일 본문·첨부·답장·정리·자동응답)은 이 문서의 인증 모델을 쓰되 상세는 `mailbox.md`. 출처: VibeWare `external-api-reference.md` — 전 엔드포인트를 여기 요약했다(Microsoft Graph 프록시 포함).

> 이 엔드포인트들은 **생성된 앱의 런타임 서버 코드**가 호출한다 — 네가 작성하는 라우트 코드의 일부이지, 에이전트(너)가 직접 호출하는 게 아니다. **`web_fetch`로 pable studio를 치지 마라**: 작성 시점엔 유효한 60초 토큰이 없고, `web_fetch`는 `Authorization` 헤더를 떼므로 401만 돌아온다.

## 인증 모델

- Bearer = **서버 라우트에서 `getAccessToken()`**(`sso-v2.md` 의 `lib/portal-token.ts`)으로 받은 **pable studio 접근 토큰**. 60초짜리라 `getAccessToken()` 이 로그인 유지(refresh)로 알아서 새로 받는다.
  앱 세션 JWT(자체 서명)를 Bearer 로 보내면 401 이다 — 세션에는 Bearer 토큰이 없다.
- **호출 주소는 `access.portalOrigin`**(= `PORTAL_URL`, 토큰 발급자와 같은 주소). 쿼리·요청 값으로 주소를 만들지 마라.
- **Bearer 호출 자격** = 비밀값(client secret) 클라이언트 + 승인 스코프 1개 이상 + 토큰 `tenant_id` 가 **등록 회사**. 스코프 0개면 본인 조회까지 401, 다른 회사 계정(운영자 직권 진입 포함)으로 로그인한 세션도 사내 데이터를 부르지 못한다.
- 토큰은 응답 본문·로그·클라이언트 컴포넌트에 싣지 않는다(서버 라우트 안에서만 쓴다).
- **사람 없이 부르는 호출(크론·예약 작업·정기 발송)은 이 방식으로 하지 않는다** — 접근 토큰은 로그인한 사람이 있을 때만 받는다. 로그인 유지(refresh)·접근 토큰을 저장해 두고 나중에 쓰지 마라(SKILL.md "사람 없이 자동으로 부르는 기능").
  사람 없이 할 수 있는 것은 **시스템 메일 발송(`send-as`)뿐**이고, 그때 Bearer 는 **자동 발송용 키(`SSO_SERVER_SECRET`)로 받은 서버 토큰**이다(`sso-v2.md` "자동 발송" 절). 서버 토큰으로 다른 엔드포인트를 부르지 마라(이 스킬은 서버 토큰을 시스템 메일에만 쓴다 — 알림 보내기도 로그인한 사람의 접근 토큰으로만).
- (기존 v1 앱의 Bearer 는 `sso-v1.md` §6 — 새 앱에 쓰지 마라.)

```ts
// 서버 라우트 안에서 — 토큰은 응답에 싣지 않는다
import { getSession } from '@/lib/sso'
import { getAccessToken } from '@/lib/portal-token'

const session = await getSession()
if (!session) return Response.json({ code: 'sso_required' }, { status: 401 })
const access = await getAccessToken()
if (!access.ok) {
  if (access.reason === 'dev_bypass') return Response.json({ user: null }) // mock — 예시 데이터·빈 상태로 대신한다
  return access.reason === 'login_required'
    ? Response.json({ code: 'sso_required' }, { status: 401 }) // 화면은 /auth/sso 링크로 안내(자동 반복 이동 금지)
    : Response.json({ code: 'unavailable' }, { status: 503 })
}
const res = await fetch(`${access.portalOrigin}/api/org/users/${encodeURIComponent(email)}`, {
  headers: { Authorization: `Bearer ${access.token}` },
  cache: 'no-store',
})
```

> **DEV_BYPASS 함정** — mock 세션에는 pable studio 접근 토큰이 없어(`getAccessToken()` 이 `reason: 'dev_bypass'`) pable studio API 를 부를 수 없다. 로컬 mock 으로는 pable studio 데이터 화면을 확인할 수 없으니, 픽스처나 빈 상태로 폴백하고 **실제 데이터는 실제 SSO 왕복으로** 확인한다.

## 엔드포인트 카탈로그

| 메서드 | 경로 | 요구 스코프 | 용도 |
|---|---|---|---|
| GET | `/api/org/users` | `graph.User.Read.All` (또는 `.app`) | 조직 구성원 전체 — `users[]`(`id`·`sub`·`displayName`·`mail`·`jobTitle`·`department`). 고른 사람은 `sub` 로 저장(아래 "사람을 저장할 때") |
| GET | `/api/org/users/{email}` | 동일 (**본인 조회는 scope 면제**) | 특정 사용자(`user` — 위와 같은 칸) + 프로필 사진 |
| GET | `/api/org/me` | `portal.Org.Read`(민감 — '조직 조회') 또는 `graph.User.Read.All` | **로그인한 사람**의 소속·직책·직급·담당 업무·상위 조직장 — 앱 안의 권한 판정용 |
| GET | `/api/org/directory` | `portal.Org.Read`(민감 — 스튜디오 화면 이름 '조직 조회') 또는 `graph.User.Read.All` | 회사 조직 — **오래가는 조직 id**·소속(주소속·겸직)·직책·직급·담당 업무. 회사가 pable studio 에서 조직을 만들었을 때만(아니면 409) |
| PUT | `/api/org/subscription` | `portal.Org.Read` 또는 구성원 목록 스코프 | 조직이 바뀌면 신호를 받을 앱 주소 등록 — 아래 절 |
| GET | `/api/org/chart` | `portal.Org.Read` 또는 `graph.User.Read.All` (또는 `.app`) | 조직도 트리(화면 표시용) — 회사 조직이 있으면 그 조직, 없으면 Microsoft 365 상사 관계로 만든 트리 |
| GET | `/api/graph/places` | `graph.Place.Read.All` (위임) | 조직 회의실 목록 |
| GET | `/api/graph/places/availability` | `graph.Calendars.Read` **AND** `graph.Place.Read.All` (둘 다, 위임) | 회의실 free/busy + 예약 상세 |
| GET | `/api/graph/me/calendar` | `graph.Calendars.Read` (위임) | 호출자 본인 캘린더 |
| POST | `/api/graph/me/calendar/events` | `graph.Calendars.ReadWrite` (위임·민감) | 본인 명의로 Outlook 일정 등록 — 참석자 초대·회의실 예약·Teams 링크 |
| PATCH | `/api/graph/me/calendar/events/{id}` | `graph.Calendars.ReadWrite` (위임·민감) | **이 앱이 만든** 일정 고치기 |
| DELETE | `/api/graph/me/calendar/events/{id}` | `graph.Calendars.ReadWrite` (위임·민감) | **이 앱이 만든** 일정 취소 |
| POST | `/api/graph/me/calendar/invitations/{id}/respond` | `graph.Calendars.ReadWrite` (위임·민감) | 본인이 **받은** 초대에 수락·미정·거절 |
| GET | `/api/graph/me/contacts` | `graph.Contacts.Read` (위임) | 본인 Outlook 개인 연락처 |
| GET | `/api/graph/me/messages` · `…/messages/{id}` · `…/messages/{id}/attachments` · `/api/graph/me/mail-folders` | `graph.Mail.Read` (위임·민감) | 본인 메일함 읽기 — 목록·검색·본문·첨부·폴더·안 읽은 수 → `mailbox.md` |
| POST | `/api/graph/me/messages/{id}/reply` · `/reply-all` · `/forward` | `graph.Mail.Read` **AND** `graph.Mail.Send` (둘 다, 위임·민감) | 답장·전체 답장·전달 → `mailbox.md` |
| POST·PATCH·DELETE | `/api/graph/me/drafts` (보내기 `…/drafts/{id}/send` 는 `graph.Mail.Send` 도) | `graph.Mail.ReadWrite` (위임·민감) | 초안 — 서식·파일을 넣은 답장, 25MB 까지 첨부 → `mailbox.md` |
| PATCH·POST·DELETE | `/api/graph/me/messages/{id}` · `…/messages/{id}/move` · `/api/graph/me/mail-folders` | `graph.Mail.ReadWrite` (위임·민감) | 읽음·깃발·옮기기·지운 편지함으로·폴더 → `mailbox.md` |
| GET·PATCH | `/api/graph/me/auto-reply` | `graph.MailboxSettings.ReadWrite` (위임·민감) | 부재중 자동응답 → `mailbox.md` |
| GET·POST·PATCH·DELETE | `/api/graph/me/mail-rules` | `graph.MailboxSettings.ReadWrite` (위임·민감) | 메일 필터(오는 메일을 저절로 옮기기·전달) → `mailbox.md` |
| GET | `/api/graph/presence/{email}` | `graph.Presence.Read.All` (**본인 면제**) | 프레즌스 단건 |
| POST | `/api/graph/presence` | `graph.Presence.Read.All` (면제 없음) | 프레즌스 배치 (최대 650명) |
| POST | `/api/graph/mail/send` | `graph.Mail.Send` (위임·민감) | 본인 명의 메일 발송 |
| POST | `/api/graph/mail/send-as` | `graph.Mail.Send.app` (앱·민감) | 시스템 계정 메일 발송 (사용자 로그인 무관 — 사람 접근 토큰 또는 서버 토큰) |
| POST | `/api/notifications/send` | `portal.Notifications.Send` (민감) | 알림만 보내기 — 받는 사람의 pable studio 알림함(🔔)·Teams 에 한 줄, 메일 없음 (로그인한 사람의 접근 토큰) |

그 외(개발등록 워크플로우 도구용, 일반 앱에선 드묾): GET `/api/contest/registrations`(`portal.DevRegistrations.Read`), POST `/api/admin/dev-registrations/{id}/approve`·`/reject`(Bearer + portalRole ≥ service_manager).

> ⚠️ **여기 없는 Graph 기능은 pable studio가 프록시하지 않는다** — 그룹/팀 멤버(owners·members)·Teams·OneDrive·SharePoint·타인 캘린더/메일·공유 메일함 등. 이 경우 "pable studio에서 아직 지원되지 않아요"라고 안내하고 대안을 순서대로 제시한다: ① 전체 구성원 조회(`/api/org/users`) 후 앱에서 필요한 인원만 선별(`graph.User.Read.All` 필요) ② 명단을 엑셀·CSV 로 받아 반영 ③ pable studio 관리자에게 기능 추가 요청. 브라우저에서 복사한 MS 액세스 토큰을 설정값으로 저장하는 우회는 먼저 제안하지 마라(보통 1시간 만료). 직접 Microsoft(Entra) 연동은 사용자가 명시 요청할 때만 — IT 관리자의 앱 등록·승인이 필요함을 안내하고 진행한다.
> **동료의 일정·빈 시간을 대신 읽는 API 도 없다**(회의실 빈 시간만 있다). 여러 사람의 시간을 맞추는 앱은 **참여자가 각자 앱에 로그인했을 때 본인 캘린더(`/api/graph/me/calendar`)를 읽어** 모은다. 다른 사람 캘린더에 일정을 **넣는** 것은 직접 쓰지 않고 참석자로 초대한다(아래 "일정 등록·수정·취소").

`graph.*` **위임** 스코프 공통: 대상 사용자가 **pable studio에 최소 1회 로그인**했어야 하고, `/me/*` 는 JWT `sub` 본인 고정(타인 캘린더·메일 조회 불가). `send-as` 만 앱 권한이라 로그인 무관 — 로그인한 사람의 접근 토큰으로도, 자동 발송용 키로 받은 서버 토큰으로도 부를 수 있다.
일정 등록·초대 응답(`graph.Calendars.ReadWrite`)·메일 정리와 초안(`graph.Mail.ReadWrite`)·자동응답과 메일 필터(`graph.MailboxSettings.ReadWrite`) 셋은 **회사의 Microsoft 관리자 동의가 따로** 있어야 한다 — 없으면 403 `consent_required`(다시 로그인해도 같다, 아래 "스코프 신청").
초대 응답과 메일함의 본문·첨부·답장·초안·정리·자동응답·필터는 `getAccessToken()` 의 접근 토큰만 받는다 — 기존 앱(`sso-v1.md`)의 세션 토큰은 403 `login_token_required` 다(메일은 목록만 된다).

## 엔드포인트별 핵심 스펙

### 사람을 저장할 때 — 고유키 `sub`

담당자·결재자·공유 대상·작성자처럼 **사람을 앱 DB 에 적는 칸은 고유키로** 둔다. 고유키는 pable studio 가 이 앱에 정해 준 그 사람의 값이다 — 로그인한 사람은 `session.portal_sub`, 목록에서 고른 사람은 응답의 `sub` 이고 **두 값이 같다**.

- 🚫 **이메일을 키로 저장하지 마라** — 이메일은 바뀌고, 퇴사한 사람의 주소가 다른 사람에게 다시 배정된다(그 사람이 이전 사람의 담당·결재를 물려받는다). 이름·이메일은 보여 주거나 메일을 보낼 때 목록에서 읽어 붙인다.
- `sub` 가 오는 곳 — `/api/org/users` 의 `users[]` · `/api/org/users/{email}` 의 `user` · `/api/org/directory` 의 `people[]`·`leftPeople[]` · `/api/org/me` 의 `person` · `/api/org/chart` 의 `people[]`.
- 대소문자까지 그대로 저장하고 비교한다(`toLowerCase` 하지 마라). **앱마다 다른 값**이라 다른 앱의 DB 로 옮기면 맞지 않는다.
- **`sub` 가 `null` 인 사람**은 pable studio 에 한 번도 로그인하지 않은 사람이다. 고르지 못하게 막지 말고 같은 줄의 `id` 를 임시로 적어 두었다가, 그 사람이 앱에 들어오면 고유키로 바꾼다(아래 레시피).
- `headId`·`managerId`·`memberIds` 와 `/api/org/me` 의 `path[].headId` 는 고유키가 아니라 `people[].id` 다. 조직장을 결재자로 저장할 때는 `/api/org/directory` 의 `people` 에서 그 `id` 를 찾아 `sub` 로 저장한다.
- 이미 `id` 로 저장한 앱은 그대로 동작한다(`id` 도 계속 온다). 이미 만든 앱의 저장 방식은 사용자가 원할 때만 바꾼다 — 고유키 칸을 더하고 아래 순서로 채운다.
- 기존 방식(v1) 앱에는 `sub` 가 언제나 `null` 이다 — `id`(세션의 `oid` 와 같은 값)로 저장한다.

```ts
// lib/studio-person.ts — 다른 사람을 가리키는 칸의 모양과 비교. DB 에는 두 칸(예: approver_sub · approver_org_id, 둘 다 NULL 가능)으로 둔다
/** sub 고유키 · orgId 고유키가 아직 없는 사람의 임시 값(목록의 id). 둘 중 하나만 채운다 */
export type PersonRef = { sub: string | null; orgId: string | null }
type Listed = { id: string; sub?: string | null }

/** 목록에서 고른 사람 → 저장할 값. 서버에서 목록을 읽어 만든다(화면이 보낸 고유키를 확인 없이 저장하지 않는다) */
export const personRef = (p: Listed): PersonRef => (p.sub ? { sub: p.sub, orgId: null } : { sub: null, orgId: p.id })

/** 저장해 둔 사람을 목록에서 찾기 — 이름·이메일을 보여 줄 때, leftPeople 에서 퇴사했는지 볼 때 */
export const findPerson = <P extends Listed>(people: P[], ref: PersonRef): P | undefined =>
  people.find((p) => (ref.sub !== null ? p.sub === ref.sub : p.id === ref.orgId))

/** 저장해 둔 사람이 로그인한 사람인가 — portalSub 는 session.portal_sub, orgId 는 /api/org/me 의 person.id(모르면 null) */
export const isPerson = (ref: PersonRef, me: { portalSub: string; orgId: string | null }): boolean =>
  ref.sub !== null ? ref.sub === me.portalSub : ref.orgId !== null && ref.orgId === me.orgId
```

```ts
// 임시로 적어 둔 값을 고유키로 — 로그인한 사람이 앱을 열 때 서버에서. myOrgId 는 /api/org/me 의 person.id
// (회사가 조직을 만들지 않아 409 면 본인 조회 /api/org/users/{session.sub} 의 user.id — 본인은 스코프가 따로 필요 없다)
await db.from('approvals')
  .update({ approver_sub: session.portal_sub, approver_org_id: null })
  .eq('tenant_id', session.tenant_id)
  .is('approver_sub', null) // 이미 고유키가 있는 줄은 건드리지 않는다
  .eq('approver_org_id', myOrgId)
```

### 조직도·부서 — GET /api/org/me · GET /api/org/directory · GET /api/org/chart

부서·팀·직책·담당 업무로 데이터를 나누거나 권한을 가르는 앱(팀별 업무 · 결재선 · 부서 문서함 · "우리 팀 것만" · "인사담당1 만")은 여기를 따른다.

**누가 무엇을 정하나** — 앱에 들어올 수 있는지와 역할(`session.role` — viewer·editor·owner)은 pable studio 가 정한다. 그 역할로 무엇을 하고 어떤 데이터까지 보는지는 앱이 정하고, 그때 조직이 필요하면 이 API 를 쓴다. 결재선·전결 규정·문서함 권한은 앱의 데이터다(대상은 아래 id 로 저장한다).

| 하려는 일 | 부를 것 |
|---|---|
| 로그인한 사람의 소속·상위 조직장·담당 업무로 막거나 열기 | `/api/org/me` — 본인 것만 와서 가볍다. 아래 레시피 `lib/studio-org.ts` |
| 결재자 고르기 · 조직 고르기 · 이름 보여 주기 | `/api/org/directory` — 회사 조직 전부 |
| 회사가 아직 조직을 만들지 않았을 때 조직도 보여 주기 | `/api/org/chart` |

- **이름이 아니라 id 로 저장한다.** 부서·직책·직급·담당 업무 이름은 바뀐다 — 앱에 부서 표를 따로 만들거나 이름을 키로 저장하지 마라.
  조직은 `units[].id`, 직책·직급·담당 업무는 `titles[].id` 를 저장하고(사람은 아래 줄 — 고유키), 이름은 보여 줄 때 `/api/org/directory` 에서 다시 읽어 붙인다.
- **사람은 고유키로 맞춘다.** `people[].sub` 가 그 사람이 로그인했을 때의 `session.portal_sub` 와 같은 값이다. `sub` 가 `null` 인 사람만 `id` 로 적어 두고 `/api/org/me` 의 `person.id` 와 맞춘다(위 "사람을 저장할 때"). 🚫 **이메일로 조직의 사람을 찾아 권한을 정하지 마라** — 주소가 다른 사람에게 다시 배정되면 권한이 넘어간다.
- **같은 팀·같은 직급이라도 담당 업무로 갈린다** — "인사담당1 은 되고 인사담당2 는 안 된다"는 담당 업무 **id** 로 판정한다. 담당 업무 목록은 회사 관리자·조직 편집자가 pable studio 에서 만든다(앱에서 만들지 않는다).
- **조직과 직책·담당 업무를 함께 볼 때는 한 소속 안에서 본다** — "A팀 팀장"은 `hasPosition(me, 팀장_id, { unitId: A팀_id })` 다. 🚫 `inUnit(...) && hasPosition(...)` 으로 잇지 마라 — A팀 팀원이면서 B팀 팀장인 겸직자가 통과한다.
- **조건으로 쓸 조직이 비어 있으면 거절한다** — 앱 설정에서 조직을 아직 고르지 않았을 때 `within` 을 빼고 부르면 "어느 조직이든 팀장이면 통과"가 된다. `within` 을 빼는 것은 처음부터 조직을 가리지 않는 조건일 때만이다.
- **조직장과 직책은 다르다** — 그 조직의 책임자인지는 `isHeadOf`, '팀장' 같은 직책을 가졌는지는 `hasPosition` 으로 본다. 결재선의 부서장은 `path[].headId` 를 쓴다.
- **조직장이 비었을 때** `headState` 를 본다 — `vacant`(공석)면 위 조직장으로 넘기거나 단계를 건너뛰고, `pending`(조직장은 있지만 아직 계정이 이어지지 않음)이면 건너뛰지 말고 기다린다.
- **직급 이상**은 `gradeOrderSet` 이 true 일 때만 쓴다(false 면 회사가 직급 순서를 정하지 않았다). `order` 는 작을수록 높다.
- **남는 기록에는 그 순간의 값을 복사해 둔다** — 결재·승인에는 그때의 이름·부서·직책을 함께 저장한다. 이 API 는 지금 값만 준다.
- **회사가 아직 조직을 만들지 않았으면 409 `org_directory_not_enabled`** 다(`/me` · `/directory`). 그때는 `/api/org/chart`(Microsoft 365 의 상사 관계로 만든 트리)로 **보여 주기만** 한다 —
  이 트리의 조직 키(`units[].key`)는 읽을 때마다 계산한 값이라 **저장하지 마라**. 응답에 `source: "pable"` 이 붙어 있으면 회사가 조직을 만든 것이다 — 저장할 값은 `/api/org/directory` 에서 읽는다.
- **로그인 토큰의 조직 클레임**(`org_unit_id`·`department`·`job_title`)은 세션에 옮기지 않는다(`sso-v2.md` 규칙 5) — 로그인할 때의 사본이라 조직이 바뀌면 낡는다. 필요할 때 이 API 로 읽는다.
- **실패** — 스코프가 없으면 401(구성원 목록과 같다 — 403 이 아니다). **503 이면 빈 조직이나 '권한 없음'으로 다루지 마라** — 지난 값을 쓰거나 잠시 뒤 다시(`Retry-After: 5`). 404 `org_person_not_found`(`/me`)는 구성원 명부에 아직 없는 사람이다 — 소속 없음으로 다룬다.
- **캐시** — 모두 `ETag` 를 준다. 몇 분 기억해 두고 `If-None-Match` 로 다시 물으면 바뀌지 않았을 때 본문 없는 304 다. 처음 읽을 때 10초쯤 걸릴 수 있다(시간 제한 25초 권장).
- **사람이 로그인해 있을 때만** 부른다 — 로그인한 사람의 접근 토큰으로(위 인증 모델). 예약 작업·서버 토큰으로 조직을 부르지 마라.
- 담당 업무(`duties`)는 소속마다 여러 개일 수 있다. 생일·RnR·사진은 오지 않는다.
- **연락처·인사 정보는 스코프를 따로 받는다** — 휴대폰·사무실 전화·근무지(`contact`)는 `portal.Org.Contact.Read`(연락처 조회), 사번·입사일·고용 형태(`hr`)는 `portal.Org.Hr.Read`(인사 정보 조회). '조직 조회'와 **함께** 신청하고, 화면에 정말 쓸 때만 신청한다(관리자가 하나씩 승인한다).
  칸이 **없으면** 앱에 권한이 없는 것이고, 값이 `null` 이면 회사가 적지 않은 것이다 — 둘을 나눠 보여 준다. 인사 정보는 pable studio 에서도 관리자와 조직 편집자만 보는 값이라 앱에서도 볼 사람을 좁힌다.
- **멤버 그룹**(`groups`)은 조직도에 없는 인원 묶음(위원회·TF)이다. "이 TF 사람만"은 그룹 **id** 로 판정한다. 그룹은 회사 관리자가 pable studio 에서 만든다.
- **저장해 둔 id 가 사라졌으면** 지우지 말고 까닭을 찾는다 — 조직 id 는 `closedUnits` 에서 찾아 `mergedInto`(이어받은 조직)로 바꾸고, null 이면 앱 관리자가 새 담당 조직을 고르게 한다. 직책·직급·담당 업무 id 도 `closedTitles` 에서 똑같이 잇는다(이름만 바뀐 것은 id 가 그대로라 할 일이 없다). 저장해 둔 사람이 `leftPeople` 에 있으면 퇴사한 사람이다(고유키로 찾고, 임시 값만 있으면 `id` 로) — 진행 중인 결재·담당을 넘긴다(지난 기록은 그대로 둔다).

```ts
// lib/studio-org.ts — 서버 전용. 로그인한 사람의 소속과 권한 판정(부서·직책 표를 앱에 만들지 않는다)
import { getAccessToken } from '@/lib/portal-token'

type Named = { id: string; name: string }
export type OrgContact = { mobilePhone: string | null; officePhone: string | null; officeLocation: string | null }
export type OrgHr = { employeeNo: string | null; hireDate: string | null; employmentType: string | null }
export type OrgStep = { unitId: string; name: string; headId: string | null; headState: 'assigned' | 'vacant' | 'pending' }
export type OrgMe = {
  gradeOrderSet: boolean
  person: {
    id: string; sub: string | null // sub 는 고유키 — session.portal_sub 와 같은 값
    displayName: string; email: string | null; grade: (Named & { order: number }) | null; managerId: string | null
    contact?: OrgContact // '연락처 조회' 승인을 받은 앱만 칸이 있다
    hr?: OrgHr // '인사 정보 조회' 승인을 받은 앱만 칸이 있다
  }
  // 주소속이 먼저 · 아직 배치되지 않았으면 빈 목록. path 는 이 소속 조직 → 맨 위 조직(1차·2차 상위 부서장이 순서대로)
  memberships: { unitId: string; primary: boolean; position: Named | null; duties: Named[]; path: OrgStep[] }[]
  headOf: string[] // 내가 조직장인 조직 id
  groups?: Named[] // 내가 든 멤버 그룹(위원회·TF) — '조직 조회' 승인을 받은 앱만 칸이 있다
}

export type MyOrg =
  | { ok: true; me: OrgMe }
  // no_org 회사가 아직 조직을 만들지 않았다 · not_member 구성원 명부에 없다 — 둘 다 '소속 없음'으로 다룬다
  // no_scope '조직 조회' 승인 전 · unavailable 지금 확인하지 못했다(권한 없음으로 확정하지 않는다)
  | { ok: false; reason: 'login_required' | 'unavailable' | 'dev_bypass' | 'no_org' | 'not_member' | 'no_scope' }

export async function getMyOrg(): Promise<MyOrg> {
  const access = await getAccessToken()
  if (!access.ok) return { ok: false, reason: access.reason }
  try {
    const res = await fetch(`${access.portalOrigin}/api/org/me`, {
      headers: { Authorization: `Bearer ${access.token}` },
      cache: 'no-store',
      signal: AbortSignal.timeout(25_000),
    })
    if (res.ok) return { ok: true, me: (await res.json()) as OrgMe }
    if (res.status === 409) return { ok: false, reason: 'no_org' }
    if (res.status === 404) return { ok: false, reason: 'not_member' }
    if (res.status === 401) return { ok: false, reason: 'no_scope' }
  } catch {
    // 시간 초과 · 연결 실패
  }
  return { ok: false, reason: 'unavailable' }
}

/** 이 조직 사람인가 — withChildren 이면 하위 조직 사람도 */
export const inUnit = (me: OrgMe, unitId: string, withChildren = false) =>
  me.memberships.some((m) => (withChildren ? m.path.some((p) => p.unitId === unitId) : m.unitId === unitId))

/** 이 조직의 조직장인가 */
export const isHeadOf = (me: OrgMe, unitId: string) => me.headOf.includes(unitId)

/** 볼 소속을 좁힌다 — withChildren 이면 하위 조직까지 */
export type Within = { unitId: string; withChildren?: boolean }
const isWithin = (m: OrgMe['memberships'][number], w?: Within) =>
  !w || (w.withChildren ? m.path.some((p) => p.unitId === w.unitId) : m.unitId === w.unitId)

/** 이 직책인가 — within 을 주면 그 조직에서 맡은 직책만(겸직은 소속마다 직책이 다르다). null 비교를 ?. 로 줄이지 마라 — 저장된 id 가 비면 직책 없는 사람이 모두 통과한다 */
export const hasPosition = (me: OrgMe, positionId: string, within?: Within) =>
  me.memberships.some((m) => m.position !== null && m.position.id === positionId && isWithin(m, within))

/** 이 담당 업무를 맡았나 — 같은 팀·같은 직급이어도 여기서 갈린다. within 은 hasPosition 과 같다 */
export const hasDuty = (me: OrgMe, dutyId: string, within?: Within) =>
  me.memberships.some((m) => m.duties.some((d) => d.id === dutyId) && isWithin(m, within))

/** 직급이 이 중 하나인가 — '○○ 이상'은 gradeAtLeast */
export const hasGrade = (me: OrgMe, gradeIds: readonly string[]) =>
  me.person.grade !== null && gradeIds.includes(me.person.grade.id)

/** 이 멤버 그룹(위원회·TF) 사람인가 */
export const inGroup = (me: OrgMe, groupId: string) => (me.groups ?? []).some((g) => g.id === groupId)

/** 직급이 기준 이상인가 — minOrder 는 저장해 둔 직급 id 의 지금 order(/api/org/directory 의 titles) */
export const gradeAtLeast = (me: OrgMe, minOrder: number) =>
  me.gradeOrderSet && me.person.grade !== null && me.person.grade.order <= minOrder
```

판정은 **서버에서** 한다(API 라우트·서버 액션마다) — 화면에서 버튼을 숨기는 것만으로는 막히지 않는다.

```ts
// GET /api/org/directory 응답(요약)
interface OrgDirectory {
  gradeOrderSet: boolean
  titles: { id: string; kind: 'grade' | 'position' | 'duty'; name: string; order: number }[]  // 직급·직책·담당 업무 목록 · 작을수록 높다
  units: { id: string; name: string; parentId: string | null; headId: string | null; headState: 'assigned' | 'vacant' | 'pending'; sortOrder: number }[]  // 열린 조직만 · 상위가 먼저
  people: {
    id: string                       // 이 응답 안에서 사람을 가리키는 값(headId·managerId·memberIds) — 저장은 sub 로
    sub: string | null               // 고유키 — 결재자처럼 저장할 때 이 값(그 사람의 session.portal_sub). 로그인한 적이 없으면 null
    displayName: string
    email: string | null
    primaryUnitId: string | null     // 주소속 — null 이면 아직 배치되지 않음
    unitIds: string[]                // 주소속 + 겸직
    managerId: string | null         // 상사(주소속 조직장 — 본인이 조직장이면 위 조직장)
    grade: { id: string; name: string } | null                    // 직급
    positions: { unitId: string; id: string; name: string }[]     // 소속마다의 직책
    duties: { unitId: string; id: string; name: string }[]        // 소속마다의 담당 업무
    contact?: { mobilePhone: string | null; officePhone: string | null; officeLocation: string | null }  // '연락처 조회' 승인을 받은 앱만
    hr?: { employeeNo: string | null; hireDate: string | null; employmentType: string | null }           // '인사 정보 조회' 승인을 받은 앱만
  }[]                                // 재직자 중 로그인 계정과 이어진 사람만
  // 아래 넷은 '조직 조회'(portal.Org.Read) 승인을 받은 앱만 — 구성원 목록 스코프로는 오지 않는다
  groups?: { id: string; name: string; memberIds: string[] }[]    // 멤버 그룹(위원회·TF)
  closedUnits?: { id: string; name: string; closedAt: string | null; mergedInto: string | null }[]  // 삭제하거나 합친 조직 — mergedInto 가 이어받은 조직
  closedTitles?: { id: string; kind: 'grade' | 'position' | 'duty'; name: string; closedAt: string | null; mergedInto: string | null }[]  // 지우거나 합친 직책·직급·담당 업무
  leftPeople?: { id: string; sub: string | null; displayName: string; leftAt: string | null }[]      // 최근 1년 안에 퇴사한 사람
}
```

**조직이 바뀌면 신호 받기** — 앱이 조직을 DB 에 복사해 두거나 오래 기억할 때만 만든다(그때그때 `/me` 를 부르는 앱에는 필요 없다). 앱이 자기 주소를 등록하면 pable studio 가 '다시 읽으라'는 신호를 보낸다. 무엇이 바뀌었는지는 들어 있지 않고, 바뀐 뒤 1~5분에 한 번 온다.

```ts
// lib/studio-org-signal.ts — 서버 전용. 로그인한 사람이 앱을 열 때 하루 한 번쯤 부른다(같은 주소로 다시 불러도 된다)
import { getAccessToken } from '@/lib/portal-token'

/** appUrl 은 이 앱의 배포 https 주소(pable studio 에 등록한 주소). localhost 는 받을 수 없다 */
export async function registerOrgSignal(appUrl: string): Promise<boolean> {
  const access = await getAccessToken()
  if (!access.ok) return false
  try {
    const res = await fetch(`${access.portalOrigin}/api/org/subscription`, {
      method: 'PUT',
      headers: { Authorization: `Bearer ${access.token}`, 'Content-Type': 'application/json' },
      body: JSON.stringify({ url: `${appUrl.replace(/\/+$/, '')}/api/org-changed` }),
      cache: 'no-store',
      signal: AbortSignal.timeout(10_000),
    })
    return res.ok
  } catch {
    return false
  }
}
```

```ts
// app/api/org-changed/route.ts — 신호를 받는 곳. 로그인 검사를 걸지 않는다(서명이 검사다 — 로그인 가드 `proxy.ts`·`middleware.ts` 에서도 이 경로를 뺀다)
import { createRemoteJWKSet, jwtVerify } from 'jose'
import { CLIENT_ID, PORTAL_ORIGIN } from '@/lib/sso'

export const runtime = 'nodejs'
const jwks = PORTAL_ORIGIN ? createRemoteJWKSet(new URL('/api/sso/jwks', PORTAL_ORIGIN)) : null

export async function POST(req: Request) {
  if (!jwks || !PORTAL_ORIGIN || !CLIENT_ID) return new Response(null, { status: 503 })
  try {
    const { payload } = await jwtVerify(await req.text(), jwks, {
      algorithms: ['ES256'],
      typ: 'secevent+jwt', // 로그인 토큰을 여기에 넣어도 통과하지 않게
      issuer: PORTAL_ORIGIN,
      audience: CLIENT_ID,
      maxTokenAge: '5m',
    })
    const events = payload.events as Record<string, unknown> | undefined
    if (!events || !('urn:pable:event:org-changed' in events)) return new Response(null, { status: 400 })
    await markOrgStale(String(payload.tenant_id)) // 복사해 둔 조직에 '오래됨' 표시만 — 만들 함수(앱의 DB)
    return new Response(null, { status: 202 })
  } catch {
    return new Response(null, { status: 400 })
  }
}
```

- 신호를 받은 자리에서 조직을 읽지 않는다(로그인한 사람이 없다). 표시만 하고, 다음에 로그인한 사람의 요청에서 `/api/org/directory` 로 다시 읽는다.
- 신호는 놓칠 수 있다 — 하루 한 번은 `If-None-Match` 로 직접 확인한다.

`/api/org/chart` 응답은 `people[]`(`id`·`sub`·`displayName`·`mail`·`jobTitle`·`department`·`managerId`) · `units[]`(`key`·`name`·`headId`·`parentKey`·`memberIds`·`childKeys`·`concurrent`(겸직 팀 — 점선 권장)·`size`·`depth`) · `rootKeys` · `unlinkedIds` · `complete`(false 면 일부가 빠졌을 수 있다) 다. 사진은 없다 — 아바타는 아래 "아바타".

### GET /api/graph/places — 회의실 목록

- 파라미터 없음. 응답 `{ places: { id, displayName, emailAddress?, capacity?, building?, floorLabel? }[] }` (Graph `$top=100`, pable studio 5분 캐시)
- `emailAddress` 가 availability 조회의 키.

### GET /api/graph/places/availability — 회의실 free/busy (한 번에)

- 쿼리: `start`·`end`(ISO 8601 필수, 최대 62일) / `interval`(15|30|60분, 기본 30) / `includeSubject`(기본 true — `false` 시 subject·location 제거, privacy 강화)
- 응답 `{ rooms: [{ id, displayName, emailAddress, slotMinutes, availabilityView, scheduleItems: [{ status, subject?, location?, isPrivate?, start, end }] }], errors: [{ chunkIndex, status, message }] }`
  - `availabilityView` = 슬롯 비트맵 문자열(0=Free 1=Tentative 2=Busy 3=OOF 4=WorkingElsewhere), `status` 는 free/tentative/busy/oof/workingElsewhere
  - 개인 일정(`isPrivate`)은 subject 가 `(비공개)` 로 치환. 부분 실패는 `errors[]` 에 누적되고 성공한 회의실은 정상 반환. 캐시 없음(실시간)
- **두 스코프 AND 게이트** — 하나만 승인된 앱은 403 `scope_mismatch`.

### GET /api/graph/me/calendar — 본인 캘린더

- 쿼리: `start`·`end` (ISO 8601 필수, 최대 90일)
- 응답 `{ events: { id, subject, start: {dateTime, timeZone}, end: {…}, location?, organizer?, isAllDay?, isCancelled?, isOrganizer?, responseStatus?: { response?, time? } }[] }` (시작시각 오름차순, 최대 250건)
- `isOrganizer` = 내가 주최자인가. `responseStatus.response` = 내 응답(`none`·`organizer`·`tentativelyAccepted`·`accepted`·`declined`·`notResponded`) — 아직 답하지 않은 초대는 `isOrganizer: false` + `notResponded`

### 일정 등록·수정·취소 — /api/graph/me/calendar/events (민감)

앱에서 확정한 약속·회의를 **로그인한 사람 명의로** Outlook 캘린더에 올린다. 그 사람이 주최자가 되고, 참석자를 넣으면 Microsoft 가 그 사람 이름으로 초대를 보내 각자의 캘린더에 들어간다(수락·거절은 각자 Outlook 에서, 또는 앱에서 아래 "받은 일정 초대에 응답"으로). 고치면 변경 알림이, 취소하면 취소 알림이 간다.

| 하려는 것 | 쓰는 것 |
|---|---|
| 앱에서 정한 일정을 사람들의 Outlook 캘린더에 올린다(시간 확정·회의 잡기·초대) | **일정 등록** — 확정한 사람이 주최자, 나머지는 참석자 |
| 회의실도 함께 잡는다 | 일정 등록의 `roomEmail` (회의실 목록·빈 시간은 위 `places`) |
| 앱 화면에서만 보는 일정·예약 목록 | 이 API 가 아니다 — 앱 데이터로 만든다 |
| 정해진 시각에 자동으로 일정을 만든다 | 만들지 않는다 — 아래 |

- **다른 사람의 캘린더에 직접 쓰지 않는다.** 언제나 로그인한 사람이 주최자이고 나머지는 참석자다. "모두의 캘린더에 넣어 줘"는 참석자로 초대하는 것으로 만든다.
- **로그인한 사람의 요청 처리 중에만 부른다**(확정 버튼을 누른 그 요청). 자동 발송용 키로 받은 서버 토큰으로는 부를 수 없다 — 아무도 앱을 쓰지 않을 때 자동으로 일정을 만드는 기능은 만들지 않는다.
- **이 앱이 만든 일정만 고치고 취소한다.** 사용자가 Outlook 에서 직접 만든 일정·다른 앱이 만든 일정은 없는 일정과 같은 404 `event_not_found` 다.

```ts
// lib/studio-calendar.ts — 서버 전용. 로그인한 사람의 요청 처리 중에 부른다(그 사람이 주최자가 된다)
import { getAccessToken } from '@/lib/portal-token'

export type StudioEvent = { id: string; webLink: string | null; iCalUId: string | null; joinUrl: string | null }
export type StudioEventInput = {
  subject: string
  start: string // 오프셋을 꼭 붙인다 — '2026-12-15T14:00:00+09:00'
  end: string
  attendees?: string[]
  optionalAttendees?: string[]
  roomEmail?: string
  location?: string
  body?: string
  contentType?: 'Text' | 'HTML'
  isAllDay?: boolean
  timeZone?: string // 종일 일정에만
  onlineMeeting?: boolean
}
/** 수정 — 바꿀 칸만. null 은 비움(body·location). onlineMeeting 은 못 바꾼다 */
export type StudioEventChanges = Partial<Omit<StudioEventInput, 'onlineMeeting' | 'body' | 'location'>> & {
  body?: string | null
  location?: string | null
}
export type StudioEventResult<T> =
  | { ok: true; value: T }
  // http = pable studio 가 거절(status·error·code 로 가른다) · 나머지는 getAccessToken() 의 까닭(dev_bypass 면 등록하지 않은 것)
  | { ok: false; reason: 'login_required' | 'unavailable' | 'dev_bypass' | 'http'; status?: number; error?: string; code?: string; blocked?: string[] }

async function call<T>(method: 'POST' | 'PATCH' | 'DELETE', path: string, body: unknown, pick: (json: unknown) => T): Promise<StudioEventResult<T>> {
  const access = await getAccessToken()
  if (!access.ok) return { ok: false, reason: access.reason }
  const res = await fetch(`${access.portalOrigin}${path}`, {
    method,
    headers: { Authorization: `Bearer ${access.token}`, ...(body === undefined ? {} : { 'Content-Type': 'application/json' }) },
    ...(body === undefined ? {} : { body: JSON.stringify(body) }),
    cache: 'no-store',
  })
  const json = (await res.json().catch(() => null)) as { error?: string; code?: string; blocked?: string[] } | null
  if (!res.ok) return { ok: false, reason: 'http', status: res.status, error: json?.error, code: json?.code, blocked: json?.blocked }
  return { ok: true, value: pick(json) }
}

/** requestId 는 확정 사건마다 하나 — 재시도할 때만 같은 값을 다시 쓴다(같은 값이면 일정은 한 건). 응답의 id 를 저장해 둔다 */
export function createStudioEvent(input: StudioEventInput, requestId: string) {
  return call('POST', '/api/graph/me/calendar/events', { ...input, requestId }, (json) => (json as { event: StudioEvent }).event)
}

/** 시간은 start·end 를 함께 보낸다. 참석자 칸은 하나라도 보내면 세 칸이 새 목록 전체다 */
export function updateStudioEvent(eventId: string, changes: StudioEventChanges) {
  return call('PATCH', `/api/graph/me/calendar/events/${encodeURIComponent(eventId)}`, changes, (json) => (json as { event: StudioEvent }).event)
}

export function cancelStudioEvent(eventId: string) {
  return call('DELETE', `/api/graph/me/calendar/events/${encodeURIComponent(eventId)}`, undefined, () => null)
}
```

- body(만들기): `subject`✱(255자) · `start`✱·`end`✱(ISO 8601, **오프셋 필수** — `+09:00` 이나 `Z`. 최대 31일) · `requestId`✱(`[A-Za-z0-9._:-]` 1~128자) + `attendees`·`optionalAttendees`(이메일, 합쳐 **200명**) · `roomEmail`(회의실 이메일 — `places` 의 `emailAddress`) · `location`(장소 이름) · `body`·`contentType`("Text" 기본|"HTML", 100KB) · `isAllDay`·`timeZone` · `onlineMeeting`(Teams 회의 링크) 선택. 주최자 본인 주소는 참석자에서 저절로 빠진다.
- **받지 않는 칸은 400 `unknown_field`** 다 — 반복 일정·첨부·미리 알림 시각은 없다. 사용자가 원하면 지어내지 말고 "반복 일정은 아직 안 돼요. 날짜마다 따로 등록해 드릴게요"처럼 안내한다.
- `requestId` — **확정 사건마다 하나**(예: `poll-42-confirm-1` — 레코드 + 사건 + 차수). 응답을 못 받아 다시 보낼 때는 같은 값을 그대로 쓴다(일정이 두 번 생기지 않는다). 시간이 바뀌었으면 새로 만들지 말고 저장해 둔 id 로 수정한다.
- 응답 201 `{ event: { id, webLink, iCalUId, joinUrl } }` — **`id` 를 앱 DB 에 저장한다**(수정·취소에 필요). 본인 캘린더 조회(`/api/graph/me/calendar`)가 주는 `id` 와 형식이 달라, 조회로 받은 id 는 수정·취소에 쓸 수 없다. `webLink` = Outlook 에서 여는 주소, `joinUrl` = Teams 회의 링크(`onlineMeeting: true` 일 때).
- 수정(PATCH)은 **바꿀 칸만** 보낸다. 시간은 `start`·`end` 를 함께 · `isAllDay` 를 안 보내면 지금 일정의 종일 여부를 따른다 · 참석자 칸(`attendees`·`optionalAttendees`·`roomEmail`)은 **하나라도 보내면 세 칸이 새 목록 전체**(안 보낸 칸은 빈 목록 — 한 명만 더할 때도 전체를 다시 보낸다) · `body`·`location` 에 `null` 은 비움 · `requestId`·`onlineMeeting` 은 못 바꾼다. 응답 200 `{ event }`. 취소(DELETE)는 200 `{ ok: true }`.
- 종일 일정: `isAllDay: true` + `start`·`end` 가 `timeZone`(기본 `Asia/Seoul`)의 **자정** — 끝은 마지막 날의 **다음 날 자정**(12월 15일 하루 = `2026-12-15T00:00:00+09:00` ~ `2026-12-16T00:00:00+09:00`). 종일이 아닌 일정에는 `timeZone` 을 보내지 않는다.
- 참석자·회의실 주소는 메일과 같은 **허용 도메인**만 — 하나라도 밖이면 일정 전체가 403 `attendee_domain_not_allowed`(막힌 주소는 `blocked[]`). 앱 화면에서 그 사람들을 빼고 다시 확정하게 한다.
- 오류는 `error`·`code` 로 가른다(문구 비교 금지):

| 응답 | 뜻 | 앱이 할 일 |
|---|---|---|
| 403 `consent_required` | 그 회사가 Microsoft 에서 일정 등록 권한에 관리자 동의를 하지 않았다 | **다시 로그인으로 보내지 않는다**(풀리지 않는다). 앱의 확정은 그대로 끝내고, 캘린더 등록만 건너뛴 뒤 사용자에게 "회사 관리자가 일정 등록 권한에 동의하면 캘린더에도 올라가요"라고 알린다. 일정 안내는 메일로 보낼 수 있다 |
| 401 | **스코프 미승인**(민감 스코프라 승인이 없으면 403 이 아니라 401 이다) · 다른 회사 계정으로 로그인한 세션 · 토큰 문제 | 되풀이해 부르지 않는다 — 서버 로그에 상태만 남기고 스코프 승인(아래 신청 안내)과 로그인한 회사를 확인 |
| 403 `portal_login_required` | 그 사람이 pable studio 에 로그인한 적이 없거나 Microsoft 동의가 풀렸다 | pable studio 에 로그인하도록 안내 |
| 403 `attendee_domain_not_allowed` · `organizer_domain_not_allowed` | 허용 도메인 밖의 주소 | 재시도하지 않는다 — `blocked[]` 의 사람을 빼게 한다 |
| 404 `mailbox_unavailable` | 그 계정의 메일함이 Microsoft 365 에 없다(자체 메일 서버를 쓰는 회사 등) | 재시도하지 않는다 — 그 사람에게는 캘린더 등록 없이 진행한다 |
| 404 `event_not_found` | 없는 일정이거나 이 앱이 만든 일정이 아니다(사용자가 Outlook 에서 지웠을 수 있다) | 저장해 둔 id 를 지우고, 필요하면 새 `requestId` 로 다시 등록 |
| 400 `invalid_request` + `code` | 칸 오류(`start_invalid` · `end_invalid` · `range_invalid` · `all_day_not_midnight` · `attendee_invalid` · `too_many_attendees` · `unknown_field` · `no_changes` 등 — `requestId` 가 없거나 모양이 틀려도 여기다) | 호출 오류 — 자동 재시도하지 않고 서버 로그에 `code` 만 남긴다 |
| 503 | 잠시 확인하지 못했다 | 같은 `requestId` 로 잠시 뒤 다시 |

- **캘린더 등록이 실패해도 앱의 확정은 되돌리지 않는다** — 확정을 앱 DB 에 먼저 저장하고, 등록 결과(일정 id 또는 실패 까닭)를 그 레코드에 남긴다. 실패한 건은 화면에 [캘린더에 다시 올리기]를 두어 같은 `requestId` 로 다시 부른다.
- 스코프 `graph.Calendars.ReadWrite` — 사용자가 pable studio "SSO 키 · 스코프" 창의 권한 목록에서 **"캘린더 일정 등록 (내 명의)"** 를 골라 신청 → 회사 관리자 승인(민감). 키는 바뀌지 않는다. 본인 캘린더 조회(`graph.Calendars.Read`)와는 별개의 스코프라, 둘 다 쓰면 둘 다 신청한다. 사용자에게: "앱이 Outlook 캘린더에 일정을 올리려면 'SSO 키 · 스코프' 창에서 '캘린더 일정 등록 (내 명의)'를 골라 신청해 주세요. 회사 관리자가 승인하면 쓸 수 있어요."
- 권한 목록에 그 항목이 없거나 호출이 JSON 이 아닌 404 로 끝나면, 그 pable studio 는 아직 일정 등록을 지원하지 않는 것이다 — "pable studio에서 아직 지원되지 않아요"라고 안내하고 메일 안내로 대신한다.

### 받은 일정 초대에 응답 — POST /api/graph/me/calendar/invitations/{id}/respond (민감)

로그인한 사람이 **받은** 초대에 수락·미정·거절로 답한다. 스코프는 일정 등록과 같은 `graph.Calendars.ReadWrite`(이미 받았으면 새로 신청하지 않는다).

- `{id}` 는 **본인 캘린더 조회**(`/api/graph/me/calendar`)가 준 `id` 다(`encodeURIComponent`) — 일정 등록이 돌려준 id 가 아니다. 초대 목록은 조회 결과에서 `isOrganizer: false` + `responseStatus.response: "notResponded"` 로 고른다(조회 스코프 `graph.Calendars.Read` 도 필요). 반복 일정은 조회가 준 그 회차에만 답한다.
- body: `response`✱(`"accept"`|`"tentative"`|`"decline"`) · `comment`(주최자에게 함께 보내는 글, 1,000자) · `sendResponse`(기본 true — false 면 주최자에게 알리지 않고, 이때 `comment` 는 못 보낸다). 응답 `{ ok: true, responseSent }` — `responseSent` 가 false 면 주최자에게는 가지 않고 내 캘린더에만 표시됐다(`sendResponse: false` 이거나, 주최자가 응답을 받지 않는 초대).
- **거절하면 그 일정이 본인 캘린더에서 사라진다** — 누르기 전에 화면에서 알린다. 응답은 사용자가 버튼을 누른 그 요청에서만 보낸다(자동 수락·자동 거절을 만들지 않는다).
- 오류: 404 `invitation_not_found`(없는 일정 — 목록을 다시 읽는다) · 409 `not_an_invitation`(본인이 주최한 일정) · 409 `event_cancelled`(취소된 일정) · 409 `response_not_requested`(주최자가 응답을 받지 않는 초대에 `comment` 를 보냄 — `comment` 없이 다시 답하게 한다) · 403 `recipient_domain_not_allowed`(회사 밖 주최자에게 `comment` 를 보냄 — `comment` 없이 다시 답하게 한다) · 403 `consent_required`·404 `mailbox_unavailable` 은 일정 등록과 같다.

### GET /api/graph/me/contacts — 본인 개인 연락처

- 조직 디렉터리가 아니라 사용자가 Outlook 에 직접 저장한 개인 주소록. 파라미터 없음.
- 응답 `{ contacts: { id, displayName, emailAddresses?: {name?, address?}[], businessPhones? }[] }` (최대 100건)

### 본인 메일함 — 읽기·답장·정리·자동응답 (민감)

**코드보다 먼저 같은 폴더의 `mailbox.md` 를 읽고 그 레시피·규칙대로 만든다** — 받은 메일은 남이 쓴 글이라 화면에 그대로 끼워 넣으면 안 되고, 앱 DB 에 저장하지 않는다.

- 목록만 필요한 위젯: `GET /api/graph/me/messages` — `folder`(기본 `inbox`) / `top`(1~50, 기본 20) / `unreadOnly` / `search`(글자·숫자·공백·`. @ _ -`, 128자까지. `unreadOnly` 와 동시 사용은 400 `search_filter_conflict`, `folder` 는 무시된다)
- 응답 `{ messages: { id, subject, from, receivedDateTime, bodyPreview, isRead, hasAttachments, importance, webLink, conversationId, flag }[], nextCursor }` — `webLink` 로 Outlook 웹에서 연다
- **언제나 로그인한 사람 본인의 메일함**이고, 그 사람의 요청 처리 중에만 부른다(서버 토큰 불가 — 크론으로 메일함을 감시하는 기능은 만들지 않는다).

### 프레즌스 — 단건 GET / 배치 POST

- 단건 `GET /api/graph/presence/{email}` — **본인 조회는 scope 면제**(JWT `sub` == email). 응답 `{ presence: { id, availability, activity } }` (`availability`: Available/Busy/DoNotDisturb/Away/BeRightBack/Offline/PresenceUnknown, `activity`: InACall·InAMeeting·OutOfOffice 등). 대상 미존재는 404
- 배치 `POST /api/graph/presence` — body `{ "emails": ["a@x.com", …] }` (1~650, dedupe·lowercase 정규화, 본인 면제 없음) → 응답 `{ presences: Record<email, GraphPresence | null>, errors: [{ email, error: 'not_found' | 'transient' | 'graph_error' }] }` — 부분 실패도 200
- 여러 명이면 **배치 권장** (50명 기준 Graph 호출 100 → 51).

### POST /api/graph/mail/send — 본인 명의 발송 (민감)

- body: `subject`✱·`body`✱·`to`✱(string[]) + `contentType`("Text" 기본|"HTML")·`cc`·`bcc`(숨은참조)·`fromName`·`replyTo`·`replyToName`·`attachments`(본문 이미지 — 아래 "메일 본문에 이미지 넣기" · 파일 — "메일에 파일 첨부하기") 선택. `to+cc+bcc` 최대 50명. 응답 `{ ok: true }`
- **메일 하나 크기 상한 3.75MB**(본문 + 본문 이미지·첨부 파일 base64, 첨부가 없어도) — 넘으면 보내지 않고 413 `code: mail_too_large`(다시 보내도 같다)
- **발신자는 JWT `sub` 강제** — `body.from` 을 보내도 무시된다(audit 에 `ignored_from` 기록). 표시 이름만 `fromName` 으로 변경 가능
- **발신·수신 도메인 모두 허용 목록(pable studio 전역 + 그 회사의 허용 도메인) 통과 필수** — 밖이면 403(받는 사람이 막혔으면 `code: recipient_domain_not_allowed` 와 막힌 주소 `blocked[]`). 신규 도메인은 pable studio 관리자에게 요청.
  회사가 **외부 메일을 허용**했으면(회사마다 — pable studio 시스템 관리자가 켠다) 본인 명의 메일은 회사 밖 주소로도 나간다(`replyTo`·`send-as`·일정 참석자는 그대로 막힌다). 앱이 미리 알 방법은 없다 — 403 의 `blocked[]` 를 보여 주고 "회사 밖 주소로는 보낼 수 없어요. 필요하면 pable studio 관리자에게 외부 메일 허용을 요청해 주세요."라고 안내한다.
- 받은 메일에 **답장·전달**하는 기능은 새 메일로 흉내 내지 말고 답장 API 로 만든다(`mailbox.md` — 원문 인용·대화 묶기를 메일 서버가 한다).

### POST /api/graph/mail/send-as — 시스템 계정 발송 (앱 스코프)

- `mail/send` 와 같은 body(`subject`✱·`body`✱·`to`✱ + `contentType`·`cc`·`fromName`·`replyTo`·`replyToName`·`attachments`(**본문 이미지만** — 파일 첨부와 `bcc` 는 안 된다), `to+cc` 최대 50명 · 크기 상한 3.75MB 도 같다). 응답 `{ ok: true, mailSource: "tenant" | "operator" }`. 사용자 로그인 무관(앱 권한) — 알림·리마인더 등 자동 발송용
- **로그인한 사람 없이 보낼 때**(예약·자동 발송) Bearer 는 자동 발송용 키로 받은 **서버 토큰**이다 — 코드는 `sso-v2.md` "자동 발송" 절(`lib/portal-server-token.ts`·`lib/system-mail.ts`)을 그대로 쓴다. 받는 사람·제목·내용은 앱이 정한다 — **로그인한 사용자가 보내는 메일**(동료에게 보내기·초대 등)은 `send-as` 가 아니라 위 `mail/send`(본인 명의)로 만든다(시스템 메일로 보내면 누가 보냈는지 남지 않는다)
- **`from` 을 보내지 마라.** 발신 계정은 **회사(tenant)별로 pable studio 관리자가 등록**한 시스템 메일 계정으로 고정이고, 주소는 앱에 공개되지 않는다. 어느 회사 계정이 쓰이는지는 **호출에 쓴 토큰의 `tenant_id` 클레임**이 정한다. 회사에 등록된 계정이 없으면 운영회사 주소로 대신 보내고(`mailSource: "operator"`) 이때 `fromName` 은 운영회사 이름으로 바뀐다
- **에러 분기는 아래 세 값으로만 하라.** 기계로 식별 가능한 값은 `error` 의 `system_mail_from_not_registered`·`system_mail_disabled`·`system_mail_unavailable` 뿐이고, 나머지 403 의 `error` 는 한국어 문구(`"허용되지 않은 발신 계정"`·`"허용되지 않은 발신 도메인"`·`"허용되지 않은 replyTo 도메인"`·`"허용되지 않은 수신 도메인"`)라 문자열 비교로 분기하면 문구가 바뀔 때 조용히 깨진다.
  - `system_mail_from_not_registered`(403) → **회사 설정 미비**(코드 문제 아님, 재시도 금지). 응답 `message` 에 사용자에게 그대로 보여줄 한국어 문구가 담겨 오니 그걸 우선 노출하고, 없으면 `reason` 별로 안내하라:
    - `domain_revoked` → 등록은 돼 있는데 그 주소의 도메인이 회사 허용 도메인에서 빠진 상태다(라벨도 '등록'이 아니라 '변경'). "**회사 관리 탭에서 허용 도메인을 확인한 뒤 ⋯ 메뉴 → '시스템 발신 메일 변경'** 으로 허용 도메인에 속한 주소를 다시 지정해 주세요" 라고 관리자에게 요청
    - `not_registered`(예전 pable studio 만 — 지금은 운영회사 주소로 대신 보낸다) → "pable studio 관리자에게 요청하세요: **관리자 화면 → 회사 관리 탭 → 회사 행의 ⋯ 메뉴 → '시스템 발신 메일 등록'**"
  - `system_mail_disabled`(403) → pable studio 전체의 시스템 발신 메일이 설정되지 않았다(회사 발신 계정도 대신 보낼 운영회사 주소도 없다) — **회사 관리자가 아니라 pable studio 운영사**가 고칠 문제다. 재시도하지 말고 응답 `message` 를 보여 주며 운영사에 알리도록 안내한다(회사가 자기 시스템 발신 계정을 등록해도 그 회사는 풀린다)
  - `system_mail_unavailable`(503) → 발신 계정을 잠시 확인하지 못했다 — 잠시 뒤 다시 보낸다(예약 발송이면 다음 실행에서)
  - 그 밖의 403 → **호출 설정 오류**(`from` 을 넣었거나, 발신·`replyTo`·수신 도메인이 화이트리스트 밖 — `"허용되지 않은 발신 계정"` 의 `reason` `from_mismatch`·`fallback_from_not_allowed` 포함). 재시도해도 안 풀리니 자동 재시도하지 말고, 응답 `error`(있으면 `blocked[]`)는 **서버 로그에만** 남기고 사용자에겐 "메일 발송이 거부됐어요" 수준으로 끝내라
- 앱별로 바꿀 수 있는 건 **표시 이름·회신 경로뿐**: `fromName: "가입 알림"` + `replyTo: "support@…"` → 수신자에겐 `"가입 알림" <등록된 발신 계정 주소>` 로 보이고 회신은 replyTo 로 간다. `replyTo` 도메인도 화이트리스트 검사 대상
- ⚠️ **`fromName` 에 최종 사용자 입력을 그대로 넣지 마라.** pable studio는 이 값을 검사 없이 표시 이름으로 쓰므로, 폼 이름란에 `보안팀 <security@회사도메인>` 같은 값이 들어오면 **정상 발신 계정에서 온 사칭 메일**이 만들어진다. 앱이 정한 상수를 쓰고, 굳이 사용자 값을 쓴다면 `<>` 를 제거하고 길이를 제한하라
- 수신 도메인 화이트리스트 동일 적용. 단 활동 로그에 남는 건 **발신 계정 미등록·도메인 회수·`from` 불일치**로 거부된 호출뿐이다(pable studio 활동 로그 → **시스템 메일** 필터) — 형식·수신 도메인 오류는 기록되지 않으니 관리자에게 "로그를 보라"고 안내하지 마라

### 메일 본문에 이미지 넣기 (mail/send · send-as 공통)

HTML 메일(`contentType: "HTML"`) 본문에 이미지를 넣는 길은 둘이다. 한 메일에 섞어 써도 된다.

| 방법 | 쓰는 법 | 언제 |
|---|---|---|
| 공개 이미지 주소 | `<img src="https://…/logo.png" alt="…">` | 이미 공개 주소에 있는 고정 이미지(로고 등). 받는 사람의 메일 프로그램이 그 주소에서 받아 오므로 Outlook 이 "사진 다운로드"를 누르게 할 수 있고, **로그인이 필요한 주소·localhost·PAX 미리보기 주소·사내 주소는 받는 사람에게 안 보인다** |
| **인라인 첨부(CID)** | 본문 `<img src="cid:chart1" alt="…">` + body `attachments` | 앱이 만든 이미지(차트·QR·도장·캡처 등). 메일 안에 들어가 바로 보인다 |

```json
{
  "subject": "주간 리포트", "contentType": "HTML", "to": ["kim@회사도메인"],
  "body": "<p>이번 주 요약</p><img src=\"cid:chart1\" alt=\"매출 차트\" width=\"600\">",
  "attachments": [{ "contentId": "chart1", "isInline": true, "contentBytes": "<PNG 파일의 base64>", "name": "chart.png" }]
}
```

- `contentId`✱ — 본문의 `cid:` 뒤 값과 **대소문자까지 같게**. 영문·숫자와 `. _ @ -`, 1~100자, 한 메일 안에서 겹치지 않게
- `contentBytes`✱ — 이미지 파일의 **순수 base64**(`data:` 접두사·줄바꿈 없이 — Node 는 `buffer.toString('base64')`)
- `isInline` 은 `true`(`contentId` 가 있으면 생략해도 된다). `name` 은 선택. `contentType` 은 보내도 쓰이지 않는다(파일 내용으로 판정)
- **PNG·JPEG·GIF 만** 받는다 — SVG·WebP 는 PNG 로 바꿔 보낸다(차트 라이브러리가 SVG 를 주면 PNG 로 그려서). 한 메일에 **10개**, 합쳐서 **2.5MB**(디코딩한 크기)까지 — 큰 사진은 줄여서(JPEG·폭 1200px 안팎)
- 본문의 `cid:` 는 모두 첨부가 있어야 하고, **본문 이미지도 모두 본문에서 써야 한다**(안 쓰는 이미지는 거부 — 파일로 붙이려면 아래 "메일에 파일 첨부하기"). 본문 이미지는 HTML 메일에만.
  참조로 세는 자리는 `<img src>`·`background=`·CSS `url()` 뿐이다 — `srcset`·SVG `<image href>` 로 쓰지 말고 `<img src="cid:…">` 로 쓴다. 주석 `<!-- -->` 안의 `cid:` 는 세지 않는다(Outlook 조건부 주석 `<!--[if mso]>` 안은 센다)
- **본문에 `data:` 이미지 주소를 직접 넣지 마라** — Outlook 등에서 안 보이는 일이 많다. 인라인 첨부로 보낸다
- 이미지마다 `alt` 를 넣는다 — 이미지를 막아 둔 메일 프로그램과 pable studio 알림함 사본(512KB 안에 드는 이미지만 넣는다)에서 그 글자가 보인다
- 이미지 검사는 필드(`subject`·`body`·`to`)·도메인 검사 뒤에 한다. 오류는 `code` 로 가른다(문구 비교 금지): 400 `attachments_invalid` · `too_many_attachments` · `attachments_need_html` · `attachment_not_inline`(`send-as` 에 파일 첨부) · `attachment_content_id_invalid` · `attachment_content_id_duplicate` · `attachment_bad_base64` · `attachment_not_image` · `attachment_cid_missing` · `attachment_unreferenced`(+ `index`·`contentId`), 413 `attachments_too_large` · `mail_too_large`. **모두 호출 설정 오류라 자동 재시도하지 말고** 서버 로그에 `code` 만 남긴다

### 메일에 파일 첨부하기 (mail/send 만)

PDF·엑셀·문서 같은 일반 첨부는 **로그인한 사람이 보내는 메일**(`mail/send`)에만 된다. 본문 이미지와 섞어 보낼 수 있고, 글자 메일(`contentType: "Text"`)에도 된다.

```json
{ "attachments": [{ "name": "견적서.pdf", "contentType": "application/pdf", "isInline": false, "contentBytes": "<파일의 base64>" }] }
```

- `name`✱(확장자까지, 100자) · `contentBytes`✱(순수 base64) · `contentType` 선택. `contentId` 는 넣지 않는다. 한 메일에 **10개**
- 크기는 메일 하나 상한 3.75MB 를 함께 쓴다 — base64 로 늘어나므로 **파일은 합쳐서 약 2.8MB** 까지다. 앱에서 보내기 전에 크기를 확인해 알린다
- 더 큰 파일(25MB 까지)은 초안을 만들어 나눠 올린다(`mailbox.md` "초안" — `graph.Mail.ReadWrite` 스코프와 회사의 Microsoft 관리자 동의가 더 필요하다). 그 권한이 없으면 앱의 파일 링크(로그인해서 여는 화면)를 본문에 넣는다
- **시스템 메일(`send-as`)은 일반 첨부를 받지 않는다** — "자동으로 보내는 메일에는 파일을 붙일 수 없어요. 파일은 링크로 넣어 드릴게요"라고 안내하고 앱의 파일 링크를 본문에 넣는다
- 오류는 `code` 로 가른다: 400 `attachment_name_missing` · `too_many_files` · `attachment_bad_base64` · 413 `mail_too_large`. 자동 재시도하지 않는다. `isInline: false` 로 보냈는데 `attachment_not_inline` 이면 그 pable studio 는 아직 파일 첨부를 지원하지 않는 것이다 — 파일 링크로 대신한다

### POST /api/notifications/send — 알림만 보내기 (메일 없이)

받는 사람의 pable studio **알림함(🔔)** 에 이 앱의 알림을 한 줄 남긴다. 그 회사가 Teams 를 쓰면 받는 사람 설정에 따라 Teams 활동 알림으로도 간다(알림함의 사본 — Teams 에만 보내는 길은 없다). 누르면 이 앱 첫 화면이 열린다.

| 하려는 것 | 쓰는 것 |
|---|---|
| 내용을 전한다(보고서·안내문·회의록·영수증 — 읽고 끝나는 것) | 메일(`mail/send` · `send-as`) |
| 앱을 쓰던 사람이 일으킨 일을 다른 사람에게 알리고 앱으로 데려온다(결재 요청·반려·댓글·멘션·담당 배정 — 할 일은 앱에서) | **알림** |
| 정해진 시각에 알린다(마감 임박·매일 아침 요약 — 그때 앱을 쓰는 사람이 없다) | 시스템 메일(`send-as` — 자동 발송용 키, `sso-v2.md` "자동 발송" 절) |
| 꼭 받아야 한다 | 알림을 보내고, 결과가 `delivered`·`duplicate` 가 아닌 사람에게만 메일로 |

- "알림 보내 줘"·"알려 줘"는 위 표로 고르고, 어느 쪽인지 애매하면 사용자에게 묻는다. **알림을 메일로 대신 만들지 마라.**
- 메일 API 도 기본으로 알림함에 메일 사본 알림을 남긴다 — 같은 일로 메일과 알림을 둘 다 보내면 한 사람에게 두 번 간다. 둘 다 보낼 때는 메일 body 에 `notify: false`(메일만).
- **로그인한 사람의 요청 처리 중에만 부른다**(그 사람의 접근 토큰). 자동 발송용 키로 받은 서버 토큰으로 부르지 마라 — 개발 중인 앱의 키는 거절되고(401 또는 403 `server_token_not_allowed`), 이 스킬의 서버 토큰은 시스템 메일에만 쓴다.

```ts
// lib/studio-notify.ts — 서버 전용. 로그인한 사람의 요청 처리 중에 부른다(접근 토큰은 그 사람이 로그인해 있을 때만 받는다)
import { getAccessToken } from '@/lib/portal-token'

export type NoticeStatus = 'delivered' | 'duplicate' | 'not_delivered' | 'daily_cap' | 'unavailable'
// 보낸 값 그대로 돌아온다 — 고유키로 보냈으면 sub, 이메일로 보냈으면 email(소문자)
export type NoticeDelivery = { sub?: string; email?: string; status: NoticeStatus }
export type NoticeResult =
  | { ok: true; delivered: number; results: NoticeDelivery[] }
  // http = pable studio 가 거절(status·code 로 가른다) · 나머지는 getAccessToken() 의 까닭(dev_bypass 면 보내지 않은 것)
  | { ok: false; reason: 'login_required' | 'unavailable' | 'dev_bypass' | 'http'; status?: number; code?: string }

/**
 * to 는 받는 사람의 고유키(그 사람의 portal_sub · 목록의 sub). 고유키를 모르면 이메일도 된다 — 섞어 보내도 된다.
 * title 앞에는 pable studio 가 앱 이름을 붙인다("{앱 이름} · {title}") — title 에 앱 이름을 또 넣지 않는다.
 * dedupeKey 는 알릴 사건마다 하나(레코드 + 사건 종류 + 차수) — 재시도할 때만 같은 값을 다시 쓴다.
 */
export async function sendStudioNotice(to: string[], title: string, dedupeKey: string): Promise<NoticeResult> {
  const access = await getAccessToken()
  if (!access.ok) return { ok: false, reason: access.reason }
  const res = await fetch(`${access.portalOrigin}/api/notifications/send`, {
    method: 'POST',
    headers: { Authorization: `Bearer ${access.token}`, 'Content-Type': 'application/json' },
    body: JSON.stringify({ to, title, dedupeKey }),
    cache: 'no-store',
  })
  if (!res.ok) {
    const code = ((await res.json().catch(() => null)) as { code?: string } | null)?.code
    return { ok: false, reason: 'http', status: res.status, code } // 400 = 호출 오류 · 401·403 = 권한 · 503 = 잠시 뒤 다시
  }
  const data = (await res.json()) as { delivered: number; results: NoticeDelivery[] }
  return { ok: true, delivered: data.delivered, results: data.results }
}
```

- body: `to`✱(받는 사람 1~50명 — **고유키 `sub`**, 모르면 이메일) · `title`✱(한 줄 100자 — Teams 에는 앱 이름 포함 앞 80자) · `dedupeKey`(`[A-Za-z0-9._:-]` 1~64자). **링크·본문은 받지 않는다**(`link`·`body` 를 보내도 버린다) — 누르면 언제나 앱 첫 화면이니, 받은 사람이 할 일을 첫 화면에서 보여 준다.
- `dedupeKey` — 같은 키로 다시 보내면 이미 받은 사람에게 두 번 쌓이지 않는다. pable studio 는 이 키를 **앱마다·받는 사람마다 90일 동안** 기억한다. 그래서 **알릴 사건마다 다른 키**를 만든다 — 레코드 id 만 쓰면(`approval-123`) 같은 건의 다음 알림(반려·재요청)이 `duplicate` 로 조용히 빠진다. 예: `approval-123-requested-2`(레코드 + 사건 종류 + 차수). 재시도할 때는 같은 키를 그대로 쓴다. 빼면 요청마다 새 키라 재시도하면 두 번 간다(그래서 레시피는 필수로 받는다).
- 받는 사람 = 토큰 회사 구성원 중 **pable studio 에 로그인한 적이 있고 이 앱을 쓸 수 있는 사람**(pable studio 로그인과 같은 판정 — 개발 중인 앱이면 같은 회사 구성원, 출품 전 공모전 앱이면 등록자와 회사 관리자만). 보낸 사람 자신도 받을 수 있다.
- **받는 사람은 고유키로** — 앱에 저장한 담당자·결재자의 `sub` 를 그대로 넣는다(위 "사람을 저장할 때"). 이메일로 보내면 그 주소를 지금 쓰는 사람에게 간다. `sub` 가 없는 사람은 pable studio 에 로그인한 적이 없어 알림을 받을 수 없다 — 꼭 알려야 하면 메일로 보낸다.
- 응답 200 `{ ok: true, delivered, results: [{ sub, status } 또는 { email, status }] }` — 사람마다 `status` 로 처리한다. **보낸 값 그대로** 돌아온다(중복은 뺀다): 고유키는 보낸 글자 그대로 맞춰 보고, 이메일은 pable studio 가 소문자로 바꾸므로 소문자로 비교한다. 고유키의 이메일은 알려 주지 않는다.

| `status` | 뜻 | 앱이 할 일 |
|---|---|---|
| `delivered` | 알림함에 남겼다 | — |
| `duplicate` | 같은 `dedupeKey` 로 이미 받았다 | — (새 사건인데 이것이 나오면 키가 사건마다 다르지 않은 것이다) |
| `not_delivered` | 남기지 못했다(회사 구성원이 아님·pable studio 에 로그인한 적 없음·이 앱을 쓸 수 없음 — 까닭은 알려 주지 않는다) | 꼭 알려야 하면 그 사람에게 메일로(주소는 구성원 목록이나 앱의 사용자 표에서). 같은 요청을 되풀이하지 않는다 |
| `daily_cap` | 이 앱의 24시간 500명 상한 | 나중에 다시 |
| `unavailable` | pable studio 가 잠시 확인하지 못했다 | 같은 `dedupeKey` 로 잠시 뒤 다시 |

- 오류는 `code` 로 가른다(문구 비교 금지): 400 `body_required` · `to_required` · `too_many_recipients` · `invalid_recipient` · `title_required` · `title_too_long` · `invalid_dedupe_key` — 호출 오류라 자동 재시도하지 않는다.
  401 은 **스코프 미승인**(이 API 는 스코프가 없으면 403 이 아니라 401 이다) · 다른 회사 계정으로 로그인한 세션 · 토큰 문제다 — 되풀이해 보내지 말고 서버 로그에 상태만 남긴 뒤 스코프 승인과 로그인한 회사를 확인한다.
  403 `server_token_not_allowed` 는 개발 중인 앱의 자동 발송용 키로 부른 것이다(위 — 부르지 않는다). 503 은 잠시 뒤 다시.
- 상한: 한 요청 50명 · 앱마다 24시간 500명 · Teams 는 받는 사람마다 1시간 10건(모든 앱 합 — 넘으면 알림함에만). 알림함 줄은 90일 남는다.
- 스코프 `portal.Notifications.Send` — 사용자가 pable studio "SSO 키 · 스코프" 창의 권한 목록에서 **"스튜디오 알림 보내기"** 를 골라 신청 → 회사 관리자 승인(민감). 목록 위쪽에 없으면 '시스템 권한' 묶음을 펼친 안에 있다. 키는 바뀌지 않는다. 사용자에게: "앱이 pable studio 알림을 보내려면 'SSO 키 · 스코프' 창에서 '스튜디오 알림 보내기'를 골라 신청해 주세요(목록에 안 보이면 '시스템 권한'을 펼쳐 주세요). 회사 관리자가 승인하면 바로 쓸 수 있어요."

## 스코프 신청

- 스코프 = "이 앱이 pable studio를 통해 호출할 수 있는 리소스 범위". 사용자가 pable studio **"SSO 키 · 스코프"** 창에서 필요한 스코프만 골라 신청 → 관리자 승인. **키는 바뀌지 않는다**(재배선·재배포 불필요, 다음 로그인부터 반영).
- **위임 스코프**(`graph.me.*`, 캘린더·메일·프레즌스 등)는 해당 사용자가 **pable studio에 최소 1회 로그인**했어야 한다(Microsoft refresh_token 저장). 미로그인 시 **403 `portal_login_required`** — 재시도로 안 풀리고 사용자가 pable studio에서 동의해야 함.
- **민감 스코프**(메일 조회·발송·정리·자동응답·알림 보내기·일정 등록·조직 조회 등)는 매 호출마다 서버가 DB로 재확인 → 관리자가 회수하면 토큰이 유효해도 즉시 차단.
- **조직 조회**(`portal.Org.Read` — 부서·직책·직급·담당 업무를 오래가는 조직 id 로) — 사용자가 "SSO 키 · 스코프" 창에서 **"조직 조회"** 를 골라 신청 → 회사 관리자 승인(민감). 이미 `graph.User.Read.All`(구성원 목록)을 받은 앱은 새로 신청하지 않아도 `/api/org/me` · `/api/org/directory` 를 부를 수 있다. 거꾸로 '조직 조회'만 받아도 조직도(`/api/org/chart`)까지 된다 — 조직 때문에 구성원 목록 권한을 더 신청하게 하지 마라. 사용자에게: "부서·직책을 쓰려면 'SSO 키 · 스코프' 창에서 '조직 조회'를 골라 신청해 주세요. 회사 관리자가 승인하면 바로 쓸 수 있어요."
- **회사의 Microsoft 관리자 동의가 더 필요한 스코프 셋** — 일정 등록·초대 응답(`graph.Calendars.ReadWrite`) · 메일 정리와 초안(`graph.Mail.ReadWrite`) · 자동응답과 메일 필터(`graph.MailboxSettings.ReadWrite`). 스코프 승인과 별개로, 회사마다 그 회사의 Microsoft 365 전역 관리자가 한 번 승인한다.
  승인됐는데 **403 `consent_required`** 면 앱·사용자가 풀 수 없다 — **다시 로그인으로 보내지 말고** 그 기능만 건너뛰거나 숨긴 뒤 안내한다: "이 기능은 회사의 Microsoft 365 관리자 승인이 한 번 더 필요해요. pable studio 관리자에게 '회사 관리 › Microsoft 권한 승인'의 링크로 승인해 달라고 요청해 주세요."
- **메일함 스코프** — 신청 창의 이름은 "메일 조회"(`graph.Mail.Read` — 본문·첨부까지), "메일 발송 (내 명의)"(`graph.Mail.Send`), "메일 정리 (내 메일함)"(`graph.Mail.ReadWrite`), "자동응답·메일 필터 (내 메일함)"(`graph.MailboxSettings.ReadWrite`)다. 무엇에 무엇이 필요한지는 `mailbox.md` 첫 표.

## 아바타(프로필 사진)

SSO JWT에는 사진이 없다(용량). 두 가지:
1. **이니셜 아바타**(권장): `name`으로 이니셜 생성.
2. **실제 사진**: `GET /api/org/users/{email}` 응답의 `photo`(data URI). **본인 조회는 별도 scope 없이** 가능 → 로그인 사용자 아바타 표시엔 추가 권한 불필요.

## 에러 / 키 회전

- `401` = 인증 실패(토큰 검증 실패·승인 스코프 0·다른 회사 토큰). `403 scope_mismatch` = 앱의 `granted_scopes` 에 요구 스코프 없음(승인 필요). `403 portal_login_required` = 위임 스코프인데 사용자 pable studio 미로그인/동의 회수 — 재시도로 안 풀림. `403 consent_required` = 회사가 그 기능의 Microsoft 권한에 관리자 동의를 하지 않음(일정 등록·초대 응답·메일 정리·자동응답) — 다시 로그인해도 안 풀림. `403 login_token_required` = 기존 앱의 세션 토큰으로는 부를 수 없는 기능(초대 응답·메일 본문·답장 등) — 다시 로그인해도 같음. `404 mailbox_unavailable` = 그 계정의 메일함이 Microsoft 365 에 없음(캘린더·메일·연락처·회의실 위임 API 공통) — 재시도하지 말고 그 기능을 숨기거나 안내. `400 invalid_request` = 쿼리·바디 검증 실패(code 필드로 세분). `502` = pable studio→Microsoft Graph 호출 실패. `503 transient` = 일시 오류, 잠시 후 재시도.
- **키 재발급**: 스코프를 바꿔도 키는 그대로다. 키를 재발급했을 때만 이전 키가 1시간 함께 통과하고(유출 대응이면 즉시 중단) `SSO_CLIENT_SECRET` 을 새 값으로 교체한다(`claim_portal_sso_key` force → 재배포). 재발급은 등록마다 24시간에 3번까지(넘으면 `429 rotate_limit`).
