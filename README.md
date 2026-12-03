# Vinicola 고객용 데모

[웹 데모 열기](https://vinicola-io.github.io/demo.vinicola.io/)

와인 셀렉션과 상세, 데모 멤버십, 가상 잔액, 장바구니, 모의 주문, My Wine과 수령 QR을 둘러볼 수 있습니다. 데모 기록은 새로고침하면 초기화됩니다. 카탈로그의 시음 노트와 이미지 출처는 앱에 표시됩니다.

이 저장소에는 GitHub Pages가 `main` 브랜치 루트에서 제공하는 Flutter 웹 빌드가 들어 있습니다. `flutter build web --release --no-web-resources-cdn`으로 API 연결 설정 없이 만든 릴리스 빌드를 사용합니다. 재배포할 때 `index.html`의 상대 경로와 데모 표기를 유지하고, 공개 사용이 승인된 병 사진과 출처만 배포 목록에 남깁니다.

사용자 지정 주소는 `demo.vinicola.io`입니다. 도메인 검증 후 GitHub Pages 설정에서 이 주소를 지정하고, GoDaddy에서 `demo` CNAME을 `vinicola-io.github.io`로 연결합니다.
