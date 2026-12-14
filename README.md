# AgentStack

AgentStack là bộ sưu tập cá nhân các Agent Skills dành cho ChatGPT và Codex.

Dự án được xây dựng để học hỏi, phát triển, thử nghiệm và chia sẻ các Agent Skills trong nhiều lĩnh vực, bao gồm học tập, suy luận, phát triển phần mềm và nâng cao năng suất làm việc.

## Mục tiêu

- Tìm hiểu cách thiết kế và tổ chức Agent Skills.
- Xây dựng các skill có thể tái sử dụng cho nhiều tác vụ.
- Thử nghiệm chất lượng, độ nhất quán và khả năng áp dụng của từng skill.
- Chia sẻ kiến thức và các mẫu triển khai thực tế.

## Trạng thái dự án

Dự án hiện đang trong giai đoạn phát triển đầu. Các Agent Skills sẽ được bổ sung dần theo thời gian.

## Cấu trúc dự kiến

Khi các skill được thêm vào, repo sẽ được tổ chức theo cấu trúc sau:

```text
AgentStack/
├── skills/
│   └── ten-skill/
│       └── SKILL.md
├── LICENSE
└── README.md
```

Mỗi thư mục trong `skills/` đại diện cho một Agent Skill riêng biệt. File `SKILL.md` chứa hướng dẫn, mục đích và các quy tắc sử dụng của skill đó.

## Cấu trúc cơ bản của một Skill

Theo chuẩn [Agent Skills Specification](https://agentskills.io/specification), mỗi skill được đóng gói trong một thư mục riêng:

```text
ten-skill/
├── SKILL.md       # Bắt buộc: YAML metadata + hướng dẫn Markdown
├── scripts/       # Tùy chọn: script thực thi (Python, Bash, ...)
├── references/    # Tùy chọn: tài liệu tham khảo nạp khi cần
└── assets/        # Tùy chọn: template, file mẫu, tài nguyên đi kèm
```

### 1. YAML Frontmatter (đầu file `SKILL.md`)

Phần metadata đặt giữa hai dòng `---` ở đầu file giúp ChatGPT / Agent nhận diện và quyết định khi nào cần nạp skill:

```yaml
---
name: ten-skill
description: Mô tả ngắn gọn skill làm gì, khi nào nên dùng và khi nào không dùng.
---
```

* **`name` (bắt buộc):** Tối đa 64 ký tự, chỉ gồm chữ thường (`a-z`), số (`0-9`) và dấu gạch ngang (`-`), không bắt đầu hoặc kết thúc bằng `-` (thường đặt trùng tên thư mục).
* **`description` (bắt buộc):** Tối đa 1024 ký tự, nêu rõ **chức năng**, **ngữ cảnh kích hoạt** (*Use when / Dùng khi...*) và **giới hạn phạm vi** (*Do not use / Không dùng khi...*).
* **Các trường tùy chọn:** `license`, `compatibility`, `metadata`, `allowed-tools`.

### 2. Phần hướng dẫn Markdown (thân file `SKILL.md`)

Phần nội dung bên dưới frontmatter hướng dẫn chi tiết cách thực hiện tác vụ, thường gồm các mục:

1. **Mục tiêu:** Skill giải quyết vấn đề gì.
2. **Ngữ cảnh & Đầu vào:** Cách xử lý khi thiếu thông tin hoặc tùy chỉnh theo đối tượng.
3. **Quy trình từng bước:** Các bước cụ thể, rõ ràng để AI làm theo nhất quán.
4. **Quy tắc ràng buộc:** Những điều bắt buộc tuân thủ hoặc cần tránh.
5. **Định dạng đầu ra:** Mẫu cấu trúc kết quả mong muốn.

## Cách đóng góp

Khi thêm một skill mới:

1. Tạo một thư mục riêng dưới `skills/` với tên ngắn gọn, dễ hiểu.
2. Thêm file `SKILL.md` mô tả rõ mục tiêu, phạm vi và cách sử dụng skill.
3. Kiểm tra nội dung để đảm bảo hướng dẫn cụ thể, nhất quán và có thể tái sử dụng.
4. Cập nhật README nếu cần bổ sung thông tin về skill mới.

## Tài liệu tham khảo

- [Agent Skills Specification](https://agentskills.io/specification) - Chuẩn và cấu trúc của Agent Skills.
- [OpenAI - Build Skills](https://developers.openai.com/plugins/build/skills) - Hướng dẫn xây dựng Agent Skills.
- [OpenAI - Testing Agent Skills](https://developers.openai.com/blog/eval-skills) - Phương pháp thử nghiệm và đánh giá skill.

## Giấy phép

Xem file [LICENSE](LICENSE) để biết thông tin chi tiết về giấy phép của dự án.
