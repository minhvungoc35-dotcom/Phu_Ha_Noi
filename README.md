# Phủi Hà Nội (bản kết nối Supabase)

## Cài đặt máy chủ (làm một lần)
1. Vào Supabase > **Authentication > Sign In / Providers > Email** và **tắt "Confirm email"** (app đăng nhập bằng số điện thoại, không gửi email).
2. Vào **SQL Editor**, dán toàn bộ nội dung `supabase_schema.sql`, bấm Run. Nếu báo lỗi, chụp lại dòng lỗi.
3. Mở app, **đăng ký ngay tài khoản admin** bằng số điện thoại `0846619808` với mật khẩu MỚI của bạn. Số này tự động thành admin (ai đăng ký trước sẽ nhận quyền, nên làm đầu tiên).
4. Đưa các file trong thư mục này lên GitHub Pages / hosting như bản trước (thay `index.html`, `sw.js`).

## Kiểm tra nhanh
- Đăng ký 2 tài khoản trên 2 điện thoại: A đăng kèo, B thấy kèo và nhận, A nhận thông báo và chat được.
- Đăng ký chủ sân kèm 3 ảnh, vào admin > Chat > Xét duyệt để duyệt.

## Lưu ý
- Khóa trong `index.html` (publishable key) được thiết kế để công khai. KHÔNG bao giờ đưa `service_role` key hay mật khẩu cơ sở dữ liệu vào đây.
- Thư viện Supabase nạp từ jsDelivr bản `@2` (bản mới nhất của nhánh 2). Khi app đã chạy ổn, nên ghi cố định số phiên bản cụ thể cho an toàn.
- Gói miễn phí của Supabase tạm dừng dự án sau 1 tuần không hoạt động.
- Mục Cộng đồng có thể thuộc quy định về mạng xã hội, hãy xem lại lưu ý pháp lý.
