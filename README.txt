LƯƠNG GIA SƯ V5 – GIAO DIỆN iPHONE MỚI
===================================

1. CHỨC NĂNG
- Tổng quan: tổng học phí, các buổi thường/học bù/nghỉ, đã thu/chưa thu, lịch sắp tới.
- Lịch dạy: xem theo tháng; ký hiệu xanh = học thường, tím = học bù, cam = nghỉ.
- Lớp học: tìm kiếm, lọc lớp đang dạy/đã kết thúc, chỉnh lịch/học phí, chi tiết từng lớp.
- Chi tiết lớp: Tổng quan / Lịch học / Lương / Gửi tin phụ huynh.
- Học bù: thêm, sửa, xóa, ghi chú; cộng tiền học bù vào thu nhập.
- Báo cáo: biểu đồ 6 tháng, lịch sử và sổ Thu lương (thẻ Thu lương trong Báo cáo).
- Sao lưu/khôi phục dữ liệu JSON.

2. GIỮ DỮ LIỆU CŨ
- V5 dùng CÙNG khóa localStorage 'luong-gia-su-pwa-v1' của V3/V4.
- Không đổi cấu trúc dữ liệu classes/absence/receipts/makeups.
- Những lớp, học phí, ngày nghỉ, ngày học bù, phiếu thu đã lưu sẽ được ứng dụng mới đọc lại.
- Cần dùng ĐÚNG URL GitHub Pages và CÙNG bản PWA cũ trên iPhone.
- Dữ liệu chỉ lưu trên điện thoại; không tự đồng bộ lên GitHub.

QUAN TRỌNG: TRƯỚC KHI ĐẨY V5, hãy mở V4 trên iPhone → Báo cáo → Sao lưu
và lưu file .json vào ứng dụng Tệp / iCloud Drive. Không xóa app cũ hay
xóa dữ liệu Safari trước khi xác nhận V5 đã nhận dữ liệu.

3. CHẠY TRÊN WINDOWS
Mở Terminal trong thư mục đã giải nén:
    py -m http.server 5500
Mở http://localhost:5500 trên Windows.

4. CẬP NHẬT GITHUB
Mở PowerShell trong thư mục clone repository NhatTiens/L-ng.
Trước khi chép file: git status, git pull --ff-only origin main
Giải nén toàn bộ ZIP V5 và chép tất cả file vào thư mục gốc repository.
Chạy:
    git add index.html v5.css sw.js manifest.webmanifest README.txt CHANGELOG.md
    git commit -m "feat: redesign tutoring salary app V5"
    git push origin main

Nếu biểu tượng PNG không đổi thì không cần git add lại chúng.
Sau khi GitHub Pages chạy thành công, trên iPhone đóng mở app. Nếu còn
bản cũ, mở Safari tại https://nhattiens.github.io/L-ng/ rồi tải lại.

5. FILE CẦN THIẾT
index.html, v5.css, sw.js, manifest.webmanifest, icon-192.png,
icon-512.png, apple-touch-icon.png.

6. LƯU Ý
- "Lương dự kiến" tính các buổi trong tháng trừ các buổi nghỉ đã đánh dấu.
- "Lương đã đến ngày" coi các buổi đã tới ngày và không vắng là đã dạy.
- Một buổi học bù có tính lương, nếu bù cho buổi nghỉ hãy đánh dấu nghỉ ở ngày cũ.
- Tiền đã thu được ghi RIÊNG từng lớp và từng tháng, có thể thu một phần.
- Ứng dụng là PWA, không phải ứng dụng IPA trên App Store.
- Chưa thử nghiệm trực tiếp trên iPhone. Có thể kiểm tra bằng bản sao lưu JSON.
