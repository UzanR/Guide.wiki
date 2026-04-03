# Cách viết prompt (Claude Tips)

---

## BƯỚC 1: Vai trò — Cho Claude biết NÓ LÀ AI

**Vấn đề:** Bạn gõ “giúp tôi với kế hoạch ra mắt” và thắc mắc tại sao kết quả nghe chung chung. Đó là vì Claude không biết nó nên đóng vai ai.

**Cách khắc phục:** Bắt đầu mọi prompt bằng việc gán một danh tính cụ thể.

**Đừng nói:**
“Giúp tôi lên kế hoạch ra mắt sản phẩm”

**Hãy nói:**
“Hãy đóng vai một chiến lược gia go-to-market cấp cao với chuyên môn sâu về việc ra mắt các công cụ SaaS giai đoạn đầu. Ưu tiên tốc độ tăng trưởng hơn sự hoàn hảo của thương hiệu.”

Chỉ một dòng đó thay đổi hoàn toàn chất lượng kết quả. Vai trò càng cụ thể, đầu ra càng sắc nét.

---

## BƯỚC 2: Nhiệm vụ — Cho Claude biết PHẢI LÀM GÌ

**Vấn đề:** Prompt của bạn không có mục tiêu rõ ràng. Claude đưa ra một bài viết mơ hồ vì bạn đặt câu hỏi mơ hồ.

**Cách khắc phục:** Nêu chính xác điều bạn muốn trong một câu.

**Ví dụ:**
“Xây dựng kế hoạch ra mắt 90 ngày cho một công cụ năng suất AI mới dành cho founder. Xác thực thông điệp cốt lõi và kết thúc bằng một bản brief sẵn sàng ra mắt.”

Một nhiệm vụ rõ ràng. Không phải năm cái. Không phải “tiện thể làm thêm cái này cái kia.” Mỗi prompt chỉ một mục tiêu. Đó là cách bạn có đầu ra tập trung.

---

## BƯỚC 3: Ngữ cảnh — Cho Claude biết NÓ CẦN BIẾT GÌ

**Vấn đề:** Bạn mong Claude đọc được suy nghĩ của mình. Nó không thể. Không có ngữ cảnh, nó tự điền vào chỗ trống bằng giả định và kết quả sẽ lệch hoàn toàn.

**Cách khắc phục:** Cung cấp mọi chi tiết liên quan đến tình huống của bạn.

**Ví dụ:**

* Sản phẩm: Trình quản lý công việc AI cho founder 25-40 tuổi
* Đội ngũ: 2 người, founder và marketer tăng trưởng
* Nguồn lực: Ngân sách hạn chế, 15-20 người dùng beta
* Rủi ro chính: Mức độ chấp nhận, giữ chân, định vị

Bạn cung cấp càng nhiều ngữ cảnh thì Claude càng ít phải đoán. Ít đoán hơn đồng nghĩa với đầu ra tốt hơn mỗi lần.

---

## BƯỚC 4: Lý do — Cho Claude biết TẠI SAO theo cách này

**Vấn đề:** Claude đưa ra câu trả lời đúng về mặt kỹ thuật nhưng vô dụng với tình huống của bạn. Nó không hiểu tư duy phía sau yêu cầu.

**Cách khắc phục:** Giải thích logic để Claude suy nghĩ cùng bạn chứ không chỉ làm thay bạn.

**Ví dụ:**
“Mục tiêu là một chiến lược rõ ràng, sẵn sàng ra mắt. Bằng cách làm rõ ICP ngay từ đầu và yêu cầu bạn bảo vệ từng bước, đầu ra sẽ thực sự có thể hành động và đạt chuẩn founder.”

Điều này cho Claude biết tiêu chuẩn bạn mong muốn. Giờ nó sẽ tự lọc và chỉ đưa ra những gì đạt mức đó.

---

## BƯỚC 5: Điều kiện dừng — Cho Claude biết KHI NÀO DỪNG

**Vấn đề:** Claude hoặc trả lời quá ít hoặc lan man 2000 từ không cấu trúc. Không có điểm kết thúc nên nó cứ tiếp tục.

**Cách khắc phục:** Đặt yêu cầu rõ ràng phải đạt được trước khi câu trả lời hoàn tất.

**Ví dụ:**

* Lộ trình 12 tuần với 3-4 hành động mỗi tuần
* Mỗi hành động liên kết với rủi ro mà nó giải quyết
* Kế hoạch kết thúc bằng một “Cổng quyết định ra mắt” cuối cùng

Giờ Claude biết chính xác “hoàn thành” trông như thế nào. Không còn kết thúc sớm hoặc kéo dài vô hạn.

---

## Tổng kết nhanh

Một prompt mạnh luôn có đủ 5 yếu tố:

1. Vai trò (Role)
2. Nhiệm vụ (Task)
3. Ngữ cảnh (Context)
4. Lý do (Reasoning)
5. Điều kiện dừng (Constraints / Done criteria)

👉 Nếu thiếu 1 trong 5, chất lượng output sẽ giảm rõ rệt.

👉 Nếu có đủ cả 5, bạn gần như đang “lập trình” AI thay vì chỉ hỏi nó.
