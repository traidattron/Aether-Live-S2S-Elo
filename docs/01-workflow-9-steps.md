# Quy trình 9 bước thực hiện task Live S2S Elo

Dưới đây là quy trình chuẩn 9 bước khi thực hiện một task Aether Live S2S Elo.

---

## Chuẩn bị thiết bị & môi trường
- Đeo **tai nghe stereo** cho mọi tác vụ; **không** dùng loa ngoài hoặc tai nghe mono.
- Hoàn thành bài kiểm tra âm thanh ngắn trước khi bắt đầu để xác nhận kênh **trái / giữa / phải**.
- Giữ không gian yên tĩnh: **không bật nhạc hay TV**.

---

## Bước 1: Bắt đầu với kịch bản (Scenario)
Dành khoảng 1 phút đọc kỹ kịch bản trước khi nói. Xác định rõ 4 thông tin:
1. **Loại scenario:** `EQ-focused`, `IQ-focused`, `Hybrid`, hoặc `Endpointing/CD`.
2. **Ngôn ngữ sử dụng:** Xem ở thanh màu xanh lam (`Needs: ...` / `Please speak in ...`).
3. **Yêu cầu của scenario (`What To Do`):** Bạn đóng vai ai, bạn muốn gì, và các hành động bắt buộc (ví dụ: ngắt lời, đổi chủ đề, tỏ ra mệt mỏi, chỉ dùng một ngôn ngữ, tiếp tục tối thiểu N lượt...).
4. **Kỹ năng mô hình được kiểm tra (`Skills Tested`).**

> [!WARNING]
> Một cuộc trò chuyện nghe tự nhiên nhưng **không tuân thủ yêu cầu của scenario** sẽ không đáp ứng tiêu chí của khách hàng.

---

## Bước 2: Trò chuyện với hai mô hình như nhau

### Đảm bảo công bằng để so sánh có ý nghĩa
- Mở đầu hội thoại bằng **cùng một yêu cầu (prompt) đầy đủ** cho cả hai model — không chỉ mở đầu bằng *"Xin chào"*.
- Đưa cho hai mô hình **cùng thông tin**, **cùng mức độ chi tiết**, và thực hiện **số lượt thoại ngang nhau**.
- **Trả lời khi mô hình hỏi bạn:** Phản hồi linh hoạt theo những gì mô hình thực sự nói, không đọc vẹt kịch bản chuẩn bị sẵn mà phớt lờ câu hỏi của mô hình.
- **Không đưa ra gợi ý:** Nếu một mô hình gặp khó khăn, cuộc trò chuyện có thể ngắn hơn hoặc dài hơn bình thường — tuyệt đối không gợi ý thêm hoặc cung cấp chi tiết riêng cho một mô hình.

### Giữ thiện chí (Good Faith)
- Không bật nhạc hay TV.
- Không dùng phần mềm đổi giọng nói.
- Không dùng giọng AI hay giọng nói tổng hợp.
- Không cố tình đánh lừa mô hình.

---

## Bước 3: Phát hiện lỗi xử lý lượt hội thoại bằng Timeline View
Timeline View hiển thị mốc thời gian khi **User** và **Model** bắt đầu và ngừng nói. Sử dụng công cụ này để phát hiện:
- Mô hình **ngắt lời** user.
- Mô hình **nói chồng lên** user (*Chồng lấn:* nếu bạn bị cắt ngang → có thể là lỗi **Interrupted User**).
- Mô hình **phản hồi chậm** (*Im lặng từ 4 giây trở lên* trong khi mô hình kia không chờ lâu như vậy → dấu hiệu **Latency**).
- Mô hình **im lặng kéo dài**.

> [!TIP]
> **Khoảng trống trên timeline không nhất thiết đồng nghĩa với Latency.** Luôn kết hợp **nghe lại bản ghi âm (recording)** và xem timeline để phân biệt độ trễ thật của mô hình với khoảng dừng tự nhiên hoặc lỗi kết nối mạng chậm từ phía bạn.

---

## Bước 4: Đánh giá từng tiêu chí
Đánh giá hai cuộc hội thoại theo 5 tiêu chí:
1. **Naturalness / Engagement / Aesthetics**
2. **Utility**
3. **Audio Quality**
4. **Conversational Dynamics**
5. **Task Success**

*(Xem chi tiết quy tắc chấm từng tiêu chí tại [02-evaluation-dimensions.md](02-evaluation-dimensions.md).)*

---

## Bước 5: Chọn mô hình chiến thắng (Overall Preference)
Chọn cuộc trò chuyện bạn muốn tiếp tục dựa trên **thứ tự ưu tiên của loại scenario** (chi tiết ở [02-evaluation-dimensions.md](02-evaluation-dimensions.md)).
- Xem xét **toàn bộ cuộc hội thoại**: một lượt xuất sắc chưa đủ làm nên cuộc trò chuyện tốt, và một lượt chưa tốt không nhất thiết làm hỏng cả cuộc trò chuyện.
- Các lỗi âm thanh nhỏ không ảnh hưởng mục tiêu đánh giá, nhưng **lỗi âm thanh rõ ràng** vẫn phải được tính đến.

---

## Bước 6: Dùng công cụ Fact Check để hỗ trợ
Công cụ **Factuality Check** tự động flag lỗi thông tin theo từng lượt, nhưng bạn cần tự kiểm chứng:
1. Kiểm chứng từng flag mà công cụ đưa ra.
2. Đối chiếu với **recording**, **lượt thoại**, và **nguồn đáng tin** nếu cần.
3. Quyết định thông tin đó thực sự **đúng hay sai**, và **có quan trọng với scenario hay không** (ví dụ: có thể làm giảm *Utility* nhưng không ảnh hưởng *Task Success*, hoặc ngược lại).

> [!TIP]
> Nếu công cụ Fact Check flag sai (false positive), bạn có thể giải thích ngắn gọn trong phần **Rationale**.

---

## Bước 7: Đánh dấu nhóm lỗi (Error Cluster)
Gắn đầy đủ các nhóm lỗi mà mỗi mô hình vi phạm trong suốt cuộc hội thoại.
*(Xem danh sách 14 nhóm lỗi và các ca dễ nhầm lẫn tại [03-error-clusters.md](03-error-clusters.md).)*

---

## Bước 8: Viết giải thích (Rationale)
Tự viết phần giải thích **bằng tiếng Anh** với đầy đủ **Lựa chọn + Bằng chứng có thể kiểm chứng + Lý do**.
*(Xem hướng dẫn và mẫu viết tại [04-rationale-guide.md](04-rationale-guide.md).)*

---

## Bước 9: Kiểm tra nhanh trước khi nộp
Tự kiểm tra lại đủ 8 câu hỏi sau trước khi nhấn Submit:

1. Bạn đã hoàn thành đầy đủ các yêu cầu của scenario chưa?
2. Hai mô hình có được cung cấp cùng lượng thông tin và mức độ chi tiết không?
3. Bạn có phản hồi câu hỏi của mô hình thay vì chỉ làm theo lời thoại soạn sẵn không?
4. Bạn có nói đúng ngôn ngữ mà task yêu cầu không?
5. Việc lựa chọn mô hình chiến thắng có theo đúng thứ tự ưu tiên của loại scenario không?
6. Đánh giá **Audio Quality** có tuân theo quy tắc **lỗi rõ ràng** không?
7. Mọi **Error Cluster** bạn đánh dấu có khớp với hành vi mô hình đã thể hiện không?
8. Phần giải thích có viết bằng **tiếng Anh** và thống nhất hoàn toàn với các đánh giá, nhóm lỗi, và mô hình chiến thắng không?
