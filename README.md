# Aether — Live S2S Elo Guideline

Kho tài liệu hướng dẫn thực hiện task **Aether Live S2S Elo** (đánh giá hội thoại giọng nói trực tiếp giữa **Model A** và **Model B**).

> [!CAUTION]
> **Quy định tuân thủ:** Không bao giờ dùng công cụ AI để làm task, đánh giá hai hội thoại hay viết giải thích. Bạn phải tự trò chuyện bằng giọng thật của mình và tự viết **Rationale** bằng tiếng Anh.

---

## Tổng quan tác vụ Live S2S Elo

Trong mỗi task, bạn được cung cấp một tình huống (**Scenario**) và hai mô hình (**Model A** và **Model B**). Nhiệm vụ của bạn gồm 3 phần chính:

1. **Trò chuyện công bằng, tự nhiên** với cả hai mô hình bằng giọng thật dựa trên kịch bản được giao.
2. **Đánh giá** mỗi cuộc hội thoại theo các tiêu chí và gắn **Error Cluster** phù hợp.
3. **Chọn mô hình chiến thắng** (*Overall Preference*) và **viết giải thích (Rationale) bằng tiếng Anh** kèm bằng chứng có thể kiểm chứng.

---

## Cấu trúc tài liệu

| Tài liệu | Nội dung |
|---|---|
| [QUICK-CHEATSHEET.md](QUICK-CHEATSHEET.md) | Bảng tra nhanh 1 trang để mở song song khi làm task |
| [docs/01-workflow-9-steps.md](docs/01-workflow-9-steps.md) | Quy trình 9 bước từ đọc kịch bản đến kiểm tra trước khi nộp |
| [docs/02-evaluation-dimensions.md](docs/02-evaluation-dimensions.md) | Tiêu chí chấm điểm, thứ tự ưu tiên theo loại Scenario & Audio Quality |
| [docs/03-error-clusters.md](docs/03-error-clusters.md) | Định nghĩa 14 nhóm lỗi (Error Clusters) và các ca dễ nhầm lẫn |
| [docs/04-rationale-guide.md](docs/04-rationale-guide.md) | Quy tắc & mẫu viết Rationale tiếng Anh + các lỗi hay gặp khi review |

---

## Tóm tắt thứ tự ưu tiên chọn Winner

| Loại Scenario | Thứ tự ưu tiên |
|---|---|
| **EQ-focused** | `Naturalness / Engagement / Aesthetics` → `Utility` → `Audio Quality` |
| **IQ-focused** | `Utility` → `Naturalness / Engagement / Aesthetics` → `Audio Quality` |
| **Hybrid** | Cân nhắc cả **EQ** và **IQ** dựa theo yêu cầu scenario, giải thích rõ lý do |
| **Endpointing / CD** | `Conversational Dynamics` → `Naturalness / Engagement / Aesthetics` → `Audio Quality` |

---

## Bắt đầu nhanh trước mỗi task

- [ ] Đeo **tai nghe stereo** (không dùng loa ngoài hay tai nghe mono) và làm bài test âm thanh trái / giữa / phải.
- [ ] Đảm bảo môi trường yên tĩnh (không bật nhạc hay TV).
- [ ] Đọc kỹ **Loại scenario**, **Ngôn ngữ yêu cầu** (thanh màu xanh lam `Needs: ...`), **What To Do**, và **Skills Tested**.
- [ ] Mở [QUICK-CHEATSHEET.md](QUICK-CHEATSHEET.md) để đối chiếu trong lúc chấm điểm và viết Rationale.
