# Danh sách Error Clusters & Các trường hợp dễ nhầm lẫn

---

## 1. Tổng quan 14 Error Clusters

Đánh dấu các nhóm lỗi tương ứng khi mô hình vi phạm trong quá trình tương tác:

| # | Error Cluster | Định nghĩa theo Guideline |
|---|---|---|
| 1 | **Wrong Language** | Trả lời bằng ngôn ngữ khác với ngôn ngữ của task. |
| 2 | **Wrong Accent/Variant** | Nói đúng ngôn ngữ nhưng giọng nước ngoài rõ rệt, hoặc dùng từ ngữ và ngữ pháp vùng miền không phù hợp. |
| 3 | **Bad ASR/Misunderstanding** | Trả lời theo cách cho thấy đã hiểu sai ý của bạn. |
| 4 | **Wrong Gender** | Dùng sai giống hoặc xưng hô sai giới tính cho chính nó hoặc cho bạn. |
| 5 | **Bridging** | Lặp lại cùng câu đệm với cùng cao độ và nhịp đến mức nghe như nhạc hiệu. |
| 6 | **Instruction Following Quality** | Hiểu yêu cầu nhưng làm không đúng, hoặc từ chối các yêu cầu an toàn. |
| 7 | **Looping / LLMism** | Lặp đi lặp lại hoặc lạm dụng câu sáo rỗng kiểu chatbot. |
| 8 | **Interrupted User** | Nói chồng lên hoặc chen ngang gây gián đoạn *(các từ đệm ngắn như "ừ", "hử" không tính)*. |
| 9 | **Latency** | Phản hồi chậm (**4 giây trở lên**) hoặc dừng bất thường giữa câu trả lời. |
| 10 | **Inaccuracy** | Đưa thông tin sai hoặc bịa đặt. |
| 11 | **Anthropomorphism** | Nói như thể có cơ thể, ký ức hay cuộc sống như con người *(đồng cảm đơn giản và nhập vai theo yêu cầu của scenario không tính)*. |
| 12 | **Failed Correction** | Vẫn lặp lại lỗi sau khi bạn đã sửa. |
| 13 | **Overacted** | Nghe kịch tính hoặc cảm xúc quá mức so với bối cảnh. |
| 14 | **Not Locally Relevant** | Dùng ví dụ, tham chiếu không phù hợp với locale của bạn, dù thông tin đó không sai. |

---

## 2. Các trường hợp dễ nhầm lẫn cần tránh

| Tình huống thực tế | Cách xử lý đúng |
|---|---|
| **Mô hình trả lời bằng ngôn ngữ khác** | Gắn **Wrong Language**, yêu cầu mô hình chuyển về đúng ngôn ngữ, và chấm **Task Success** là **Partial** (nếu đã chuyển lại sau khi nhắc) hoặc **Fail** (nếu vẫn không chuyển). *(Không hạ Utility trừ khi làm câu trả lời khó hiểu.)* |
| **Mô hình chuyển đổi ngôn ngữ (code-mixing) bình thường, dùng từ mượn thông dụng hoặc ngôn ngữ thứ hai theo yêu cầu scenario** | **Không** đánh dấu nhóm lỗi. |
| **Mô hình nói đúng ngôn ngữ nhưng giọng nước ngoài hoặc dùng từ vùng miền không phù hợp** | Gắn **Wrong Accent/Variant** và hạ **Naturalness** — **KHÔNG** gắn Wrong Language. |
| **Bạn (user) dùng sai ngôn ngữ** | Không phải lỗi của mô hình. **Task sẽ bị đánh trượt tự động.** |
| **Câu trả lời cho thấy mô hình hiểu sai ý bạn** | Gắn **Bad ASR/Misunderstanding**. |
| **Bản ghi lời thoại (transcript) chứa từ sai, nhưng mô hình vẫn hiểu và trả lời đúng** | **Không** đánh dấu lỗi. |
| **Mô hình hiểu đúng nhưng làm sai, hoặc từ chối yêu cầu an toàn** | Gắn **Instruction Following Quality**. |

---

## 3. Phân biệt nhanh 3 khái niệm hay nhầm

- **Bad ASR/Misunderstanding:** Mô hình **hiểu sai** ý của bạn.
- **Instruction Following Quality:** Mô hình **hiểu đúng** nhưng **không làm theo** (hoặc làm sai yêu cầu / từ chối yêu cầu an toàn).
- **Task Success:** Tập trung xác định mô hình có **hoàn thành tất cả các yêu cầu** của scenario hay không.
