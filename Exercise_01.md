# BÀI LÀM: PHÂN TÍCH & LỰA CHỌN CẤU HÌNH ĐA MÔ TRƯỜNG (SPRING PROFILES)

## 1. Phương án tối ưu nhất: PHƯƠNG ÁN B

### Giải thích chi tiết lý do lựa chọn:
1. **Cơ chế hoạt động chuẩn của Spring Profiles (Profile-specific Properties Convention):**
   - Spring Boot có cơ chế đặt tên file cấu hình theo chuẩn: `application-{profile}.properties`.
   - Khi kích hoạt `spring.profiles.active=local` trong file `application.properties`, Spring Boot sẽ tự động nạp file `application-local.properties` tương ứng. Khi triển khai lên Staging/Production, chỉ cần đổi giá trị `spring.profiles.active=cloud` (hoặc truyền tham số môi trường `-Dspring.profiles.active=cloud`), ứng dụng sẽ tự động chuyển sang nạp file `application-cloud.properties`.

2. **Đảm bảo tính Đóng gói (Encapsulation) & Dễ bảo trì (Maintainability):**
   - Cấu hình dành cho môi trường Local (Ollama) và Cloud (OpenRouter/Gemini) được khoanh vùng riêng biệt (Isolation).
   - Tránh việc chỉnh sửa cấu hình của môi trường này làm ảnh hưởng ngoài ý muốn đến môi trường khác. Việc quản lý, theo dõi và mở rộng cho các môi trường mới (ví dụ: `dev`, `test`, `prod`) trong tương lai trở nên minh bạch và an toàn.

3. **Tuân thủ chuẩn Key cấu hình Spring AI & Nguyên tắc Bảo mật:**
   - Phương án B sử dụng chính xác các key thuộc tính chuẩn do Spring AI quy định (`spring.ai.ollama.base-url`, `spring.ai.openai.base-url`, `spring.ai.openai.api-key`, `spring.ai.openai.chat.options.model`).
   - Tham số API Key được trích xuất từ biến môi trường `${OPENROUTER_API_KEY}`, tránh nguy cơ lộ credential khi commit mã nguồn lên Git repository (tuân thủ nguyên tắc Twelve-Factor App).

4. **Không cần sửa đổi mã nguồn Java:**
   - Việc chuyển đổi giữa Ollama Local và Gemini Cloud hoàn toàn diễn ra ở cấp độ Runtime thông qua việc bật/tắt Profile trong cấu hình, hoàn toàn không chạm vào code Java.

---

## 2. Phân tích nhược điểm & Lỗi kỹ thuật của các phương án còn lại

### A. Phương án A (Gộp chung cấu hình vào `application.properties`)
- **Lỗi kỹ thuật cốt lõi - Conflict Bean / Auto-Configuration Conflict:**
  - Khi khai báo đồng thời cấu hình của cả Ollama và OpenAI trong cùng một file `application.properties`, Spring AI Starter sẽ kích hoạt cơ chế Auto-Configuration cho **cả hai LLM Providers cùng một lúc**.
  - Kết quả là Spring Container sẽ tạo ra 2 Bean cùng kiểu `ChatModel` (`OllamaChatModel` và `OpenAiChatModel`). Khi các Service thực hiện Dependency Injection đối tượng `ChatModel`, ứng dụng sẽ ném ra lỗi `NoUniqueBeanDefinitionException` do xung đột Bean.
- **Nguy cơ lỗi Runtime:**
  - Ngay cả khi không sử dụng Ollama, môi trường Production vẫn bị kích hoạt cấu hình Ollama và cố gắng kết nối tới `http://localhost:11434`, gây ra lỗi kết nối (`Connection Refused` hoặc `Timeout`).
- **Khó bảo trì:** Gom tất cả vào một file làm cấu hình phình to, rối rắm và cực kỳ dễ dẫn đến sai sót khi triển khai.

### B. Phương án C (Tự thiết lập key cấu hình riêng)
- **Lỗi kỹ thuật cốt lõi - Vô hiệu hóa Spring AI Auto-Configuration:**
  - Spring AI tự động ánh xạ cấu hình vào các đối tượng Java nhờ vào các Prefix chuẩn (`spring.ai.ollama.*`, `spring.ai.openai.*`).
  - Việc tự đặt tên key riêng như `spring.ai.ollama.url` (chuẩn phải là `spring.ai.ollama.base-url`) và key tự chế `spring.ai.active-model-type` khiến Spring AI **không nhận diện được cấu hình** và không thể tự động tạo ra các Bean `ChatModel`.
- **Vi phạm yêu cầu đề bài ("Không sửa mã nguồn Java"):**
  - Do Spring AI Auto-Configuration bị vô hiệu hóa, lập trình viên **bắt buộc phải viết mã nguồn Java** (sử dụng `@Value` để đọc key, viết hàm `@Bean` khởi tạo `OllamaChatModel` / `OpenAiChatModel` thủ công và dùng câu lệnh `if-else` kiểm tra `active-model-type`). Điều này đi ngược lại hoàn toàn với tiêu chí đề bài đặt ra.