# Hướng dẫn viết giải thích (Rationale) bằng tiếng Anh

> [!CAUTION]
> **Không bao giờ dùng công cụ AI** để làm task, đánh giá hai hội thoại hay viết giải thích. Bạn phải tự viết **Rationale** bằng tiếng Anh.

Phần giải thích giúp người kiểm duyệt xác minh bằng chứng bạn đưa ra và hiểu vì sao các bằng chứng đó dẫn đến đánh giá của bạn. Không cần viết quá dài nhưng phải chính xác, nhất quán và có bằng chứng kiểm chứng được.

---

## 1. Những mục LUÔN BẮT BUỘC phải giải thích

1. **Overall Preference** (lý do chọn mô hình chiến thắng)
2. **Mọi tiêu chí** được đánh giá là `Model A preferred`, `Model B preferred`, hoặc `Tie (both bad)`
   *(Lưu ý: không bắt buộc giải thích các tiêu chí `Tie (both good)` trừ khi cần làm rõ)*
3. **Mọi Task Success** ở mức `Partial` hoặc `Fail`
   *(Không bắt buộc giải thích nếu là `Pass`)*
4. **Mọi Error Cluster** bạn đã đánh dấu

---

## 2. Cấu trúc 3 ý bắt buộc cho mỗi mục

Mỗi mục trong Rationale phải có đủ 3 thành phần:
1. **Lựa chọn (Choice):** Bạn đã chọn / đánh giá gì.
2. **Bằng chứng (Evidence):** Thông tin có thể kiểm chứng được (số lượt thoại `T2, T4...`, timestamps `0:03`, trích dẫn nguyên văn, hoặc hành vi cụ thể).
3. **Lý do (Reasoning):** Vì sao bằng chứng đó thuyết phục cho lựa chọn của bạn.

> [!IMPORTANT]
> **Quy tắc bằng chứng cho lỗi âm thanh lặp lại nhiều lần:**
> Nếu một lỗi âm thanh (như tiếng bụp / pops) xuất hiện nhiều lần, không được viết chung chung kiểu *"The audio was a bit off"*. Bạn phải:
> - Nêu **tổng số lần lỗi xuất hiện** (ước lượng gần đúng), **VÀ**
> - Đưa ra **ít nhất 3 ví dụ cụ thể** (turn + timestamp, ví dụ: `T2 (0:03), T4 (0:08), T6 (0:01)`).

---

## 3. Mẫu Rationale chuẩn (bằng tiếng Anh)

### Overall Preference
```text
Overall Preference: [Model A / Model B]
Decided mainly by: [dimension(s)]
Reasoning: [why these results support the winner based on scenario priority]
```

### Dimension (cho các tiêu chí A/B preferred hoặc Tie both bad)
```text
[Dimension]: [Model A preferred / Model B preferred / Tie (both bad)]
Evidence: [turns, timestamps, quotes, or specific behaviors]
Reasoning: [why the evidence supports the rating]
```

### Task Success (cho Partial hoặc Fail)
```text
Task Success: Model [A/B] — [Partial / Fail]
Evidence: [what was completed or missed]
Reasoning: [why the evidence supports the rating]
```

### Error Cluster (cho mọi cluster đã flag)
```text
Error cluster: [cluster name] — Model [A/B]
Evidence: [turns, timestamps, quotes, or specific behaviors]
Reasoning: [how it matches the cluster definition]
```

---

## 4. Các lỗi thường gặp cần tránh (từ Screener & Review)

1. **Mâu thuẫn giữa Rating và Rationale:**
   - Ví dụ: Chọn `Audio Quality: Model A preferred` nhưng trong Rationale lại ghi `Audio Quality: Tie (both good)` → Sai nghiêm trọng.
   - Ví dụ: Evidence ghi *"Model A interrupted in T5 and T9"* nhưng Reasoning lại kết luận *"A handled turn-taking better and did not cut me off"* → Sai nghiêm trọng.
2. **Evidence mơ hồ / thiếu chi tiết:**
   - Chỉ viết *"The audio was a bit off"* hoặc *"Model B was bad"* mà không nêu turn, timestamp, quote hay số lần lỗi.
3. **Đánh nhầm Utility và Task Success khi sai ngôn ngữ:**
   - Khi Model A sai ngôn ngữ ở T2–T3 nhưng sau khi nhắc ở T4 đã chuyển sang đúng ngôn ngữ từ T5+: nội dung vẫn dễ hiểu → **Utility = Tie (both good)**, **Task Success = Partial** (không phải Fail). Nếu Model B không bao giờ chuyển lại dù đã nhắc → **Task Success = Fail**, nên **Model A thắng Overall Preference** nhờ Task Success cao hơn.
4. **Đánh nhầm thứ tự ưu tiên ở Endpointing scenario:**
   - Model A nói ấm áp, tự nhiên hơn nhưng ngắt lời user; Model B giọng máy móc hơn nhưng luôn chờ hết lượt → **Conversational Dynamics** là ưu tiên #1 của Endpointing, nên **Model B thắng**.
5. **Fact Check flag sai:**
   - Nếu công cụ Fact Check tự động flag nhầm thông tin thực tế đúng, giải thích ngắn gọn trong Rationale sau khi kiểm chứng với nguồn đáng tin.
