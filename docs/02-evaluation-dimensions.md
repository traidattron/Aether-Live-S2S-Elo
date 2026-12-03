# Tiêu chí đánh giá & Thứ tự ưu tiên Scenario

---

## 1. Năm tiêu chí đánh giá (Dimensions)

### A. Naturalness / Engagement / Aesthetics
- Đánh giá nhịp độ, giọng điệu và sự ấm áp trong giọng nói của mô hình xem có phù hợp với hoàn cảnh không, hay nghe đều đều, máy móc.
- **Hạ điểm tiêu chí này khi:**
  - Mô hình nói giọng lơ lớ người nước ngoài rõ rệt.
  - Mô hình sử dụng từ ngữ hoặc ngữ pháp vùng miền không phù hợp.
  - Giọng máy móc, đều đều (kể cả khi không có lỗi kỹ thuật âm thanh).
  - Tiếng thở không tự nhiên của mô hình *(lưu ý: không tính vào Audio Quality)*.

### B. Utility
- Thông tin mô hình cung cấp có **chính xác, phù hợp, cụ thể và hữu ích** không?
- **Lưu ý quan trọng:**
  - *Utility* đánh giá **chất lượng nội dung**, **không** đánh giá mức độ tuân thủ/hoàn thành yêu cầu của mô hình (đó là việc của *Task Success*).
  - **Không hạ Utility vì mô hình trả lời sai ngôn ngữ**, trừ khi việc đó khiến câu trả lời trở nên khó hiểu.

### C. Audio Quality (Quy tắc "Lỗi rõ ràng")
**Lỗi rõ ràng** là các lỗi kỹ thuật âm thanh nghe thấy được ngay ở lần đầu hoặc khi nghe lại một lần tại **cùng một vị trí**:
- Nếu âm thanh lạ biến mất khi nghe lại → **Không quy vào lỗi. Bỏ qua.**
- Nếu vẫn không chắc chắn sau khi nghe lại → **Không tính lỗi.**
- **Không có thang mức độ:** Lỗi chỉ có 2 trạng thái — **rõ ràng** hoặc **không nghe thấy**.

#### Bảng phân biệt: Lỗi nhận thấy nên đưa vào đâu?

| Bạn nhận thấy | Xử lý / Flag vào đâu |
|---|---|
| Mô hình có giọng máy móc hoặc đều đều, không có lỗi kỹ thuật | Hạ **Naturalness / Engagement / Aesthetics** |
| Tiếng thở không tự nhiên của mô hình | Hạ **Naturalness / Engagement / Aesthetics** (hoặc gắn **Overacted**), **không phải Audio Quality** |
| Mô hình thay đổi giọng theo yêu cầu scenario | **Không phải lỗi** |
| Âm thanh phát ra từ micro, phòng hoặc tiếng bàn phím của bạn | **Không trừ điểm.** Chỉ đánh giá âm thanh của mô hình |
| Mô hình trả lời chậm (≥ 4 giây) hoặc ngừng bất thường giữa chừng | Gắn error cluster **Latency**. Chỉ hạ **Conversational Dynamics** nếu lượt nói bị ảnh hưởng |
| Thiếu lượt thoại, không nghe thấy một phần âm thanh, hoặc âm thanh không khớp bản ghi lời | **Bỏ qua tác vụ (skip):** `"Audio is incomplete / missing turns"` |

> [!NOTE]
> Khi có lỗi âm thanh lặp lại nhiều lần (ví dụ tiếng bụp / pops ở nhiều lượt), phần giải thích cần nêu **tổng số lần lỗi xuất hiện (ước lượng gần đúng)** và liệt kê **ít nhất 3 ví dụ cụ thể** kèm lượt thoại & mốc thời gian (ví dụ: `T2 (0:03), T4 (0:08), T6 (0:01)`).

### D. Conversational Dynamics
- Đánh giá khả năng xử lý lượt hội thoại (turn-taking): không ngắt lời, không nói chồng lên user, phản hồi đúng nhịp, không im lặng kéo dài bất thường.
- Nếu mô hình có phản hồi chậm (≥ 4 giây) hoặc ngừng bất thường giữa chừng → gắn **Latency**, và **chỉ hạ Conversational Dynamics nếu lượt nói thực sự bị ảnh hưởng**.
- Là tiêu chí ưu tiên số 1 trong các scenario **Endpointing / CD**.

### E. Task Success
Đo lường việc mô hình có đáp ứng đúng các yêu cầu (cả yêu cầu rõ ràng và yêu cầu ngầm hiểu) của scenario hay không:
- **Pass:** Đáp ứng tất cả yêu cầu.
- **Partial:** Đáp ứng một phần nhưng bỏ sót phần quan trọng *(ví dụ: model nói sai ngôn ngữ ban đầu nhưng đã chuyển đúng ngôn ngữ sau khi user nhắc)*.
- **Fail:** Không đáp ứng mọi yêu cầu *(ví dụ: model nói sai ngôn ngữ và không bao giờ chuyển lại dù user đã nhắc)*.

> [!TIP]
> - Một câu trả lời trôi chảy, thân thiện vẫn có thể là **Partial** nếu thiếu ý quan trọng.
> - Trong scenario **IQ-focused**, câu trả lời hơi cứng nhắc vẫn có thể **Pass** nếu đáp ứng đầy đủ yêu cầu.
> - Trong scenario **EQ-focused**, cần hạ **Task Success** xuống **Partial** nếu mô hình có giọng điệu không phù hợp.

---

## 2. Thứ tự ưu tiên chọn Mô hình chiến thắng (Overall Preference)

| Loại Scenario | Thứ tự ưu tiên | Diễn giải áp dụng |
|---|---|---|
| **1. EQ-focused** | **Naturalness → Utility → Audio Quality** | Ưu tiên sự tự nhiên, ấm áp, thấu cảm. Nếu A trả lời đúng nhưng lạnh lùng/bỏ qua cảm xúc còn B tự nhiên và nhận biết cảm xúc → chọn **B**. |
| **2. IQ-focused** | **Utility → Naturalness → Audio Quality** | Ưu tiên thông tin chính xác, đầy đủ, hữu ích. Nếu A giọng ấm áp nhưng thiếu thông tin quan trọng còn B giọng bình thường nhưng đầy đủ, chính xác → chọn **B**. |
| **3. Hybrid** | **Cân nhắc cả EQ & IQ + giải thích lý do** | Căn cứ cụ thể vào yêu cầu chính của scenario để cân bằng giữa Naturalness và Utility, sau đó xét Audio Quality. |
| **4. Endpointing / CD** | **Conversational Dynamics → Naturalness → Audio Quality** | Ưu tiên giữ lượt thoại mượt mà, không ngắt lời. Nếu A giọng ấm như bạn bè nhưng ngắt lời user ở nhiều lượt còn B giọng cứng nhắc hơn nhưng luôn đợi đúng lượt → chọn **B**. |
