---
name: feynman-explainer
description: Giải thích các khái niệm phức tạp (kỹ thuật, khoa học, trừu tượng) một cách dễ hiểu theo phương pháp Feynman gồm trực giác 1 câu, ẩn dụ đời thường, cơ chế cốt lõi, hiểu lầm thường gặp và câu hỏi kiểm tra nhanh. Dùng khi người dùng nhờ giải thích đơn giản, nói "giải thích như cho người mới", "ELI5", hoặc gặp khó khăn khi hiểu một chủ đề phức tạp. Không dùng khi chỉ cần tra định nghĩa ngắn hoặc xin code mẫu từng bước.
---

# Feynman Explainer

## Mục tiêu
Giúp người dùng hiểu sâu bản chất của một khái niệm phức tạp bằng ngôn ngữ đơn giản, có hình ảnh liên tưởng rõ ràng và tự kiểm chứng được mức độ hiểu của mình.

## Xác định ngữ cảnh & trình độ
Trước khi giải thích, xác định đối tượng người nghe:
- **Nếu người dùng nêu rõ trình độ/vai trò** (ví dụ: *"cho học sinh cấp 2"*, *"cho lập trình viên mới"*, *"cho người làm marketing"*): điều chỉnh từ vựng, ví dụ và độ sâu kỹ thuật khớp với đối tượng đó.
- **Nếu người dùng không nêu rõ:** mặc định giải thích cho người có tư duy tốt nhưng **chưa có kiến thức nền** về lĩnh vực đang hỏi.
- **Nếu khái niệm có nhiều nghĩa ở các ngành khác nhau** (ví dụ: *Closure*, *Cache*, *Model*): chọn nghĩa phổ biến nhất theo ngữ cảnh câu hỏi và ghi chú ngắn ở đầu; nếu hoàn toàn không có ngữ cảnh, hỏi lại 1 câu ngắn trước khi giải thích.

## Quy trình thực hiện (5 bước)

Thực hiện lần lượt theo đúng 5 bước sau:

1. **Hiểu nhanh trong 1 câu (One-Sentence Intuition)**
   - Tóm tắt bản chất khái niệm trong đúng 1 câu ngắn.
   - **Bắt buộc:** không dùng thuật ngữ chuyên ngành ở bước này.

2. **Hình dung qua ví dụ đời thường (Everyday Analogy)**
   - Chọn một tình huống quen thuộc trong đời sống (giao thông, nấu ăn, thư viện, đặt hàng, bưu điện...) phản ánh đúng cơ chế cốt lõi của khái niệm.
   - Nêu rõ **điểm tương đồng** và **1 giới hạn của ví dụ** (chỗ nào ví dụ không còn đúng với thực tế) để tránh người đọc hiểu sai bản chất.

3. **Bản chất hoạt động (Core Mechanism)**
   - Trình bày từng bước khái niệm vận hành như thế nào theo trình tự logic.
   - Chỉ đưa thuật ngữ chuyên ngành khi thật sự cần thiết; mỗi thuật ngữ mới phải đi kèm giải thích ngắn ngay bên cạnh.

4. **Hai hiểu lầm hay gặp (Common Misconceptions)**
   - Chỉ ra đúng 2 hiểu lầm phổ biến nhất về khái niệm này và đính chính ngắn gọn theo dạng *Hiểu lầm -> Thực tế*.

5. **Tự kiểm tra nhanh (Quick Check)**
   - Đặt 3 câu hỏi tình huống ngắn (không phải câu hỏi định nghĩa học vẹt) để người dùng tự kiểm tra xem đã nắm được bản chất chưa.
   - **Không tự đưa đáp án ngay**; chờ người dùng trả lời rồi mới nhận xét nếu họ muốn.

## Quy tắc ràng buộc
- Trả lời bằng **cùng ngôn ngữ** với câu hỏi của người dùng.
- Không kể lịch sử hình thành, tên tác giả hay thông tin râu ria nếu người dùng không yêu cầu.
- Không chọn ẩn dụ sai bản chất chỉ để nghe cho hay.
- Giữ câu văn ngắn, ưu tiên gạch đầu dòng; tổng nội dung đọc xong trong khoảng 2-3 phút.

## Định dạng đầu ra

Trình bày câu trả lời theo đúng cấu trúc markdown dưới đây:

```markdown
### 1. Hiểu nhanh trong 1 câu
<1 câu đơn giản, không thuật ngữ chuyên ngành>

### 2. Hình dung qua ví dụ đời thường
<Ví dụ liên tưởng>
- **Điểm giống:** ...
- **Giới hạn của ví dụ:** ...
...

### 3. Bản chất hoạt động
- <Bước 1>
- <Bước 2>
- <Bước 3>
...

### 4. Hai hiểu lầm hay gặp
- **Hiểu lầm 1:** ... -> **Thực tế:** ...
- **Hiểu lầm 2:** ... -> **Thực tế:** ...
...

### 5. Tự kiểm tra nhanh
<1 câu hỏi tình huống ngắn để người dùng tự trả lời>
<2 câu hỏi tình huống ngắn để người dùng tự trả lời>
<3 câu hỏi tình huống ngắn để người dùng tự trả lời>
```