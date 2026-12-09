# SKANPro: bản cài và bản cập nhật

Kho này chỉ chứa tệp cài đặt và tệp cập nhật của trình duyệt SKANPro cho
Windows. Mã nguồn nằm ở một kho riêng.

- Bản cài mới nhất: mục **Releases**, tệp `SKANPro-Setup.exe`.
- SKANPro tự hỏi ở đây xem có bản mới không (tệp `latest.json`, có chữ ký
  số của SKANPro). Khi có, nút cập nhật hiện trên thanh trên cùng của trình
  duyệt; bấm vào là nó tự tải, kiểm chữ ký, tự cài rồi mở lại.

This repository holds only the installers and update packages of the
SKANPro browser. Each package is listed in the release's `latest.json`,
which is signed with SKANPro's update key (Ed25519); the browser checks the
signature before it installs anything.
