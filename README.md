# SKANPro: bản cài và bản cập nhật

**Tải SKANPro cho Windows 11:** [SKANPro-Setup.exe](https://github.com/skan4life/skanpro-releases/raw/main/releases/0.4.6/SKANPro-Setup.exe)
(phiên bản 0.4.6, 11,7 MB, [có gì mới](releases/0.4.6/NOTES.md)).

Mở tệp, chọn ổ đĩa hoặc thư mục, bấm **Cài đặt**. Windows có thể báo
"Windows đã bảo vệ máy tính của bạn" vì tệp chưa có chữ ký của nhà phát
hành: bấm **Thông tin thêm**, rồi **Vẫn chạy**.

Kho này chỉ chứa tệp cài và tệp cập nhật của trình duyệt SKANPro; mã nguồn
nằm ở một kho riêng. SKANPro tự hỏi ở đây mỗi giờ xem có bản mới không (tệp
`latest.json`, có chữ ký số của SKANPro). Khi có, nút **Cập nhật** hiện
trên thanh trên cùng của trình duyệt; bấm vào là nó tự tải, kiểm chữ ký, tự
cài rồi mở lại đủ các thẻ.

This repository holds only the installers and update packages of the
SKANPro browser (`releases/<version>/`). `latest.json` names the newest
one and is signed with SKANPro's update key (Ed25519); the browser checks
the signature, the size and the SHA-256 before it installs anything.
