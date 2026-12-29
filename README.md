# 식권×N

식권대장 가맹점 32곳(대전 문지·전민)과 네이버지도를 연동하고, 오늘 점심 메뉴를 랜덤으로 추천해 주는 PWA(웹앱)입니다.

## 파일 구성

- `index.html` — 메인 앱
- `manifest.json` — PWA 매니페스트 (설치 / APK 변환용)
- `sw.js` — 오프라인 캐싱용 Service Worker
- `icons/icon-192.png`, `icons/icon-512.png` — 앱 아이콘
- `.nojekyll` — GitHub Pages 정적 배포용

## GitHub Pages 배포 방법

1. GitHub에서 새 저장소를 만듭니다 (예: `sikdae-n`).
2. 이 폴더의 모든 파일을 저장소에 업로드(push)합니다.
3. 저장소 **Settings → Pages → Build and deployment**에서 `Source: Deploy from a branch`, `Branch: main` / `/ (root)`를 선택하고 저장합니다.
4. 생성된 `https://<사용자명>.github.io/<저장소명>/` 주소로 접속합니다.

## APK 변환 팁

GitHub Pages로 배포된 HTTPS 주소를 [PWABuilder](https://www.pwabuilder.com/)에 입력하면 `manifest.json`, `sw.js`, PNG 아이콘(`192x192`, `512x512`)이 자동으로 인식되어 Android APK / AAB 패키지를 생성할 수 있습니다.
