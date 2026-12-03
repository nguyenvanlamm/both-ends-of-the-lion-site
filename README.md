# both-ends-of-the-lion-site

Trang giới thiệu, Privacy Policy và Support của game **Both Ends of the Lion**.

- Trang: https://nguyenvanlamm.github.io/both-ends-of-the-lion-site/
- Privacy URL (App Store): https://nguyenvanlamm.github.io/both-ends-of-the-lion-site/privacy.html
- Support URL (App Store): https://nguyenvanlamm.github.io/both-ends-of-the-lion-site/support.html

HTML tĩnh, không có bước build. GitHub Pages phát hành từ nhánh `main`, thư mục gốc; mỗi lần nhánh `main` đổi là
trang được cập nhật. Không dùng GitHub Actions.

Ảnh trong `assets/` là ảnh chụp các màn thật của game (bản web của `tool/screenshot_main.dart` trong repo game,
390×844 ở tỉ lệ 2) và icon của game. Nội dung trang privacy phải khớp với những gì app thực sự lưu
(`lib/game/progress.dart`, `toJson`): sửa app thì sửa trang này.
