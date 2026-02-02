
## 2026-02-01 버그 수정

**증상:** 페이지 로드 시 "로딩 중..." 상태로 멈춤, 글이 안 뜸

**원인:** UI 요소(`post-author`, `service-form-modal`)가 HTML에서 제거됐는데 
addEventListener 코드가 남아있어서 `null.addEventListener()` 에러 발생
→ JavaScript 전체 실행 중단

**해결:** 해당 코드를 조건부 처리 (`if (element) element.addEventListener(...)`)

**교훈:** HTML 요소 제거할 때 관련 JS 코드도 같이 정리하기!
