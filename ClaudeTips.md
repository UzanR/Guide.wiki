# Tiết kiệm Token
---

## 1. Chỉnh sửa prompt thay vì gửi cái mới
Khi Claude trả lời sai, đừng gửi tin nhắn mới.
Mỗi tin nhắn mới sẽ khiến nó đọc lại toàn bộ lịch sử.
Chỉ cần bấm Edit vào tin nhắn ban đầu rồi regenerate.

## 2. Bắt đầu chat mới sau mỗi 20 tin nhắn
Chi phí token tăng theo từng tin nhắn.
Nếu cuộc chat quá dài, bạn đang đốt hàng triệu tokens.
Hãy yêu cầu Claude tóm tắt cuộc trò chuyện rồi bắt đầu chat mới.

3. Gom câu hỏi vào một tin nhắn duy nhất
Ba prompt riêng biệt = ba lần load context.
Hãy gộp tất cả yêu cầu vào một prompt duy nhất.
Bạn sẽ tiết kiệm tokens và nhận câu trả lời tốt hơn.

4. Tải file dùng nhiều lần vào Projects
Đừng upload cùng một file PDF vào nhiều cuộc chat.
Hãy upload một lần vào Project để nó được cache.
Mọi cuộc hội thoại mới trong project đó sẽ không tốn thêm tokens.

5. Thiết lập Memory và User Preferences một lần
Chat mới thường tốn tokens cho phần thiết lập và vai trò.
Vào Settings → Memory và User Settings.
Lưu vai trò và phong cách một lần để tự động áp dụng.

6. Tắt các tính năng không dùng
Web search và Advanced Thinking làm tăng tokens cho mỗi câu trả lời.
Nếu bạn chỉ đang viết nội dung, hãy tắt Search và Tools.
Giữ Advanced Thinking ở trạng thái tắt mặc định.

7. Dùng Haiku cho các tác vụ đơn giản
Kiểm tra ngữ pháp hay dịch nhanh không cần model nặng.
Haiku xử lý tốt với chi phí thấp hơn nhiều.
Dùng nó cho bản nháp để tiết kiệm ngân sách cho việc lớn.

8. Phân bổ công việc trong ngày
Hệ thống dùng cửa sổ 5 giờ xoay vòng.
Nó không reset vào nửa đêm.
Hãy chia ngày thành vài phiên làm việc để giới hạn được làm mới.

9. Làm việc vào giờ thấp điểm
Giờ cao điểm khiến bạn nhanh hết giới hạn hơn.
Chạy các tác vụ nặng vào buổi tối hoặc cuối tuần để tối ưu.
Cùng một truy vấn nhưng khác thời điểm = chi phí khác nhau.

10. Bật Extra Usage làm phương án dự phòng
Bật tính năng Overage trong phần Usage settings.
Claude sẽ chuyển sang trả phí theo mức dùng khi bạn đạt giới hạn.
Đặt giới hạn chi tiêu để tránh hóa đơn bất ngờ và giữ công việc không bị gián đoạn.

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
