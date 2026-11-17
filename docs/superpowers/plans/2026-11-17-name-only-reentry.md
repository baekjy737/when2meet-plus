# 비밀번호 없는 응답의 이름 재입장 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 비밀번호 없이 응답한 참가자는 같은 이름만 입력하면 다시 들어와 수정할 수 있고, 그 이름에 비밀번호를 넣고 들어오면 "비밀번호가 틀렸습니다"로 거절된다.

**Architecture:** 참가자 로그인 route가 "비밀번호 없는 응답 + 비밀번호 미입력"을 새 증명(`noPassword`)으로 저장소에 넘긴다. 저장소의 `grantParticipantSession` INSERT는 기록 시점에 `password_hash IS NULL`을 다시 확인한다(읽기와 쓰기 사이에 상태가 바뀌는 경쟁 방지, 기존 패턴과 동일). 화면 문구 3곳을 새 동작에 맞춘다.

**Tech Stack:** Next.js 16 App Router, TypeScript, `node:sqlite`, `tsx --test`

**Spec:** 이 세션의 그릴링 결정(아래 Global Constraints에 그대로 옮김)

## Global Constraints

- 비밀번호 없는 기존 이름 + 비밀번호 입력 → `401`, `{ code: "PASSWORD_INVALID", error: "비밀번호가 틀렸습니다" }`. 비밀번호를 새로 설정하지 않는다.
- 비밀번호 없는 기존 이름 + 비밀번호 미입력 → `200`, 기존 `participantId`로 새 세션 발급. 다른 기기의 기존 세션은 유지한다.
- 비밀번호 있는 응답의 동작(맞으면 200, 틀리거나 비어 있으면 401 `PASSWORD_INVALID`)은 바꾸지 않는다.
- 동시 첫 등록에서 늦은 쪽의 `409 RESPONSE_PROTECTED`는 유지한다.
- 나중에 비밀번호를 추가하는 기능은 만들지 않는다.
- 비슷한 이름 안내 문구(`EventView.tsx`의 `similar.length > 0` 줄)는 바꾸지 않는다.
- 응답 형태(`participantId, name, token, slots, revision`)는 바꾸지 않는다.

## Review Focus

1. 이름 앞뒤 공백(`" A "`): 기존 `"A"` 응답으로 다시 들어가야 한다 → Task 1 테스트.
2. 비밀번호 없는 이름에 비밀번호를 넣고 거절된 뒤에도 그 응답은 계속 비밀번호 없이 열려야 한다(실수로 잠기지 않음) → Task 1 테스트.
3. 경쟁: route가 읽은 뒤 누군가 비밀번호를 설정하면 `noPassword` 증명은 거절돼야 한다 → Task 1 저장소 테스트.
4. 동시 첫 등록 테스트(`simultaneous first participation...`)는 이번 변경 뒤에도 `[201, 409]`여야 한다. 두 요청이 모두 쓰기 전에 읽으므로 그대로여야 하며, 다르게 나오면 원인을 보고하고 테스트를 고치지 말 것 → Task 1 Step 4.
5. 거절 시 클라이언트는 `data.error`를 그대로 보여준다(`useParticipantResponse.ts` `signIn`). 로직 변경 없음, 문구만 확인 → Task 2 수동 확인.

---

### Task 1: 이름만으로 재입장 (route + 저장소)

**Files:**
- Modify: `src/lib/store/index.ts:3` (`ParticipantProof`)
- Modify: `src/lib/store/sqlite.ts` `grantParticipantSession`
- Modify: `src/app/api/events/[id]/participants/route.ts` `POST`의 `if (existing)` 분기
- Test: `src/lib/participant-access.test.ts`

**Interfaces:**
- Produces: `ParticipantProof = { sessionHash?: string; passwordHash?: string; editKeyHash?: string; noPassword?: true }`

- [ ] **Step 1: 테스트 수정·추가**

기존 테스트 `same-name registration cannot claim an existing unprotected response or invalidate its session`을 아래로 교체한다.

```ts
test("unprotected response reopens by name only; a password attempt is rejected without locking it", async () => {
  const id = "protected";
  await store.createEvent(event(id));
  const a = await (await joinEvent(id, "A")).json();
  const again = await joinEvent(id, " A ");
  assert.equal(again.status, 200);
  const b = await again.json();
  assert.equal(b.participantId, a.participantId);
  assert.notEqual(b.token, a.token);
  assert.equal((await read(id, a.participantId, a.token)).status, 200); // 기존 기기 유지
  const withPassword = await joinEvent(id, "A", "pw");
  assert.equal(withPassword.status, 401);
  assert.deepEqual(await withPassword.json(), { code: "PASSWORD_INVALID", error: "비밀번호가 틀렸습니다" });
  assert.equal((await joinEvent(id, "A")).status, 200); // 잠기지 않음
  const publicData = await loadEvent(id);
  assert.deepEqual(Object.keys(publicData!.people[0]).sort(), ["id", "name", "revision", "slots"]);
});

test("protected response still needs its password", async () => {
  const id = "protected-pw";
  await store.createEvent(event(id));
  assert.equal((await joinEvent(id, "B", "pw")).status, 201);
  assert.equal((await joinEvent(id, "B")).status, 401);
  assert.equal((await joinEvent(id, "B", "wrong")).status, 401);
  assert.equal((await joinEvent(id, "B", "pw")).status, 200);
});
```

`storage rechecks session/edit proof...` 테스트 끝(또는 같은 `race.db` 설정을 쓰는 새 테스트)에 추가한다:

```ts
// noPassword proof is rechecked at write time
await one.createEvent(event("np"));
await one.createParticipant({ ...person("np", "open"), passwordHash: null });
await one.createParticipant({ ...person("np", "locked"), passwordHash: "x" });
assert.equal(await two.grantParticipantSession("np", "open", sha256("s1"), { noPassword: true }), true);
assert.equal(await two.grantParticipantSession("np", "locked", sha256("s2"), { noPassword: true }), false);
```

- [ ] **Step 2: 실패 확인**

Run: `npm test 2>&1 | grep -E "^not ok|^ℹ (pass|fail)"`
Expected: 새 테스트 2~3개 `not ok` (이름 재입장이 409, `noPassword` 미지원)

- [ ] **Step 3: 구현**

- `index.ts`: `ParticipantProof`에 `noPassword?: true` 추가.
- `sqlite.ts` `grantParticipantSession`: WHERE의 OR 목록에 `OR (? = 1 AND p.password_hash IS NULL)` 추가, 인자 `proof.noPassword ? 1 : 0`.
- `route.ts` `if (existing)` 분기, 증명 수집 직전:
  - `existing.passwordHash`가 없고 `password`가 있으면 → `401 { code: "PASSWORD_INVALID", error: "비밀번호가 틀렸습니다" }` 즉시 반환.
  - `existing.passwordHash`가 없고 `password`가 없으면 → `proof.noPassword = true`.
  - 아래 `if (existing.passwordHash) return ... PASSWORD_INVALID` 줄은 그대로 둔다.
- 파일 상단 주석 `Re-entry requires proof of ownership.`을 `Re-entry needs ownership proof, or only the name if the response has no password.`로 바꾼다.

- [ ] **Step 4: 통과 확인**

Run: `npm test 2>&1 | grep -E "^not ok|^ℹ (pass|fail)"` 그리고 `npm run typecheck`
Expected: `fail 0`, 타입 오류 없음. 동시 첫 등록 테스트 `[201, 409]` 그대로 통과.

- [ ] **Step 5: Commit**

```bash
git add src/lib/store/index.ts src/lib/store/sqlite.ts "src/app/api/events/[id]/participants/route.ts" src/lib/participant-access.test.ts
git commit -m "feat: let unprotected participants re-enter by name"
```

### Task 2: 안내 문구 3곳

**Files:**
- Modify: `src/components/EventView.tsx:65`, `src/components/EventView.tsx:82`
- Modify: `src/components/useParticipantResponse.ts:253`

- [ ] **Step 1: 문구 교체 (정확한 문자열)**

- `EventView.tsx:65` (다른 기기에서 내 응답 수정): `같은 이름(설정했다면 비밀번호도)이나 개인 수정 링크로 접속할 수 있습니다.`
- `EventView.tsx:82` (입장 폼 아래): `비밀번호는 선택입니다. 비밀번호 없이 참여하면 같은 이름으로 다시 들어와 수정할 수 있지만, 다른 사람도 그 이름으로 수정할 수 있어요. 설정하면 이름과 비밀번호가 있어야 수정할 수 있습니다.`
- `useParticipantResponse.ts:253` confirm: `이 기기에서 로그아웃할까요?`

- [ ] **Step 2: 확인**

Run: `npm run typecheck && npm run build 2>&1 | grep -E "Compiled|rror"`
Expected: `✓ Compiled successfully`. 로컬 서버에서 비밀번호 없는 이름으로 두 번 입장 → 두 번째도 내 응답이 열림, 같은 이름에 비밀번호 입력 → "비밀번호가 틀렸습니다" 표시.

- [ ] **Step 3: Commit**

```bash
git add src/components/EventView.tsx src/components/useParticipantResponse.ts
git commit -m "copy: explain name-only re-entry for unprotected responses"
```

### Task 3: 배포와 기록

- [ ] **Step 1: 푸시**: `git push`
- [ ] **Step 2: 배포**: `ssh baek@latteclawbaek 'cd ~/apps/when2meet-plus && git pull && cd ~/apps/when2meet && docker compose up -d --build'` → `docker compose ps`에서 앱이 `Up`, `curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:3100/` 가 `200`.
- [ ] **Step 3: 기록**: `home-server/when2meet-plus/README.md` 끝에 `## 변경 기록` 섹션(없으면 생성)을 두고 한 줄 추가: 날짜 2026-11-17, "비밀번호 없는 응답은 이름만으로 재입장", 되돌리기 = 이 커밋들을 `git revert` 후 위 배포 명령.
