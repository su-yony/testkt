---
name: qa-findings-20260610
description: 2026-06-10 Home 화면 QA 결과 요약 — test 파일 대규모 누락, composite utility 미사용 패턴
metadata:
  type: project
---

QA 실행 일자: 2026-06-10. Figma URL: node-id=40057217-80990 (Home 화면).

주요 발견사항:

1. 빌드: 통과 (tsc + vite build 모두 성공)
2. 타입 검사: 통과 (npx tsc --noEmit 오류 없음)
3. 테스트 스크립트 미등록: npm test / npm run typecheck 없음 — package.json에 미포함
4. Test 파일 누락: UI 컴포넌트 25개 중 17개 .test.tsx 없음 (Home, BottomNavigation 3종은 있음)
5. composite utility 미사용: body-medium-bold / body-small-semibold / body-reading-small-bold 가 index.css에 @utility로 존재하나 Main.tsx / CardAssetTitle.tsx / ListItem.tsx에서 text-[15px]+font-bold 등 직값으로 우회
6. icons.tsx KLogoFill에 #191A1B 하드코딩 — 승인 이력 불명확
7. StatusBar에 17px/22px 인라인 스타일 — iOS 시스템폰트 예외로 승인됨 (주석 확인)

**Why:** 향후 QA 실행 시 위 패턴 반복 탐지를 빠르게 하기 위한 기준점.

**How to apply:** 다음 QA에서 위 항목들의 해소 여부를 먼저 확인.
