# Kiểm tra trước khi nộp

**Repository hiện có:** https://github.com/thanhtran87252020207-design/PTTMDT_TR-N-TH-KIM-THANH-

**URL Pages dự kiến:** https://thanhtran87252020207-design.github.io/PTTMDT_TR-N-TH-KIM-THANH-/JavaScript-Labs/ (chưa xác minh)

1. Giải nén ZIP; mở JavaScript-Labs trong VS Code, mở index.html bằng Live Server.
2. Sửa giới thiệu, phần kiến thức và tự đánh giá 100–150 từ theo trải nghiệm của chính bạn. Avatar mặc định đã có, có thể thay bằng ảnh cá nhân.
3. Kiểm tra và chụp từng Exercise theo danh sách dưới. Dùng Win+Shift+S, dán vào đúng vị trí trong Word.
4. Mở repository hiện có, thêm nguyên thư mục JavaScript-Labs tại thư mục nguồn của GitHub Pages. Không tạo repo mới. Nếu Pages dùng /docs thì đưa thư mục vào docs; nếu dùng root thì đưa vào root. Không xóa nội dung trước. Commit rõ ràng theo từng Lab nếu có thể.
5. Settings → Pages: kiểm tra cấu hình hiện có; chỉ bật nếu chưa bật. Repository phải Public. Mở URL thực tế, thử các liên kết, GET và điện thoại.
6. Điền URL Pages thực tế vào README và Word, đổi nếu khác URL dự kiến. Nộp Word + repository URL + Pages URL trên LMS.

## Minh chứng
### Lab 8
- 8.1: Chụp hai trạng thái enabled và disabled (tắt JavaScript trong Site settings, refresh).
- 8.2: Chụp hộp thoại Hello World! trước khi nhấn OK.
- 8.3: Chụp Count = 1 và Count = 2.
- 8.4: Chụp thông báo noscript khi tắt JavaScript; bật lại sau khi chụp.
- 8.5: Mở F12 → Console; nhập count, output, var temp = count * 7; temp. Chụp các giá trị và log/warn/error.
- 8.6: Chụp typeof, kết quả so sánh, Date và Math.
- 8.7: Chụp bảng Sun–Sat và 1–30.
- 8.8: Chụp 5 div và Console minh họa scope.
- 8.9: Chụp bảng Total $31.50.
- 8.10: Chụp hai sản phẩm và Total = 30, 40.
- 8.11: Chụp các quốc gia, cờ và thuộc tính.
### Lab 9
- 9.1: Chụp tiêu đề mới, nền xanh và mở nút Toggle selector output.
- 9.2: Chụp node đã đổi màu và Console nodeType.
- 9.3: Chụp đoạn văn mới, kiểm tra mục đã xóa bằng Inspect.
- 9.4: Chụp ảnh xám khi hover và nội dung sau Hide/Show.
- 9.5: Chụp alert This is div 1 khi tải trang.
- 9.6: F12 → Sources → script.js → đặt breakpoint dòng alert, hover div2; chụp e.target.id và tiếp tục F8.
- 9.7: Chụp trường focus màu vàng, Tab sang trường kế tiếp.
- 9.8: Nhấn Register khi bỏ trống; chụp lỗi, sau đó nhập đủ dữ liệu mẫu và chụp kết quả.
### Lab 10
- 10.1: Chụp textarea jQuery loaded: 3.1.1.
- 10.2: Chụp nền ivory, nút đỏ, tiêu đề mới, biểu tượng nền vàng.
- 10.3: Chụp trường thứ 4n màu vàng và label đổi màu.
- 10.4: Di chuột vào panel, chụp tọa độ; click để dừng, chụp thông báo.
- 10.5: Chọn insertBefore/append và chụp vị trí ảnh.
- 10.6: Nhấn Fade In, Slide Up/Down hoặc Toggle; chụp trước/sau.
- 10.7: Hover ảnh nhỏ, chụp preview ảnh lớn và caption.
- 10.8: Nhấn Animate, chụp hộp trước và sau chuỗi animation.
- 10.9: Mở qua Live Server; Consume với Local JSON, chụp danh sách và GET success. Thử nguồn gốc HTTPS nếu có mạng.
- 10.10: Consume với Local JSON; chụp kết quả done/always. Chọn Error test (404), chụp fail và loading biến mất.

## Lưu ý
- Code đã qua kiểm tra cú pháp Node và đường dẫn tài nguyên cục bộ; chưa kiểm thử tương tác trình duyệt do môi trường hạn chế.
- Các bài form dùng dữ liệu giả; không nhập mật khẩu thật.
- Hai bài GET mặc định dùng JSON minh họa cục bộ (request thật qua HTTP), dịch vụ gốc là tùy chọn chưa xác minh.
- Các thao tác DevTools và bật/tắt JS cần bạn thực hiện trực tiếp.
