# Cách đặt câu hỏi với `feynman-explainer`

*(Cách nạp skill vào ChatGPT xem tại [USAGE.md](../../USAGE.md).)*

## 1. Công thức đặt câu hỏi

> **[Khái niệm muốn hiểu] + [Trình độ / vai trò] + [Ngữ cảnh (nếu từ đa nghĩa)]**

* Nếu bạn không nêu trình độ, skill mặc định giải thích cho người mới chưa có kiến thức nền.

## 2. Mẫu câu hỏi theo tình huống

* **Hỏi cơ bản (từ con số 0):**
  * *"Giải thích cơ chế Attention trong Transformer một cách đơn giản."*
  * *"ELI5: Idempotency trong thiết kế API là gì?"*
* **Hỏi theo đối tượng / vai trò:**
  * *"Giải thích HTTPS cho người làm marketing, không đi sâu vào toán mã hóa."*
  * *"Giải thích Docker cho dev Python mới, chưa từng đụng server."*
* **Từ có nhiều nghĩa:**
  * *"Giải thích Closure trong JavaScript."*
  * *"Trong hệ thống phân tán, Eventual Consistency nghĩa là gì?"*
* **Tương tác Bước 5 (Tự kiểm tra nhanh):**
  * *"Theo mình hiểu thì trong trường hợp này hệ thống làm X vì Y, đúng không?"*
  * *"Mình chưa chắc câu 5 lắm, gợi ý thêm giúp mình."*

## 3. Nên hỏi vs Nên tránh

| Nên tránh | Nên hỏi | Lý do |
| :--- | :--- | :--- |
| *"Giải thích Cache"* | *"Giải thích Cache trong hệ thống web cho người mới"* | Tránh chung chung vì Cache có ở nhiều tầng |
| *"Viết code React Hook"* | *"Giải thích bản chất React Hook dùng để làm gì"* | Skill tối ưu cho hiểu bản chất, không viết tutorial code |
| *"Định nghĩa API"* | *"Giải thích API bằng ví dụ đời thường dễ nhớ"* | Kích hoạt đúng quy trình 5 bước Feynman |

## 4. Khi nào không nên dùng?
* Cần tra định nghĩa ngắn 1 dòng, viết code từng bước, hoặc debug lỗi cụ thể.
