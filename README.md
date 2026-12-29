# 태국어 매일 퀴즈 (웹/PWA)

초급 20 · 중급 20 · 고급 30, 총 70개의 일상 태국어 표현을 매일 5문제씩 푸는 정적 웹앱입니다.
설치·빌드 과정 없이 `index.html` 하나로 동작하며, GitHub Pages에 그대로 올릴 수 있습니다.

- 배포 주소: https://smileljw-lang.github.io/thai-quiz/
- 카카오톡 공유: `og:title` / `og:description` / `og:image` 메타 태그 + `og-image.png`(1200×630)
- 홈 화면 추가(PWA): `manifest.json`, `sw.js`(오프라인 캐시), 192/512/maskable 아이콘, apple-touch-icon
- 기록 저장: 브라우저 `localStorage` (기기별 저장, 서버 없음)
- 발음 듣기: 브라우저 `speechSynthesis` (태국어 음성)

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 앱 본체 (HTML/CSS/JS 한 파일) |
| `manifest.json` | 웹 앱 매니페스트 |
| `sw.js` | 서비스 워커 (network-first, 오프라인 폴백) |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png` | 앱 아이콘 |
| `og-image.png` | 카카오톡·SNS 링크 미리보기 이미지 |
| `.nojekyll` | GitHub Pages Jekyll 처리 생략 |

## 배포

공개 저장소 `smileljw-lang/thai-quiz`의 `main` 브랜치 루트에 이 폴더 내용을 푸시한 뒤,
Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` 로 설정하면
https://smileljw-lang.github.io/thai-quiz/ 에서 열립니다.
