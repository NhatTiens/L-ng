# Lương Gia Sư – V5

## Giao diện
- Thiết kế lại theo bản mockup iPhone đã duyệt: xanh ngọc, nền sáng, thẻ thống kê pastel, điều hướng 5 tab.
- Dashboard có thẻ thu nhập, lớp đang dạy, học thường, học bù, buổi nghỉ, đã thu và còn thu.
- Lịch tháng hiển thị chấm xanh (học thường), tím (học bù) và cam (nghỉ).
- Danh sách lớp có tìm kiếm và bộ lọc.
- Chi tiết lớp chia 4 mục: Tổng quan, Lịch học, Lương, Gửi tin phụ huynh.
- Báo cáo bổ sung biểu đồ 6 tháng; Thu lương nằm trong Báo cáo và có lối tắt từ Dashboard.
- Tối ưu nút bấm, khoảng cách và thanh điều hướng cho màn hình iPhone.

## Dữ liệu & tương thích
- Giữ nguyên khóa `luong-gia-su-pwa-v1`.
- Giữ định dạng dữ liệu `classes`, `absence`, `receipts`, `makeups`.
- Không xóa hoặc tự khởi tạo lại dữ liệu người dùng.
- Cache PWA nâng lên `luong-gia-su-v5`, có thêm `v5.css`.

## Kiểm thử
- Qua kiểm tra cú pháp JavaScript, tính tiền học thường và học bù, trừ tiền vắng, thu một phần, ghi thu nhập và tin nhắn phụ huynh.
- Qua kiểm thử tương tác trong Chromium ở viewport 390 × 844: 5 tab, tìm kiếm/lọc lớp, biểu đồ, chi tiết lớp, thu lương, thêm buổi bù.
- Chưa kiểm thử trên thiết bị iPhone thực tế.
