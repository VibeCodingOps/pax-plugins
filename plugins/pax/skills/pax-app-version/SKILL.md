---
name: pax-app-version
description: 앱 버전 올리기·보여 주기 — "버전 올려줘", "버전 1.2.0 으로", "앱 버전 표시되게 해줘", "지금 버전이 뭐야" 요청에 사용. 버전은 package.json 의 version 하나이고 번호는 담당자가 정한다. 밖에서 상태·버전을 읽는 주소 /auth/health 를 만든다.
---

<!--
  SYNC: 이 파일은 내장 스킬 사본과 쌍둥이다 → (PAX repo) skills/app-version/SKILL.md
  규칙·코드는 두 사본을 동일하게 유지. 다른 것은 묻는 방법과 package-lock.json 을 고치는 방법뿐이다.
  코드 블록의 정본은 src/lib/appHealthTemplate.ts(새 앱에 처음부터 넣는 파일) — 글자까지 같다(app-health:selfcheck).
-->

# 앱 버전

**Codex:** PAX 연결은 호스트가 자동 전달하는 현재 채팅의 `threadId`로 선택됩니다. 도구 인자에 채팅 ID를 만들거나 다른 채팅의 값을 넣지 마세요. 연결은 `connect`, 해제는 `disconnect`, 스킬 저장은 `sync_skills` 도구를 사용합니다. `session_required`면 Codex 업데이트·재시작을 안내하고 최근 연결이나 폴더 연결로 우회하지 않습니다. 로컬 파일을 바꾸기 전에는 연결한 프로젝트와 작업 폴더가 맞는지 확인하세요. Claude Code의 기존 호출 방식은 유지합니다.

- **버전은 `package.json` 의 `version` 하나다.** 화면이나 다른 파일에 번호를 따로 적지 않는다 — 앱 화면에 보여 줄 때도 이 값을 읽는다.
- **번호는 앱 담당자(사용자)가 정한다.** 기능을 만들거나 고쳤다고 스스로 올리지 않는다. PAX 와 pable studio 도 번호를 매기지 않는다.
- 밖에서는 `{앱 주소}/auth/health` 로 읽는다. pable studio 도 앱 상태를 확인할 때 이 주소를 읽는다.
  배포한 버전은 pable studio **앱 둘러보기**에서 앱을 눌러 펼치면 '열린 날' 옆에 나온다(2026-12 부터 — 배포 뒤 몇 분 걸릴 수 있고, 회사 안에서만 열리는 앱은 나오지 않는다). 안 보이면 `/auth/health` 를 직접 열어 확인하게 한다.

## 버전 올리기

1. `package.json` 의 지금 `version` 을 읽는다.
2. 사용자가 번호를 말했으면 **그 번호를 그대로** 쓴다. 말하지 않았으면 사용자에게 묻는다 — 지금 값에서 셋을 보여 준다. 예: 지금 `1.1.3` 이면
   - 고침 → `1.1.4` (오류 수정·문구)
   - 새 기능 → `1.2.0`
   - 큰 개편 → `2.0.0`
3. `package.json` 의 `version` 한 줄만 고친다. 모양은 `1.2.0` 처럼 숫자 셋이다(앞에 `v` 를 붙이지 않는다). `npm version 1.2.0 --no-git-tag-version` 이면 `package.json` 과 `package-lock.json` 이 함께 바뀐다(커밋·태그는 만들지 않는다).
4. `/auth/health` 가 없는 앱이면(아래 파일이 없으면) 만들지 물어본다 — 없으면 밖에서는 버전을 볼 수 없다.
5. 배포해야 바뀐다고 알린다. 상용에 나간 뒤 `{앱 주소}/auth/health` 를 열면 새 번호가 보인다.

## 상태·버전 주소 — `/auth/health`

`GET /auth/health` 가 `{ "status": "ok", "version": "1.2.0" }` 를 돌려준다. PAX 로 새로 만든 앱에는 처음부터 있다. 예전에 만든 앱에는 없으니 사용자가 버전을 보이게 해 달라고 하면 만든다. **이미 있으면 그대로 둔다.**

### Next.js — `src/app/auth/health/route.ts`

```ts
import pkg from '../../../../package.json'

// 앱 상태와 버전을 알려 주는 주소 — GET /auth/health
// 버전은 package.json 의 version 하나다. 올릴 때는 그 값만 고친다(여기에 적지 않는다).
// 로그인 없이 누구나 연다 — 이 두 칸 말고는 싣지 않고(설정값·DB 상태·오류 내용 금지), DB 도 부르지 않는다.
export function GET() {
  return Response.json({ status: 'ok', version: pkg.version }, { headers: { 'Cache-Control': 'no-store' } })
}
```

- `src` 폴더가 없는 앱은 `app/auth/health/route.ts` 에 두고 `'../../../package.json'` 을 읽는다.
- `tsconfig.json` 에 `resolveJsonModule: true` 가 있어야 한다(PAX 기본 설정에는 있다).

### Vite — `vite.config.ts`

서버가 없어 빌드할 때 같은 주소에 파일을 만든다. 이미 있는 설정은 지우지 말고 `appHealth` 만 더한다.

```ts
import { defineConfig, type Plugin } from 'vite'
import react from '@vitejs/plugin-react'
import pkg from './package.json'

// 앱 상태와 버전을 알려 주는 주소 — GET /auth/health (빌드할 때 파일로 만든다)
// 버전은 package.json 의 version 하나다. 올릴 때는 그 값만 고친다(여기에 적지 않는다).
// 로그인 없이 누구나 연다 — 이 두 칸 말고는 싣지 않는다.
const appHealth: Plugin = {
  name: 'app-health',
  apply: 'build',
  generateBundle() {
    this.emitFile({ type: 'asset', fileName: 'auth/health', source: JSON.stringify({ status: 'ok', version: pkg.version }) })
  },
}

export default defineConfig({
  plugins: [react(), appHealth],
})
```

## 지킬 것

- **로그인 없이 열려야 한다.** 로그인 가드(Next 16 의 `proxy.ts`, 이전 `middleware.ts`)가 있으면 `/auth/health` 를 뺀다. 로그인 화면으로 넘기거나 `next.config` 의 `trailingSlash: true` 로 주소가 바뀌면 밖에서 읽지 못한다.
- **두 칸(`status`·`version`) 말고는 싣지 않는다.** 누구나 볼 수 있는 주소다 — 설정값이 있는지, DB 상태, 오류 내용, 라이브러리 버전은 공격에 쓰인다. 자세한 점검이 필요하면 비밀값으로 막은 다른 주소에 만든다.
- **DB 나 외부 서비스를 부르지 않는다.** 누구나 되풀이해 부를 수 있다.

## `/auth/health` 에 버전이 안 나와요

| 증상 | 원인 | 할 일 |
|---|---|---|
| 번호를 올렸는데 그대로다 | 아직 상용에 배포하지 않았다 | 상용 배포 |
| 404 가 나온다 | 예전에 만든 앱이라 주소가 없다 | 위 코드를 넣고 배포 |
| 로그인 화면으로 넘어간다 | 로그인 가드가 막는다 | 가드에서 뺀다 |
