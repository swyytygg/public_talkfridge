# 🌐 다국어 약관·개인정보·포인트 정책 단일 관리소 (`public/policies/`)

인앱 약관 바텀시트(`src/4_modal/terms_modal.ui.tsx`)와 스토어·소셜로그인 심사용 외부 고정 URL(`public/terms.html`, `public/privacy.html`, `public/points.html`)이 **모두 이 폴더의 HTML 원문 1곳만 공유**합니다.

## ➕ 새 해외 국가(언어) 추가 방법 (코드 수정 0줄)
1. 이 폴더 아래에 ISO 언어 코드 폴더(2글자 소문자)를 만듭니다.
   - 예: 일본어 `public/policies/ja/`, 스페인어 `public/policies/es/`, 중국어 `public/policies/zh/`, 베트남어 `public/policies/vi/`
2. 폴더 안에 아래 3개 HTML 조각 파일을 넣습니다:
   - `terms.html` (서비스 이용약관)
   - `privacy.html` (개인정보처리방침)
   - `points.html` (포인트·티켓·기프티쇼 운영정책)
3. **필수 규칙 1줄:** 각 HTML 파일의 **첫 줄에 `<!-- TalkFridge_POLICY -->` 주석을 그대로 유지**해 주세요.
   - (SPA 서버가 미존재 언어 요청 시 `index.html`을 반환해도 이 주석으로 판별해 자동으로 `요청 언어 ➔ en(영어) ➔ ko(한국어)` 순서로 안전하게 폴백합니다.)
4. 외부 심사 URL 특정 언어 직접 확인:
   - `https://도메인/privacy.html?lang=en`
   - `https://도메인/terms.html?lang=ja`
   - `https://도메인/points.html?lang=ko`
