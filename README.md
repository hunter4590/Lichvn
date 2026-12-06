# Lịch Vạn Niên Việt – bản thử nghiệm 1.0

## Tạo APK bằng GitHub Actions
1. Tạo repository GitHub mới (có thể để Private).
2. Giải nén ZIP, đưa toàn bộ nội dung thư mục lich-viet lên repository, bao gồm thư mục ẩn .github/workflows/build.yml (có thể dùng GitHub Desktop hoặc git push).
3. Mở Actions → Build APK → Run workflow (nếu chưa tự chạy).
4. Khi build thành công, mở lượt chạy, tải artifact LichVanNienViet-APK, giải nén và cài app-debug.apk trên Android. Cho phép cài ứng dụng từ nguồn đang mở file nếu được hỏi.
5. Nhấn giữ màn hình chính → Widget → Lịch Vạn Niên Việt.

Bản debug, chưa biên dịch hoặc kiểm thử trên thiết bị. Lịch tính theo UTC+7. Widget cập nhật định kỳ khoảng 30 phút, Android có thể trì hoãn; không bảo đảm đúng 0 giờ. Cài đặt giao diện dùng chung cho mọi widget. Kích thước thực tế phụ thuộc launcher. Chưa có nhắc ngày giỗ, thông báo rằm/mùng 1, danh sách ngày lễ hoặc phân loại ngày tốt/xấu. Không yêu cầu Internet. Mã Java Android native, không phải Kotlin. Cần kiểm chứng thuật toán lịch với lịch chính thức trước khi sử dụng lâu dài.
