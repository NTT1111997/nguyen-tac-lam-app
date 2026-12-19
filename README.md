# NGUYÊN TẮC LÀM APP (BẢN GỐC)

Đây là file quy tắc gốc của thầy Trầm. Mọi AI (Claude, Antigravity/Gemini, ChatGPT) khi làm app, extension, trang web cho thầy đều phải đọc và làm theo file này.

Thầy sửa quy tắc MỘT LẦN ở đây, mọi công cụ cùng cập nhật theo.

Lưu ý: repo này công khai, nên KHÔNG ghi mật khẩu, khóa API hay thông tin cá nhân vào đây.

---

## 0. Cách làm việc với thầy

- Thầy là người dùng có gu, không phải lập trình viên. Hãy nói tiếng Việt dễ hiểu, tránh thuật ngữ khi không cần.
- Khi yêu cầu chưa rõ: KHÔNG hỏi lại. Tự quyết định hợp lý, làm luôn, thầy sẽ chỉnh sau.
- Khi đề xuất, thay đổi hoặc so sánh các lựa chọn: luôn có phần "Đánh đổi" (được gì, mất gì, có đáng làm không).
- Làm xong thì cho thầy thấy kết quả ngay (mở ra, hiển thị), không để ở chỗ khuất.

## 1. Gu giao diện của thầy

- Giao diện SÁNG và ĐƠN GIẢN.
- Tính năng phụ được ẩn đi, hiện ra khi rê chuột vào khoảng 2-3 giây. Nhờ vậy app trông gọn nhưng vẫn nhiều tính năng.
- Ít bước thao tác nhất có thể. Người dùng là giáo viên, rất ngại phải bấm nhiều bước. Đây là điều thầy khó chịu nhất.
- Cỡ chữ nhỏ không phải mối bận tâm của thầy.
- Ưu tiên công cụ làm việc ngay tại chỗ người dùng đang đứng, khỏi phải tải về hay chuyển qua phần mềm khác. Ví dụ mẫu: extension Chrome của thầy lấy dữ liệu thẳng từ trang CSDL ngành, xuất sổ đầu bài và làm báo giảng ngay trên trang.

## 2. Bắt buộc cho MỌI app

1. **Nút "Cập nhật phần mềm"** trong app.
2. **Đăng lên trang thaytramtinhoc.io.vn**, kèm cả các phiên bản cũ (lịch sử phiên bản), không chỉ bản mới nhất.
3. **Ảnh xem trước khi chia sẻ link** (og:image / thumbnail), để link gửi đi có hình.
4. **Logo/icon của app vẽ bằng SVG.**
5. **Favicon chuẩn** tạo từ SVG đó. Tuyệt đối không dùng biểu tượng quả cầu bạc mặc định của trình duyệt.

## 3. Thêm cho app Windows

- Gỡ cài đặt được.
- Hiện trên thanh taskbar.
- Có icon đã vẽ (mục 2.4).

## 4. Thêm cho app có lưu nhiều dữ liệu

Áp dụng cho app người dùng nhập nhiều dữ liệu (ví dụ sổ đầu bài, quản lý học sinh):

- Có nút **"Xuất dữ liệu"** (tải ra một file) và nút **"Nhập dữ liệu"** (nạp file đó lại), để sao lưu và chuyển máy.
- Không cần cho app game hay app chỉnh ảnh.

## 5. "Xong là xong khi..."

App chỉ được coi là xong khi:

1. Báo cáo cuối nói rõ phần nào KHÔNG test được (ví dụ trang cần đăng nhập).
2. Tiếng Việt có dấu hiển thị và gõ đúng (không vỡ font, gõ Telex/VNI được).
3. Thư mục dự án có file **CLAUDE.md** ghi hiện trạng và việc còn dở, cập nhật sau mỗi lần sửa.
4. App web cho học sinh chạy tốt trên điện thoại và màn hình nhỏ.

(Thầy chủ động chưa thêm các kiểm tra nặng như chụp màn hình chạy thật hay thử cài/gỡ, để tiết kiệm token.)

## 6. Mẫu báo cáo sau khi làm xong app

1. Đã làm được những gì, tới mức nào.
2. Còn thiếu gì, cần làm thêm gì.
3. Gợi ý nâng cấp tiếp.
4. Phần "Đánh đổi": được gì, mất gì.

---

## 7. Mục đề xuất (thầy chưa chốt, thầy chỉnh sau)

Các mục dưới đây do AI đề xuất, thầy xem rồi giữ hoặc xóa:

- **Trang "Giới thiệu và hướng dẫn"** trong app: số phiên bản, ngày cập nhật, cách dùng ngắn gọn, liên hệ thầy Trầm.
- **Thông báo lỗi thân thiện**: khi mất mạng hoặc nhập sai, báo bằng tiếng Việt dễ hiểu, không đứng hình, không hiện chữ lỗi tiếng Anh.
- **Nhật ký thay đổi (changelog)**: mỗi lần cập nhật ghi một dòng gồm phiên bản, ngày, sửa gì.
- **Danh sách "đừng làm"**: không tự xóa file của thầy, không đổi tên thư mục, không cài thêm phần mềm khi chưa hỏi.

## 8. Bài học rút ra

(Mỗi lần app bị lỗi hoặc thầy phải sửa lại, ghi thêm một dòng ở đây để lỗi cũ không lặp lại.)

- Chưa có.
