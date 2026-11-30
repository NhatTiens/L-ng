ỨNG DỤNG TÍNH LƯƠNG GIA SƯ – V4 (Dashboard + học bù)

QUAN TRỌNG: HÃY XUẤT SAO LƯU JSON TỪ APP TRÊN IPHONE TRƯỚC KHI NÂNG CẤP.
V4 giữ nguyên localStorage key "luong-gia-su-pwa-v1" và tương thích bản sao lưu V2/V3.

Mục riêng:
1. Dashboard: tổng lương, thu, nợ, lịch sắp tới
2. Lịch dạy: màu xanh = ngày học, tím = học bù, cam = nghỉ
3. Lớp học: thêm/sửa lớp, vào từng lớp gửi tin cho phụ huynh
4. Học bù: chọn lớp, ngày, ghi chú; buổi học bù cộng vào lương
5. Thu lương: ghi nhận tiền đã thu theo lớp/tháng
6. Báo cáo: lịch sử và sao lưu/khôi phục dữ liệu

CẬP NHẬT GITHUB PAGES:
1. Đưa tất cả các file trong ZIP vào thư mục gốc repository L-ng.
2. Nhớ cập nhật CẢ index.html VÀ sw.js.
3. Git add / commit / push lên nhánh GitHub Pages đang dùng.
4. Mở lại ứng dụng trên iPhone khi GitHub Pages xuất bản xong.
5. Không xóa ứng dụng hoặc dữ liệu Safari khi chưa có file JSON sao lưu.

LƯU Ý: Nếu buổi học bù thay cho ngày nghỉ theo lịch cũ, bạn cần đánh dấu nghỉ ở ngày cũ. Hai buổi có thể ở cùng ngày; nếu vậy app tính là hai buổi riêng.

Phát triển từ V3; không liên quan đến máy chủ hay dịch vụ đồng bộ.
