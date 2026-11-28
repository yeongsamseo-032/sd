# 식권×N (식권대장 × 네이버지도)

문지·전민 일대 **32개 식권대장 등록 식당**의 메뉴를 확인하고, **네이버지도**(구내식당은 **KAIST 문지캠퍼스 ICC 식단표**)로 바로 이동할 수 있는 Apple iOS 스타일의 모바일 설치형 웹앱(PWA)입니다.

---

## 1. 안드로이드폰 & 애플폰(iOS) 설치 방법 (GitHub Pages 기준)

저장소에 올린 뒤 **Settings → Pages**에서 `main` 브랜치(루트 `/`)로 GitHub Pages를 활성화하면 생성되는 `https://<사용자아이디>.github.io/<저장소이름>/` 주소를 스마트폰 브라우저로 열어 설치합니다.

* **애플폰 / iPhone (Safari):**
  1. GitHub Pages 주소 접속
  2. 하단 공유 버튼(`□↑`) → **[홈 화면에 추가]** 선택
  3. 홈 화면에 **`식권×N`** 아이콘 생성 및 앱 형태로 실행
* **안드로이드폰 (Chrome):**
  1. GitHub Pages 주소 접속
  2. 우측 상단 `⋮` 메뉴 → **[홈 화면에 추가]** 또는 **[앱 설치]** 선택
  3. 홈 화면에 **`식권×N`** 앱 아이콘 생성 및 전체 화면 실행

---

## 2. 저장소 폴더 구조
* `index.html`: Apple iOS 디자인, `식권×N` 로고, 32개 식당 메뉴, 네이버지도/KAIST ICC 직링크가 포함된 메인 PWA 앱
* `manifest.json`: Android/iOS 앱 설치 메타데이터 (`식권×N`)
* `sw.js`: 오프라인 캐싱 및 빠른 로딩을 위한 Service Worker
* `data/restaurants.json`: 32개 가맹점 데이터 파일
* `.github/workflows/build-apk.yml`: GitHub Actions 실행 시 Android 디버그 APK(`app-debug.apk`)를 자동 빌드해 Artifact로 제공하는 워크플로우
