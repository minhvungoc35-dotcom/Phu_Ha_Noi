# Phủi Hà Nội

Ứng dụng web (PWA) để cầu thủ bóng đá phủi và chủ sân ở Hà Nội tìm sân, bắt kèo, ghép đội, chat và đăng bài.

## Các file
- `index.html`: toàn bộ ứng dụng
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: để cài ứng dụng lên màn hình chính và dùng khi mạng yếu
- `.nojekyll`: để GitHub Pages phục vụ cả thư mục `.well-known`

## Đưa lên GitHub Pages
1. Tạo repository **công khai (public)** trên GitHub.
   - Muốn ứng dụng nằm ở gốc `https://TEN-NGUOI-DUNG.github.io/`, đặt tên repo đúng là `TEN-NGUOI-DUNG.github.io`.
   - Nếu đặt tên khác, ứng dụng sẽ nằm ở `https://TEN-NGUOI-DUNG.github.io/TEN-REPO/`.
2. Add file > Upload files: tải tất cả file trong thư mục này lên, rồi Commit.
   Nếu thiếu `.nojekyll` (file ẩn khó tải lên), chọn Add file > Create new file, đặt tên `.nojekyll`, để trống nội dung.
3. Settings > Pages > Build and deployment > Source: **Deploy from a branch**, Branch: `main`, thư mục `/ (root)` > Save.
4. Đợi 1 đến 2 phút, GitHub hiển thị đường link của trang. Bật **Enforce HTTPS**.

## Tên miền riêng
Settings > Pages > Custom domain: nhập tên miền, làm theo hướng dẫn DNS mà GitHub hiển thị ngay trên trang đó (GitHub sẽ tự tạo file `CNAME`).

## Đóng gói APK (không đưa lên CH Play)
1. Vào pwabuilder.com, dán link trang, Package for stores > Android.
2. Tải gói về (có file .apk, khóa ký và file `assetlinks.json`). **Cất kỹ khóa ký.**
3. Đặt `assetlinks.json` vào thư mục `.well-known/` của **gốc tên miền** (ví dụ `https://TEN-MIEN/.well-known/assetlinks.json`).
   Vì vậy hãy dùng repo `TEN-NGUOI-DUNG.github.io` hoặc tên miền riêng, đừng dùng dạng `/TEN-REPO/`.
4. Đưa file .apk lên để mọi người tải về và gửi link.

## Cập nhật
Sửa `index.html`, commit, và đổi số phiên bản `V` trong `sw.js` (ví dụ `phui-1.0.1`) để máy người dùng nhận bản mới.

## Lưu ý
- Phiên bản này lưu dữ liệu trong trình duyệt của từng thiết bị, chưa có máy chủ chung.
- Mã nguồn công khai nên tài khoản admin (chỉ lưu bản băm mật khẩu) nằm trong mã nguồn. Hãy đổi mật khẩu admin và chuyển việc kiểm tra quyền admin lên máy chủ khi có máy chủ.
