# 우리 반 네컷

학급용 네컷 사진 웹앱입니다. 프레임 선택 → 촬영 → 꾸미기 → 저장·인쇄·QR 순서로 씁니다.

- 앱은 `index.html` 파일 하나입니다.
- 사진은 찍은 기기 안에서만 처리합니다. QR 버튼을 누를 때만 `QR_SERVER`에 적힌 Google Apps Script로 보내며, 최대 6시간 뒤 사라집니다.
- QR 주소를 바꾸려면 `index.html`의 `QR_SERVER` 값을 고칩니다.
