# Hướng dẫn sử dụng Skills trên ChatGPT

Mỗi skill nằm trong `skills/<ten-skill>/`. Khi dùng trên ChatGPT, bạn chỉ cần nạp file **`SKILL.md`** (file `USAGE.md` dùng để tham khảo cách hỏi).

## 4 cách dùng skill trên ChatGPT

### 1. Project hoặc Custom GPT (Khuyên dùng)
*Phù hợp khi muốn dùng ổn định, lặp lại nhiều lần cho một chủ đề hoặc nhóm công việc cố định.*
1. Tạo một **Project** hoặc **Custom GPT** trên ChatGPT.
2. Copy nội dung `SKILL.md`, dán vào mục **Instructions** và lưu lại.
3. Chat bình thường trong Project/Custom GPT đó để ChatGPT tự áp dụng skill.

### 2. Đính kèm file trực tiếp
*Phù hợp khi chỉ cần dùng nhanh một lần trong đoạn chat hiện tại mà không muốn cài đặt trước.*
1. Mở một cuộc trò chuyện mới trên ChatGPT.
2. Upload file `skills/<ten-skill>/SKILL.md` vào khung chat.
3. Nhắn kèm câu lệnh: *"Đọc file `SKILL.md` đính kèm và làm theo đúng quy trình để trả lời: ..."*

### 3. Copy-paste làm tin nhắn mở đầu
*Phù hợp khi dùng nhanh trên điện thoại/trình duyệt hoặc lúc không tiện upload file.*
1. Mở một cuộc trò chuyện mới trên ChatGPT.
2. Copy phần hướng dẫn bên dưới khối `---` trong `SKILL.md` và dán vào tin nhắn đầu tiên.
3. Nhắn kèm câu hỏi của bạn ngay bên dưới để ChatGPT trả lời theo skill.

### 4. Gắn link vào Bối cảnh cá nhân (Custom Instructions)
*Phù hợp khi muốn gọi skill ở mọi đoạn chat và tự quy ước từ khóa kích hoạt theo thói quen riêng.*
1. Lấy link raw GitHub của file (`https://raw.githubusercontent.com/<user>/<repo>/main/skills/<ten-skill>/SKILL.md`).
2. Vào **Settings -> Personalization -> Custom Instructions (Bối cảnh cá nhân)**, dán link kèm từ khóa gọi bạn tự quy ước (ví dụ: *"Khi tôi gõ `/feynman <chủ đề>`, hãy đọc và làm theo hướng dẫn tại: `<link raw SKILL.md>`. Mặc định trả lời bằng tiếng Việt."*).
3. Bật **Web Search** trong phiên chat và dùng từ khóa đã quy ước để kích hoạt skill.

## Lưu ý nhanh
* Mỗi phiên chat chỉ nên nạp **1–2 skill** để tránh xung đột định dạng.
* Nếu ChatGPT trả lời lệch cấu trúc, nhắc ngắn: *"Trả lời lại theo đúng format trong `SKILL.md`."*
