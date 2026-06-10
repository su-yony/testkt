---
name: project-stack
description: kt-test 프로젝트 기술 스택 및 사용 가능한 npm 스크립트
metadata:
  type: project
---

React 19 + TypeScript 5 + Tailwind v4 + Vite 6 + Storybook 8. 테스트는 Vitest 기반이나 `npm test` 스크립트가 package.json에 등록되어 있지 않음. `npm run typecheck`도 없음. 빌드는 `npm run build` (tsc && vite build) 로 타입 검사 포함.

**Why:** QA 실행 시 `npm test`, `npm run typecheck` 호출 시 오류 발생 — 직접 `npx tsc --noEmit`으로 대체.

**How to apply:** QA 실행 시 테스트는 Storybook test runner나 `npx vitest`로 직접 호출. 타입 검사는 `npx tsc --noEmit`.
