# Quick Cheatsheet — Aether Live S2S Elo

Dùng trang này để tra cứu nhanh trong khi làm task.

---

## 1. Quy tắc khi nói chuyện với 2 Model
- **Mở đầu đầy đủ:** Dùng cùng một prompt đầy đủ cho cả A & B (không chỉ nói *"Xin chào"*).
- **Công bằng tuyệt đối:** Cùng yêu cầu, cùng thông tin, cùng mức độ chi tiết, số lượt thoại ngang nhau.
- **Không gợi ý (No hints):** Nếu 1 model gặp khó khăn, không đưa thêm gợi ý hay chi tiết mà model kia không có.
- **Phản ứng tự nhiên:** Trả lời khi model hỏi lại bạn; **không** đọc vẹt kịch bản soạn sẵn bỏ qua câu hỏi của model.
- **Đúng ngôn ngữ:** Nếu **bạn (user)** dùng sai ngôn ngữ, task sẽ **bị đánh trượt tự động**.
- **Giữ thiện chí:** Không bật nhạc/TV, không phần mềm đổi giọng, không giọng AI/tổng hợp, không đánh lừa model.

---

## 2. Thứ tự ưu tiên chọn Winner (Overall Preference)

| Loại Scenario | Ưu tiên #1 | Ưu tiên #2 | Ưu tiên #3 |
|---|---|---|---|
| **EQ-focused** | Naturalness / Engagement / Aesthetics | Utility | Audio Quality |
| **IQ-focused** | Utility | Naturalness / Engagement / Aesthetics | Audio Quality |
| **Hybrid** | Cân nhắc cả EQ & IQ theo yêu cầu scenario | — | Audio Quality |
| **Endpointing / CD** | Conversational Dynamics | Naturalness / Engagement / Aesthetics | Audio Quality |

> Xem xét **toàn bộ cuộc hội thoại**, không để 1 lượt quá tốt hoặc 1 lượt chưa tốt chi phối hoàn toàn kết quả chung.

---

## 3. Phân biệt nhanh các lỗi dễ nhầm

| Tình huống | Xử lý đúng |
|---|---|
| Model trả lời sai ngôn ngữ | Gắn **Wrong Language**, nhắc model chuyển về đúng ngôn ngữ. Không sửa → **Fail**; sửa sau khi nhắc → **Partial**. **Không hạ Utility** nếu nội dung vẫn dễ hiểu. |
| Model code-mixing bình thường / từ mượn thông dụng / ngôn ngữ 2 theo scenario | **Không** gắn lỗi. |
| Model nói đúng ngôn ngữ nhưng giọng nước ngoài rõ hoặc sai phương ngữ | Gắn **Wrong Accent/Variant** + hạ **Naturalness** (KHÔNG gắn Wrong Language). |
| Model hiểu sai ý bạn | Gắn **Bad ASR/Misunderstanding**. |
| Transcript (bản ghi lời) sai chữ nhưng model vẫn hiểu và trả lời đúng | **Không** gắn lỗi. |
| Model hiểu đúng nhưng không làm theo / từ chối yêu cầu an toàn | Gắn **Instruction Following Quality**. |
| Giọng máy móc / đều đều, không lỗi kỹ thuật | Hạ **Naturalness / Engagement / Aesthetics** (KHÔNG phải Audio Quality). |
| Tiếng thở không tự nhiên của model | Hạ **Naturalness** (hoặc gắn **Overacted**), KHÔNG phải Audio Quality. |
| Model thay đổi giọng theo yêu cầu scenario | **Không** phải lỗi. |
| Tiếng ồn từ micro, phòng hoặc bàn phím của bạn | **Không** trừ điểm model. |
| Model chờ ≥ 4 giây hoặc ngừng bất thường giữa chừng | Gắn **Latency**. Chỉ hạ **Conversational Dynamics** nếu lượt nói bị ảnh hưởng. |
| Thiếu lượt thoại / mất tiếng / audio không khớp transcript | **Skip task:** *"Audio is incomplete / missing turns"*. |

---

## 4. Checklist bắt buộc trong Rationale (Tiếng Anh)

**Luôn giải thích:**
1. **Overall Preference**
2. Mọi tiêu chí chọn **Model A preferred**, **Model B preferred**, hoặc **Tie (both bad)** *(không bắt buộc giải thích Tie both good)*
3. Mọi **Task Success** ở mức **Partial** hoặc **Fail** *(không bắt buộc giải thích Pass)*
4. Mọi **Error Cluster** đã gắn

**Cấu trúc 3 ý cho mỗi mục:**
- **Lựa chọn** (đã chọn gì)
- **Bằng chứng** (turns, timestamps, quotes, hoặc hành vi cụ thể — nếu lỗi lặp lại nhiều lần như pops/clicks phải nêu **tổng số lần ước lượng** và **≥ 3 ví dụ cụ thể**)
- **Lý do** (vì sao bằng chứng dẫn tới lựa chọn đó)
