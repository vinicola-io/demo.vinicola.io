# Vinicola 고객용 데모

[웹 데모 열기](https://vinicola-io.github.io/demo.vinicola.io/)

와인 셀렉션과 상품별 상세 페이지, 데모 멤버십, 가상 잔액, 장바구니, 모의 주문을 둘러볼 수 있습니다. 상세 페이지에는 산도·당도·타닌·바디감 눈금, 서빙 가이드와 시음 노트의 출처가 표시됩니다. My Wine에서 예시 수령인 이름을 입력하면 상품 수령 신청 바우처와 QR을 확인하고 PDF로 내려받을 수 있습니다. 데모 기록은 새로고침하면 초기화됩니다.

이 저장소에는 GitHub Pages가 `main` 브랜치 루트에서 제공하는 Flutter 웹 빌드가 들어 있습니다. `flutter build web --release --no-web-resources-cdn`으로 API 연결 설정 없이 만든 릴리스 빌드를 사용합니다. 재배포할 때 `index.html`의 상대 경로와 데모 표기를 유지하고, 공개 사용이 승인된 병 사진과 출처만 배포 목록에 남깁니다.
