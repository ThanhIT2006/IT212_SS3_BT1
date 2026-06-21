BÀI 1: Phân tích & Lựa chọn

Đáp án lựa chọn
**Phương án B**

Phân tích lý do lựa chọn
- Phương án B là prompt tối ưu nhất vì áp dụng đầy đủ 5 thành phần cốt lõi của một prompt hiệu quả gồm: Role, Goal, Context, Constraint và Format.

* Role: Prompt yêu cầu AI “đóng vai trò là một Java Developer chuyên nghiệp”. Điều này giúp AI xác định phong cách trả lời theo hướng
  chuyên môn, phù hợp với lập trình Java thực tế.
* Goal: Mục tiêu được nêu rõ là viết class `UserService` xử lý đăng ký tài khoản thông qua hàm `registerUser`.
* Context: Prompt cung cấp bối cảnh kỹ thuật cụ thể: dự án dùng Spring Boot 3.x và Java 17. Nhờ đó, AI có thể sinh mã phù hợp với phiên
  bản công nghệ đang sử dụng.
* Constraint: Prompt đưa ra ràng buộc nghiệp vụ rõ ràng: kiểm tra email trùng bằng `userRepository.existsByEmail()`, nếu trùng thì ném
  `DuplicateEmailException`, và mật khẩu phải được mã hóa bằng `PasswordEncoder`.
* Format: Prompt yêu cầu kết quả ở dạng khối mã nguồn Java, có chú thích tiếng Việt rõ ràng ở từng bước. Điều này giúp đầu ra đúng định
  dạng nộp bài và dễ đọc hiểu.

- Vì có đủ vai trò, mục tiêu, bối cảnh, ràng buộc và định dạng đầu ra nên phương án B giúp AI tạo ra kết quả chính xác ngay từ lần đầu, giảm
nguy cơ thiếu logic hoặc phải chỉnh sửa thủ công nhiều lần.

Phân tích các phương án còn lại
Phương án A

- Phương án A có nêu mục tiêu chung là viết code xử lý đăng ký tài khoản, đồng thời có nhắc đến việc mã hóa mật khẩu và kiểm tra email tồn tại. 
Tuy nhiên, prompt này thiếu **Role**, thiếu **Context** cụ thể như Java 17 và Spring Boot 3.x, thiếu ràng buộc chi tiết về
`userRepository.existsByEmail(email)` và `DuplicateEmailException`. Ngoài ra, prompt cũng không quy định rõ định dạng đầu ra hay yêu cầu chú thích
tiếng Việt. Hệ quả là AI có thể sinh code chung chung, không đúng cấu trúc dự án hoặc không dùng đúng tên exception được yêu cầu.

Phương án C

- Phương án C có đề cập đến dự án Spring Boot, hàm đăng ký tài khoản và lỗi `DuplicateEmailException`, nhưng vẫn chưa đầy đủ. Prompt này
thiếu **Role**, thiếu thông tin phiên bản Java 17 và Spring Boot 3.x, thiếu yêu cầu mã hóa mật khẩu bằng `PasswordEncoder`, và không chỉ
rõ cách kiểm tra email bằng `userRepository.existsByEmail(email)`. Định dạng “code Java” cũng còn quá chung chung, không yêu cầu code sạch,
chuẩn OOP hay chú thích tiếng Việt. Vì vậy, AI có thể tạo ra mã chưa đáp ứng đủ nghiệp vụ bảo mật và không đúng mong muốn ban đầu.