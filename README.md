# PKBOSS13 BACKCOM

Trang hoàn phí (backcom) giao dịch CFD của PKBOSS13: bảng sàn và mã đối tác, máy tính backcom, chương trình ưu đãi, hướng dẫn mở tài khoản, công cụ cho trader, nhật ký giao dịch, biểu đồ và lịch kinh tế. Có tiếng Việt và tiếng Anh.

## Công nghệ

- Một file HTML duy nhất (`public/index.html`), gồm cả CSS và JavaScript. Không framework, không bước build.
- Giá vàng, biểu đồ và lịch kinh tế dùng tiện ích của TradingView. Phông chữ từ Google Fonts.
- Nhật ký giao dịch chỉ lưu trong trình duyệt của khách (`localStorage`), không có máy chủ hay cơ sở dữ liệu.
- Chạy trên Netlify.

## Xem trên máy

Mở `public/index.html` bằng trình duyệt, hoặc chạy `npx serve public`.

## Sửa nội dung

Sửa khối `CONFIG` ở đầu phần `<body>` trong `public/index.html`: link và mã sàn, mức hoàn, ưu đãi, tin kinh tế, thông báo, liên hệ. Mỗi mục có ghi chú cách dùng ngay trong file. Mục ưu đãi, thông báo và tin kinh tế tự ẩn khi quá hạn.
