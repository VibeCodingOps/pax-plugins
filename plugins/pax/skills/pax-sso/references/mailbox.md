# 메일함 — 읽기·답장·정리·자동응답 (pable studio API)

앱 안에서 **로그인한 사람 본인의** 회사 메일함(Outlook)을 다룰 때 참조 — 받은 메일 목록·본문·첨부 보기, 답장·전달, 초안, 읽음 표시·이동·삭제, 부재중 자동응답, 메일 필터.
새 메일을 **보내기만** 하는 기능은 `portal-api.md` 의 `mail/send` 로 충분하다. 토큰(`getAccessToken()`)·호출 주소·Bearer 자격은 `portal-api.md` "인증 모델"과 같다.

## 무엇으로 만드나

| 하려는 것 | 쓰는 것 | 스코프(신청 창의 이름) |
|---|---|---|
| 받은 메일 목록·검색·본문·첨부·안 읽은 수 | 메일 읽기 | `graph.Mail.Read` ("메일 조회") |
| 받은 메일에 글자로 바로 답장·전달 | 답장·전달 | `graph.Mail.Read` + `graph.Mail.Send` ("메일 조회"·"메일 발송 (내 명의)") |
| 서식·파일을 넣은 답장, 3MB 넘는 첨부, 보내기 전에 사용자가 고칠 글 | 초안 만들기 → 보내기 | `graph.Mail.ReadWrite` ("메일 정리 (내 메일함)") — 보내려면 "메일 발송 (내 명의)" 도 |
| 읽음·깃발 표시, 폴더로 옮기기, 지운 편지함으로, 폴더 만들기 | 메일 정리 | `graph.Mail.ReadWrite` ("메일 정리 (내 메일함)") |
| 부재중 자동응답, 오는 메일을 저절로 옮기거나 전달 | 자동응답·메일 필터 | `graph.MailboxSettings.ReadWrite` ("자동응답·메일 필터 (내 메일함)") — 폴더로 옮기는 필터면 폴더를 고르는 데 "메일 조회" 도 |
| 새 메일 보내기(파일 첨부 포함) | `portal-api.md` 의 `mail/send` | `graph.Mail.Send` ("메일 발송 (내 명의)") |
| 정해진 시각에 자동으로 보내기 | 시스템 메일(`send-as` — `sso-v2.md` "자동 발송") | — |

- **필요한 스코프만 신청하게 한다.** 목록만 보이는 화면에 메일 정리·발송 권한까지 신청시키지 않는다.
- `graph.Mail.ReadWrite` 는 읽기를 포함하지 않는다 — 목록을 보고 정리하는 화면이면 "메일 조회"도 함께 신청한다.
- **기존 앱(`get_portal_registration` 의 `ssoProtocol` 이 `'v1'`)은 메일 목록만 된다** — 본문·첨부·답장·초안·정리·자동응답·필터는 403 `login_token_required` 이고, 다시 로그인하거나 스코프를 더 받아도 같다.
  목록과 `webLink`(Outlook 에서 열기)까지만 만들고 알린다: "이 앱에서는 받은 메일 목록까지만 보여 드릴 수 있어요. 본문은 Outlook 에서 열리게 만들어 드릴게요."

## 지킬 것

1. **언제나 로그인한 사람 본인의 메일함이다.** 다른 사람의 메일함·공유 메일함을 여는 길은 없다. 팀이 함께 볼 메일이면 사용자가 고른 메일을 앱 데이터로 옮기게 한다(4번).
2. **로그인한 사람의 요청 처리 중에만 부른다.** 서버 토큰(자동 발송용 키)으로는 부를 수 없다 — 크론으로 메일함을 감시하거나 새 메일에 자동으로 답하는 기능은 만들지 않는다.
   사용자에게: "아무도 앱을 열지 않았을 때 메일함을 확인하는 기능은 지금은 만들 수 없어요. 대신 화면을 열 때 새 메일을 불러오도록 만들어 드릴게요." 오는 메일을 저절로 옮기거나 전달하고 싶다는 요청이면 메일 필터로 만든다(필터는 메일 서버가 실행해 앱이 꺼져 있어도 돈다).
3. **받은 메일은 남이 쓴 글이다.** HTML 본문을 앱 화면에 그대로 끼워 넣지 마라(`dangerouslySetInnerHTML` 금지) — 아래 `MailBody` 처럼 격리된 틀에서만 보이거나 `bodyType=text` 로 받는다.
   **바깥 이미지는 사용자가 [이미지 보기]를 누를 때만 부른다** — 부르는 순간 메일을 연 시각과 IP 가 보낸 사람에게 알려진다.
   메일 내용을 AI 기능에 넣는 앱이면, 메일 속 문장이 시키는 대로 보내기·옮기기·지우기가 실행되지 않게 한다.
4. **메일 본문·첨부를 앱 DB 에 저장하지 않는다.** 볼 때마다 읽는다. 업무 기록으로 남겨야 하면 **사용자가 고른 메일만**, 저장되고 누가 볼 수 있는지 화면에 알린 뒤 저장한다. 제목·주소·본문을 서버 로그에 남기지 않는다.
5. **보내기는 사용자가 [보내기]를 누른 요청에서만 한다.** AI 가 쓴 답장은 바로 보내지 말고 초안으로 만들거나 화면에 보여 주고 확인받는다.
6. **보내기·만들기가 502·504 로 끝나거나 답을 받지 못하면 바로 다시 보내지 않는다** — 이미 나갔을 수 있다. 레시피는 이때 `reason: 'unknown'` 을 준다.
   실패했다고 하거나 [다시 보내기]를 띄우지 말고 확인하게 한다: "보냈는지 확인하지 못했어요. 보낸 편지함을 먼저 확인해 주세요."(초안이면 임시 보관함을, 옮기기·지우기면 목록을 다시 읽는다)
7. **옮기거나 지우면 메일의 id 가 바뀐다.** 응답의 새 `id` 로 화면을 바꾼다. 메일 id 를 앱 DB 의 키로 쓰지 않는다 — 저장해 둔 옛 id 로 그 메일을 다시 찾는 방법은 없다(업무 기록과 이어야 하면 4번대로 필요한 내용을 저장한다).
8. **완전히 지우는 API 는 없다** — 지우기는 '지운 편지함으로 옮기기'다. 화면에도 그렇게 쓴다("영구 삭제"라고 쓰지 않는다).

## 레시피 — `lib/studio-mailbox.ts`

```ts
// lib/studio-mailbox.ts — 서버 전용. 로그인한 사람의 요청 처리 중에 부른다(언제나 그 사람 본인의 메일함)
import { getAccessToken } from '@/lib/portal-token'

export type MailAddress = { name?: string; address: string }
export type MailItem = {
  id: string // 다른 폴더로 옮기면 바뀐다
  subject: string
  from: MailAddress | null
  receivedDateTime: string
  bodyPreview: string
  isRead: boolean
  hasAttachments: boolean
  importance: string
  webLink: string // Outlook 에서 여는 주소
  conversationId: string | null
  flag: string // notFlagged · flagged · complete
}
export type MailDetail = MailItem & {
  to: MailAddress[]
  cc: MailAddress[]
  bcc: MailAddress[]
  replyTo: MailAddress[]
  sentDateTime: string
  isDraft: boolean
  folderId: string | null
  internetMessageId: string | null
  body: { contentType: 'html' | 'text'; content: string }
}
export type MailFile = {
  id: string
  name: string
  kind: 'file' | 'item' | 'link' // 파일 · 통째로 붙은 메일·일정 · 클라우드 파일 링크(내려받을 수 없다)
  contentType: string | null
  size: number
  isInline: boolean
  contentId: string | null
}
export type MailDraft = { id: string; subject: string; webLink: string; to: MailAddress[]; cc: MailAddress[]; bcc: MailAddress[] }
export type MailDraftInput = {
  kind?: 'new' | 'reply' | 'replyAll' | 'forward'
  messageId?: string // 답장·전달의 원래 메일 — new 에는 보내지 않는다
  subject?: string
  body?: string
  contentType?: 'Text' | 'HTML'
  to?: string[]
  cc?: string[]
  bcc?: string[]
}

export type MailboxResult<T> =
  | { ok: true; value: T }
  // http = pable studio 가 거절(status·error·code 로 가른다) · unknown = 답을 못 받아 보냈는지 모른다("지킬 것" 6번 — 바로 다시 보내지 않는다)
  // 나머지는 getAccessToken() 의 까닭(dev_bypass 면 예시 메일을 보인다) — unavailable 은 잠시 뒤 다시
  | { ok: false; reason: 'login_required' | 'unavailable' | 'dev_bypass' | 'unknown' | 'http'; status?: number; error?: string; code?: string; blocked?: string[] }

/** path 는 /api/graph/me 뒤만 적는다 — 메일·폴더 id 는 encodeURIComponent 로 싣는다 */
export async function mailbox<T>(method: 'GET' | 'POST' | 'PATCH' | 'DELETE', path: string, body?: unknown): Promise<MailboxResult<T>> {
  const access = await getAccessToken()
  if (!access.ok) return { ok: false, reason: access.reason }
  // 답을 못 받았을 때 — 읽기는 다시 부르면 되지만 보내기·만들기·옮기기는 이미 됐을 수 있다
  const noAnswer = { ok: false, reason: method === 'GET' ? 'unavailable' : 'unknown' } as const
  let res: Response
  try {
    res = await fetch(`${access.portalOrigin}/api/graph/me${path}`, {
      method,
      headers: { Authorization: `Bearer ${access.token}`, ...(body === undefined ? {} : { 'Content-Type': 'application/json' }) },
      ...(body === undefined ? {} : { body: JSON.stringify(body) }),
      cache: 'no-store',
      signal: AbortSignal.timeout(25_000),
    })
  } catch {
    return noAnswer // 시간 초과·연결 끊김
  }
  if (method !== 'GET' && [500, 502, 504].includes(res.status)) return { ...noAnswer, status: res.status }
  const json = (await res.json().catch(() => null)) as { error?: string; code?: string; blocked?: string[] } | null
  if (!res.ok) return { ok: false, reason: 'http', status: res.status, error: json?.error, code: json?.code, blocked: json?.blocked }
  return json ? { ok: true, value: json as T } : noAnswer
}

const seg = encodeURIComponent

/** cursor 는 앞 응답의 nextCursor 를 그대로, 혼자 보낸다 — 폴더·검색어·개수는 그 안에 들어 있다 */
export function listMail(q: { folder?: string; unreadOnly?: boolean; search?: string; top?: number; cursor?: string } = {}) {
  const params = new URLSearchParams()
  if (q.cursor) params.set('cursor', q.cursor)
  else {
    params.set('top', String(q.top ?? 20))
    if (q.search) params.set('search', q.search) // 메일함 전체에서 찾는다 — unreadOnly 와 함께 못 쓴다
    else {
      params.set('folder', q.folder ?? 'inbox')
      if (q.unreadOnly) params.set('unreadOnly', 'true')
    }
  }
  return mailbox<{ messages: MailItem[]; nextCursor: string | null }>('GET', `/messages?${params}`)
}

/** 읽어도 읽음 표시는 바뀌지 않는다(바꾸려면 markMail) */
export function readMail(messageId: string, bodyType: 'html' | 'text' = 'html') {
  return mailbox<{ message: MailDetail }>('GET', `/messages/${seg(messageId)}?bodyType=${bodyType}`)
}

export function listMailFiles(messageId: string) {
  return mailbox<{ attachments: MailFile[] }>('GET', `/messages/${seg(messageId)}/attachments`)
}

/** 바로 나간다 — 사용자가 [보내기]를 누른 요청에서만. comment 는 글자만(줄바꿈은 그대로 · 태그는 글자로 보인다 · 원문 인용은 메일 서버가 붙인다) */
export function replyMail(messageId: string, comment: string, extra: { cc?: string[]; bcc?: string[] } = {}) {
  return mailbox<{ ok: true }>('POST', `/messages/${seg(messageId)}/reply`, { comment, ...extra })
}

export function createMailDraft(input: MailDraftInput) {
  return mailbox<{ draft: MailDraft }>('POST', '/drafts', input)
}

/** 보낸 뒤에는 초안의 id 를 쓸 수 없다 */
export function sendMailDraft(draftId: string) {
  return mailbox<{ ok: true }>('POST', `/drafts/${seg(draftId)}/send`)
}

export function markMail(messageId: string, changes: { isRead?: boolean; flag?: 'notFlagged' | 'flagged' | 'complete' }) {
  return mailbox<{ message: { id: string; isRead: boolean; flag: string } }>('PATCH', `/messages/${seg(messageId)}`, changes)
}

/** folder = 폴더 id 또는 archive 같은 기본 폴더 이름. 응답의 새 id 로 화면을 바꾼다 */
export function moveMail(messageId: string, folder: string) {
  return mailbox<{ message: { id: string; folderId: string } }>('POST', `/messages/${seg(messageId)}/move`, { folder })
}

/** 지운 편지함으로 옮긴다 — 완전히 지우지 않는다. 응답의 id 는 새 값이다 */
export function trashMail(messageId: string) {
  return mailbox<{ message: { id: string; folderId: string } }>('DELETE', `/messages/${seg(messageId)}`)
}
```

첨부 내려받기는 앱 서버가 중계한다(토큰을 브라우저에 주지 않는다):

```ts
// app/api/mail/[id]/attachments/[attachmentId]/route.ts
import { getAccessToken } from '@/lib/portal-token'

export async function GET(_req: Request, { params }: { params: Promise<{ id: string; attachmentId: string }> }) {
  const { id, attachmentId } = await params
  const access = await getAccessToken()
  if (!access.ok) {
    return access.reason === 'login_required'
      ? Response.json({ code: 'sso_required' }, { status: 401 })
      : Response.json({ code: 'unavailable' }, { status: 503 })
  }
  const res = await fetch(
    `${access.portalOrigin}/api/graph/me/messages/${encodeURIComponent(id)}/attachments/${encodeURIComponent(attachmentId)}`,
    { headers: { Authorization: `Bearer ${access.token}` }, cache: 'no-store' },
  )
  if (!res.ok || !res.body) return Response.json({ code: 'mail_error', status: res.status }, { status: 502 })
  // 바깥에서 온 파일이다 — 언제나 내려받기로만 준다(브라우저가 열어 실행하지 않게)
  return new Response(res.body, {
    headers: {
      'Content-Type': res.headers.get('Content-Type') ?? 'application/octet-stream',
      'Content-Disposition': res.headers.get('Content-Disposition') ?? 'attachment',
      'X-Content-Type-Options': 'nosniff',
      'Cache-Control': 'private, no-store',
    },
  })
}
```

본문 보여 주기:

```tsx
// components/MailBody.tsx — 받은 메일 본문은 남이 쓴 HTML 이다. 격리된 틀 안에서만 보인다
'use client'
import { useState } from 'react'

// 🚫 이 정책과 아래 <link 바꾸기를 빼거나 넓히지 마라 — 메일이 바깥에 닿는 순간 메일을 연 시각과 IP 가 보낸 사람에게 알려진다
const policy = (images: boolean) =>
  `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; img-src data:${images ? ' https:' : ''}; style-src 'unsafe-inline'">`
const REMOTE_IMAGE = /(?:src|srcset|background)\s*=\s*["']?(?:https?:)?\/\/|url\(["']?(?:https?:)?\/\//i

export function MailBody({ html }: { html: string }) {
  const [opened, setOpened] = useState<string | null>(null) // [이미지 보기]를 누른 메일 — 다른 메일로 바뀌면 다시 막는다
  const images = opened === html
  return (
    <div>
      {!images && REMOTE_IMAGE.test(html) && (
        <p>
          바깥 이미지를 막아 두었어요. <button type="button" onClick={() => setOpened(html)}>이미지 보기</button>
        </p>
      )}
      <iframe
        title="메일 본문"
        // 🚫 스크립트 허용·같은 출처 허용을 더하지 마라 — 메일 속 스크립트가 이 앱의 로그인으로 움직인다
        sandbox="allow-popups allow-popups-to-escape-sandbox"
        // <link> 의 미리 연결(preconnect·dns-prefetch)은 정책으로 막히지 않는다 — 태그째 못 쓰게 바꾼다
        srcDoc={`${policy(images)}<base target="_blank">${html.replace(/<link/gi, '<x-link')}`}
        referrerPolicy="no-referrer"
        style={{ width: '100%', minHeight: 480, border: 0, background: '#fff' }}
      />
    </div>
  )
}
```

- **페이지 주소(`/mail/[id]`)에서 받은 메일 id 는 `decodeURIComponent` 로 한 번 풀어 쓴다** — 그대로 쓰면 본문은 읽히는데, 답장 초안의 `messageId` 처럼 body 에 싣는 id 만 거절된다.
- 본문의 `cid:` 이미지는 첨부 목록에서 `contentId` 가 같은 것이다(`hasAttachments` 는 본문 이미지를 세지 않는다 — 본문에 `cid:` 가 있으면 `false` 여도 첨부 목록을 부른다). 격리된 틀에는 로그인 쿠키가 가지 않아 앱의 첨부 주소를 넣어도 안 보인다 — 서버가 그 첨부를 받아 `data:` 주소로 바꿔 넣는다(이미지 형식만, 합쳐서 2MB 안팎까지). 못 바꾼 이미지는 첨부 목록에 보인다.
- 미리보기(가짜 로그인)에서는 `dev_bypass` 라 실제 메일이 오지 않는다 — 예시 메일을 보이고, 사용자에게 배포한 앱에서 확인하라고 알린다.

## 메일 읽기 — `graph.Mail.Read`

| 메서드 | 경로 | 응답 |
|---|---|---|
| GET | `/api/graph/me/messages` | `{ messages, nextCursor }` — `folder`(기본 `inbox`. `sentItems`·`drafts`·`junkEmail`·`deletedItems`·`archive` 또는 폴더 id) · `top`(1~50, 기본 20) · `unreadOnly` · `search` · `cursor` |
| GET | `/api/graph/me/messages/{id}?bodyType=html\|text` | `{ message }` — 본문·받는 사람 |
| GET | `/api/graph/me/messages/{id}/attachments` | `{ attachments }` |
| GET | `/api/graph/me/messages/{id}/attachments/{첨부 id}` | 파일 내용 그대로(JSON 아님) |
| GET | `/api/graph/me/mail-folders` | `{ folders, nextCursor }` — 맨 위 폴더. `parent=` 를 주면 그 아래 |
| GET | `/api/graph/me/mail-folders/{id}` | `{ folder }` — `unreadItemCount`(안 읽은 수)·`totalItemCount`·`childFolderCount`. 배지에는 `…/mail-folders/inbox` 하나로 충분하다 |

- `search` 는 글자·숫자·공백과 `. @ _ -` 만, 128자까지(따옴표·콜론은 400). `unreadOnly` 와 함께 못 쓰고(400 `search_filter_conflict`) `folder` 는 무시된다. 결과는 보낸 시각 순이고 최대 1,000건이다.
- `nextCursor` 가 null 이면 끝이다. 24시간이 지났거나 그사이 폴더가 지워졌으면 400 `cursor_invalid` — 첫 쪽부터 다시 부른다.
- 본문이 너무 크면 413 `message_too_large` — `bodyType=text` 로 다시 부르거나 `webLink` 로 Outlook 에서 열게 한다.
- `kind: "link"` 첨부는 내려받을 수 없다(409 `attachment_is_link`) — 본문의 링크로 연다.
- 새 메일 확인은 **화면이 열려 있는 동안만** 30초 이상 간격으로 하고, 탭이 숨겨지면 멈춘다.

## 답장·전달 — `graph.Mail.Read` + `graph.Mail.Send`

| 메서드 | 경로 | body |
|---|---|---|
| POST | `/api/graph/me/messages/{id}/reply` | `comment`✱ · `cc` · `bcc` |
| POST | `/api/graph/me/messages/{id}/reply-all` | `comment`✱ · `bcc` (`cc` 는 못 보낸다 — 참조를 바꾸려면 초안으로) |
| POST | `/api/graph/me/messages/{id}/forward` | `to`✱ · `comment` · `cc` · `bcc` |

- `comment` 는 글자만 20,000자 — 줄바꿈은 그대로 보이고 HTML 태그는 글자로 나간다(서식은 초안으로). 원문 인용·대화 묶기는 메일 서버가 한다 — 앱이 원문을 붙여 넣지 마라. 받는 사람은 합쳐 50명. 응답 `{ ok: true }`.
- **전체 답장은 누구에게 가는지 보내기 전에 보여 준다**(본문 조회의 `from`·`to`·`cc`).
- 받는 사람 도메인은 **실제로 받을 사람 전부**로 본다 — 바깥에서 온 메일에 답장하면 403 `recipient_domain_not_allowed` + `blocked[]` 일 수 있다(아래 "회사 밖 주소").

## 초안 — `graph.Mail.ReadWrite`, 보내기는 `graph.Mail.Send` 도

| 메서드 | 경로 | body · 응답 |
|---|---|---|
| POST | `/api/graph/me/drafts` | `kind`(`new` 기본·`reply`·`replyAll`·`forward`) · `messageId`(답장·전달) · `subject` · `body`·`contentType` · `importance` · `to`·`cc`·`bcc` → 201 `{ draft }` |
| PATCH | `/api/graph/me/drafts/{id}` | 바꿀 칸만(`kind`·`messageId` 는 못 바꾼다) → `{ draft }` |
| POST | `/api/graph/me/drafts/{id}/attachments` | `{ name, contentBytes, contentType? }` — base64, **3MB 까지** → 201 `{ attachment }` |
| DELETE | `/api/graph/me/drafts/{id}/attachments/{첨부 id}` | `{ ok: true }` |
| POST | `/api/graph/me/drafts/{id}/send` | body 없음 → `{ ok: true }` |
| DELETE | `/api/graph/me/drafts/{id}` | 버리기(지운 편지함으로) → `{ ok: true }` |

- 답장 초안은 안 보낸 `subject`·`to`·`cc` 를 메일 서버가 채운다. 만들 때의 `body` 는 인용된 원문 **위**에 들어가고, **고칠 때(PATCH)의 `body` 는 인용까지 통째로 바꾼다.**
- `to`·`cc`·`bcc` 는 보낸 칸이 새 목록 전체다(빈 배열이면 비운다).
- 초안은 사용자의 Outlook 임시 보관함에도 보인다 — `webLink` 로 열어 사용자가 직접 고쳐 보내게 할 수 있다. 앱에서 그만두면 초안을 버린다.
- 초안이 아닌 메일을 고치거나 보내면 409 `not_a_draft`, 아직 보내지 않은 초안에 답장·전달하면 409 `message_is_draft`.
- **3MB 를 넘는 첨부(25MB 까지)** 는 나눠 올린다:
  1. POST `…/drafts/{id}/attachments/upload` 에 `{ name, size, contentType? }` → 201 `{ uploadToken, chunkSize, expiresIn }`(1시간).
  2. 파일을 `chunkSize` 씩 잘라 **앞에서부터 차례로** PUT `…/drafts/{id}/attachments/upload` — body 는 조각의 바이트 그대로(JSON 아님), 머리글 `X-Upload-Token` 과 `Content-Range: bytes 시작-끝/전체`. 응답 `{ done, nextStart }` 의 `nextStart` 부터 다음 조각, `done: true` 면 끝.
  3. 브라우저가 조각마다 앱 서버 라우트로 보내고 라우트가 접근 토큰을 붙여 넘긴다 — 파일을 한 번에 앱 서버로 보내면 4.5MB 에서 호스팅이 끊는다.
  - 400 `upload_token_invalid` 는 1번부터 다시, 400 `attachment_too_small` 은 3MB 이하라 바로 붙이기로, 413 `attachment_too_large` 는 상한을 넘은 것, 429 는 잠시 뒤 같은 조각을 다시.
  - 조각의 답을 못 받았으면 같은 조각을 다시 보낸다. **409 `upload_expired`·`upload_out_of_order` 가 오면 다시 올리기 전에 초안의 첨부 목록을 본다**(`listMailFiles(draftId)` — "메일 조회" 도 필요) — 파일이 있으면 이미 끝난 것이다.
    없으면 `upload_out_of_order` 는 마지막 응답의 `nextStart` 부터, 그래도 안 되거나 `upload_expired` 면 1번부터 다시. 안 보고 올리면 같은 파일이 두 번 붙는다.

## 메일 정리 — `graph.Mail.ReadWrite`

| 메서드 | 경로 | body · 응답 |
|---|---|---|
| PATCH | `/api/graph/me/messages/{id}` | `{ isRead?, flag? }` → `{ message: { id, isRead, flag } }` |
| POST | `/api/graph/me/messages/{id}/move` | `{ folder }` → `{ message: { id, folderId } }` |
| DELETE | `/api/graph/me/messages/{id}` | 지운 편지함으로 → `{ message: { id, folderId } }` |
| POST | `/api/graph/me/mail-folders` | `{ name, parent? }` → 201 `{ folder }` |
| PATCH | `/api/graph/me/mail-folders/{id}` | `{ name }` → `{ folder }` |
| DELETE | `/api/graph/me/mail-folders/{id}` | **비어 있는 폴더만** → `{ ok: true }` |

- 폴더 오류: 409 `folder_exists`(같은 이름) · `default_folder`(받은 편지함 같은 기본 폴더) · `folder_not_empty`. 옮기기의 404 는 둘이다 — `folder_not_found` 는 옮길 폴더가 없는 것, `message_not_found` 는 메일이 없거나 이미 옮긴 것.
- 여러 통을 한꺼번에 바꾸는 API 는 없다 — 한 통씩 차례로 부르고(동시에 많이 보내면 429), 실패한 것만 남겨 다시 하게 한다.

## 자동응답·메일 필터 — `graph.MailboxSettings.ReadWrite` (읽기도 이 스코프)

**자동응답** `/api/graph/me/auto-reply` — GET·PATCH(바꿀 칸만) → `{ autoReply }`

- `status`(`disabled`·`alwaysEnabled`·`scheduled`) · `externalAudience`(회사 밖 누구에게 — `none`·`contactsOnly`·`all`) · `start`·`end` · `internalMessage`·`externalMessage`(각 20,000자) · `contentType`(`Text` 기본·`HTML`).
- **먼저 GET 으로 지금 값을 읽어 화면을 채우고, 사용자가 바꾼 칸만 보낸다.** 읽은 문구는 HTML 이다 — 글자 입력칸이면 태그를 뺀 글자로 보이고 고친 글을 `Text` 로 보낸다(Outlook 에서 넣은 서식은 없어진다). 서식 편집기면 `contentType: "HTML"` 을 붙인다(안 붙이면 받는 사람에게 `<p>` 같은 태그가 글자로 보인다).
- `scheduled` 면 `start`·`end` 를 **오프셋을 붙여** 함께 보낸다(`2026-12-28T00:00:00+09:00`). 다른 상태에는 보내지 않는다(400 `schedule_not_allowed`).
- **`externalAudience` 는 사용자가 바꿨을 때만 보낸다** — `"none"` 을 미리 붙이면 Outlook 에서 켜 둔 회사 밖 자동응답이 말없이 꺼진다.
  외부 메일을 허용하지 않은 회사에서는 회사 밖에 답하게 되는 저장이 403 `external_mail_not_allowed` 다(바꾼 뒤의 상태로 본다 — Outlook 에서 켜 둔 사람은 이 칸을 안 보내도 받는다).
  그때만 "이 회사에서는 회사 밖 자동응답을 쓸 수 없어요. 회사 밖 자동응답은 끄고 저장할까요?"라고 묻고 `externalAudience: "none"` 을 함께 보낸다. 끄기(`disabled`)는 언제나 된다.

**메일 필터** `/api/graph/me/mail-rules` — GET `{ rules }` · POST 201 `{ rule }` · PATCH·DELETE `/api/graph/me/mail-rules/{id}`

```json
{
  "name": "견적 요청 모으기",
  "conditions": { "subjectContains": ["견적"], "sentToMe": true },
  "actions": { "moveToFolder": "<폴더 id>", "markAsRead": true }
}
```

- 조건(`conditions`·빼는 조건 `exceptions`): `from`(주소) · `subjectContains`·`bodyContains`·`bodyOrSubjectContains`·`senderContains`·`recipientContains`(글자) · `sentToMe`·`sentOnlyToMe`·`sentCcMe`·`hasAttachments`(true 만) · `importance`.
- 동작(`actions`): `moveToFolder`·`copyToFolder`(**폴더 id 만** — 기본 폴더 이름은 안 된다. id 는 폴더 목록에서 얻으니 `graph.Mail.Read` 도 필요하다) · `markAsRead` · `delete`(지운 편지함으로) · `stopProcessingRules` · `markImportance` · `forwardTo`·`forwardAsAttachmentTo`·`redirectTo`(주소).
- 조건과 동작은 하나 이상. 고칠 때 `conditions`·`exceptions`·`actions` 는 그 묶음을 **통째로** 보낸다. 적용 순서 `sequence`(1~1000, 작을수록 먼저)는 안 보내면 맨 뒤다.
- 목록에는 사용자가 Outlook 에서 만든 필터도 나온다 — **이 앱이 만들지 않은 필터를 말없이 고치거나 지우지 마라.** `isReadOnly` 는 고칠 수 없고(409 `rule_read_only`), `hasUnsupported: true` 는 고치면 보이지 않던 조건이 사라질 수 있으니 Outlook 에서 고치게 한다.
  Outlook 에서 만든 '완전히 삭제' 필터는 켜거나 켠 채로 고칠 수 없다(409 `rule_deletes_forever` — 끄기·지우기는 된다).
- 전달 필터는 앞으로 오는 메일을 계속 보낸다 — 만들기 전에 누구에게 무엇이 가는지 보여 주고 확인받는다.
  회사 밖으로 전달하는 필터는 **만들어져도 메일이 안 나갈 수 있다**(회사의 Exchange 가 자동 외부 전달을 기본으로 막는다) — "필터는 만들었어요. 회사 설정에 따라 회사 밖으로는 전달되지 않을 수 있으니, 메일이 안 오면 회사의 Microsoft 365 관리자에게 문의해 주세요."라고 알린다.

## 회사 밖 주소

본인 명의 메일은 기본으로 **회사가 허용한 도메인**으로만 나간다. 회사가 외부 메일을 허용했으면(회사마다 — pable studio 시스템 관리자가 켠다) 회사 밖으로도 나간다. 앱이 미리 알 방법은 없다 —
403 `recipient_domain_not_allowed` 가 오면 `blocked[]` 의 주소를 보여 주고 "회사 밖 주소로는 보낼 수 없어요. 필요하면 pable studio 관리자에게 외부 메일 허용을 요청해 주세요."라고 안내한다.
이 값은 메일함 API 에서는 `error` 로, 새 메일 보내기(`mail/send`)에서는 `code` 로 온다(그쪽 `error` 는 바뀔 수 있는 한글 문구다) — 둘 다 본다.

## 오류

`error`·`code` 로 가른다(문구 비교 금지). 모르는 칸을 보내면 400 `unknown_field` 다(조용히 버리지 않는다).

| 응답 | 뜻 | 앱이 할 일 |
|---|---|---|
| 401 | **스코프 미승인**(민감 스코프라 403 이 아니라 401) · 다른 회사 계정으로 로그인한 세션 · 토큰 문제 | 되풀이해 부르지 않는다 — 스코프 승인과 로그인한 회사를 확인 |
| 403 `scope_mismatch` | 스코프 둘이 필요한데 하나가 없다(답장 · 초안 보내기) | 빠진 스코프를 신청하게 한다 |
| 403 `login_token_required` | 기존 앱의 로그인으로는 부를 수 없는 기능이다(메일은 목록만) | 다시 로그인해도 같다 — 목록과 Outlook 에서 열기로 대신한다("무엇으로 만드나"의 기존 앱 안내) |
| 403 `consent_required` | 그 회사가 Microsoft 에서 이 권한을 승인하지 않았다(메일 정리 · 자동응답·필터) | **다시 로그인으로 보내지 않는다**(풀리지 않는다). 그 기능만 숨기거나 막고 아래 문구로 안내 |
| 403 `portal_login_required` | 그 사람이 pable studio 에 로그인한 적이 없거나 Microsoft 동의가 풀렸다 | pable studio 에 로그인하도록 안내 |
| 404 `mailbox_unavailable` | 그 계정의 메일함이 Microsoft 365 에 없다(자체 메일 서버를 쓰는 회사 등) | 재시도하지 않는다 — 그 사람에게는 메일 기능을 숨기고 "회사 메일함을 연결할 수 없어요"라고 안내 |
| 404 `message_not_found` · `attachment_not_found` · `folder_not_found` · `rule_not_found` | 없거나 이미 옮겼다 | 목록을 다시 읽는다 |
| 409 `changed_meanwhile` | 그사이 Outlook 등에서 바뀌었다 | 다시 읽고 부른다 |
| 400 `invalid_request` + `code` | 칸 오류 | 호출 오류 — 자동 재시도하지 않고 서버 로그에 `code` 만 |
| 429 | 이 메일함에 요청이 너무 많다 | 간격을 늘려 잠시 뒤 다시 |
| 501 (`code` 가 `not_supported`) | 그 pable studio 는 Microsoft 365 를 쓰지 않는다 | 메일 기능을 숨긴다 |
| 502 · 504 · 답을 못 받음 | Microsoft 호출 실패 · 시간 초과 | 읽기는 다시, **보내기·만들기는 다시 보내지 않고** 보낸 편지함부터 확인(레시피의 `unknown`) |
| 503 | 잠시 확인하지 못했다 | 토큰을 버리지 말고 잠시 뒤 다시 |

## 신청·승인 안내

스코프는 사용자가 pable studio "SSO 키 · 스코프" 창에서 신청하고 회사 관리자가 승인한다(모두 민감 · 키는 바뀌지 않는다). 사용자에게(필요한 것만 골라 적는다):
"앱에서 메일을 읽고 답장하려면 'SSO 키 · 스코프' 창에서 '메일 조회'와 '메일 발송 (내 명의)'를 골라 신청해 주세요. 회사 관리자가 승인하면 쓸 수 있어요."

**메일 정리와 자동응답·메일 필터는 한 단계가 더 있다** — 스코프 승인과 별개로, 회사의 Microsoft 365 전역 관리자가 Microsoft 에서 한 번 승인해야 한다(회사마다). `consent_required` 면:
"이 기능은 회사의 Microsoft 365 관리자 승인이 한 번 더 필요해요. pable studio 관리자에게 '회사 관리 › Microsoft 권한 승인'의 링크로 승인해 달라고 요청해 주세요. 승인이 끝나면 다시 시도해 주세요."

권한 목록에 그 항목이 없거나 호출이 JSON 이 아닌 404(`error` 가 비어 있다)로 끝나면 그 pable studio 는 아직 이 기능을 지원하지 않는 것이다 — "pable studio에서 아직 지원되지 않아요"라고 안내하고, 목록만 보이고 `webLink` 로 Outlook 에서 열게 하는 것으로 대신한다.
