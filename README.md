# 핫딜 레이더 · 실시간 특가·위시리스트

실시간으로 검증된 핫딜을 모아 보여 주고, **위시리스트 목표가 관리**와 **진짜 단가 비교 계산기**까지 한 번에 쓸 수 있는 앱입니다. 웹(PWA)과 안드로이드 앱(Google Play 업로드용 AAB)을 같은 소스로 제공합니다.

## 주요 기능

- **🔥 오늘의 핫딜** — 카테고리 필터(전체·위시 매칭·신선·정육·수산·간식·간편식·생필품·쿠폰·찜한 딜), 검색, 정렬(추천순·가격 낮은순·마감 임박순), 하트로 찜하기
- **🎯 위시리스트** — 품목별 현재 최저가·단가·비교 시세·메모 확인, 목표가 입력, 새 품목 추가·수정·삭제
- **🧮 진짜 단가 계산기** — 상품 A vs B의 가격·배송비·쿠폰 할인·용량을 넣으면 100g/1구/1kg/100ml/1개당 단가로 어느 쪽이 더 싼지 즉시 비교
- **기기 내 저장** — 찜·위시리스트·직접 추가한 품목은 기기(Local Storage)에만 저장되며, 회원가입·로그인·개인정보 수집이 없습니다.

## 배포 주소

- **웹(PWA)**: https://sungiepoo-byte.github.io/hotdeal-radar/
- **개인정보처리방침**: https://sungiepoo-byte.github.io/hotdeal-radar/privacy.html
- **저장소**: https://github.com/sungiepoo-byte/hotdeal-radar

## 빠른 사용 흐름

1. **GitHub Pages 켜기**
   - 저장소 `Settings → Pages → Build and deployment → Source: GitHub Actions` 선택
   - 배포 주소: `https://sungiepoo-byte.github.io/hotdeal-radar/` (PWA 설치 가능)
   - 개인정보처리방침 주소: `https://sungiepoo-byte.github.io/hotdeal-radar/privacy.html`

2. **`.apk` / `.aab` 자동 빌드**
   - `Actions → Build Android APK & AAB` 실행
   - 완료 후 하단 Artifacts에서 `hotdeal-radar-debug-apk`(폰 직접 테스트용) 및 `hotdeal-radar-release-aab`(Google Play 제출용) 다운로드
   - 정식 서명용 Keystore를 GitHub Secrets(`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`)에 등록하면 자동으로 서명된 `.aab`가 생성됩니다.

## Google Play 스토어 등록 문구 초안

- **앱 이름**: 핫딜 레이더 · 실시간 특가
- **간단한 설명 (80자 이내)**: 실시간 검증 핫딜과 위시리스트, 진짜 단가 비교 계산기까지 한 번에!
- **자세한 설명**:
  핫딜 레이더는 지금 살아 있는 실시간 특가를 한눈에 보여 주고, 사고 싶은 품목의 최저가를 추적하며, 배송비·쿠폰까지 반영한 진짜 단가를 비교해 주는 앱입니다.
  - 오늘의 핫딜: 실시간 검증 특가를 카테고리별로 골라 보고, 검색·정렬·찜하기
  - 위시리스트: 달걀·삼겹살·대방어·광어필렛·홍가리비 등 품목별 최저가와 목표가 관리, 새 품목 추가
  - 진짜 단가 계산기: 가격·배송비·할인·용량을 넣으면 100g/1구/1kg/100ml당 최저가 승자를 즉시 비교
  - 가입·로그인 없이 바로 사용, 저장 데이터는 내 기기에만 보관(개인정보 수집 없음)
