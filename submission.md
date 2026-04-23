```markdown
# Day 16 Submission — Team [tên team]

## Members

Đặng Quang Minh-2A202600022

## 1. Idea reframed

Original idea:
  >  Xây dựng chatbot AI giúp trả lời thắc mắc của sinh viên nhanh chóng.

Reframed as a product opportunity:

> Bộ phận hỗ trợ sinh viên tại các trường đại học đang bị quá tải bởi số lượng lớn câu hỏi lặp lại (lịch học, thủ tục, giấy tờ), dẫn đến phản hồi chậm và trải nghiệm kém. Chúng tôi tin rằng nếu sinh viên có thể nhận được câu trả lời ngay lập tức, rõ ràng và có hướng dẫn cụ thể (thay vì phải chờ email), họ sẽ tiết kiệm thời gian, tránh sai sót và ra quyết định nhanh hơn.

---

## 2. Customer / Segment Card

- **Segment name:** Sinh viên năm 1–2 tại đại học, thường xuyên gặp vấn đề với thủ tục hành chính
- **Operational context:** Sinh viên cần hỏi thông tin nhưng phải tìm qua nhiều nguồn (web, email, bạn bè) và thường không rõ ràng.
- **Recurring workflow:** Có thắc mắc → tìm thông tin → không hiểu → gửi email → chờ 1–3 ngày → nhận câu trả lời chưa đủ rõ
- **Pain moment:** Khi gần deadline (đăng ký môn, nộp giấy tờ) nhưng chưa có câu trả lời → dễ bị trễ hoặc làm sai
- **Why now:** 
+ Sinh viên quen với chat nhanh (Messenger, Zalo)
+ Trường đang số hóa hệ thống
+ AI đã đủ tốt để trả lời theo ngữ cảnh
- **Access path:** 
+ Cổng thông tin sinh viên
+ Nhóm Facebook sinh viên
+ LMS / website trường

One-sentence description:
> Sinh viên cần câu trả lời rõ ràng và nhanh về thủ tục hành chính nhưng bị kẹt vì hệ thống hỗ trợ chậm và không rõ ràng.

---

## 3. Need Map (2–3 needs)

### Need #1 (priority)
- **Statement (JTBD):** When [...], I want [...], so I can [...].
Khi tôi có câu hỏi gấp về thủ tục, tôi muốn nhận được câu trả lời rõ ràng ngay lập tức, để tôi có thể hoàn thành đúng hạn.
- **Current workaround:** 
Gửi email
Hỏi bạn bè
Hỏi group Facebook
- **Pain signal:** [...]
Chờ lâu (1–3 ngày)
Miss deadline
Stress
- **Evidence / proxy evidence:**
Sinh viên thường phàn nàn về phản hồi chậm
Bộ phận hỗ trợ nhận nhiều câu hỏi lặp lại
- **Why underserved:** Các kênh hiện tại là thủ công, không scale được.

### Need #2
- **Statement (JTBD):** Khi tôi nhận câu trả lời nhưng chưa hiểu rõ, tôi muốn được giải thích thêm ngay lập tức, để hiểu chính xác cần làm gì.
- **Current workaround:** 
Gửi email lại
Hỏi nhiều người
- **Pain signal:** 
Hiểu sai quy trình
Tốn thời gian trao đổi nhiều lần
- **Evidence / proxy evidence:** 
Email thường phải trao đổi nhiều lần
Sinh viên hỏi đi hỏi lại
- **Why underserved:** FAQ tĩnh không hỗ trợ hỏi lại.

### Need #3 (optional)
- **Statement (JTBD):** Khi tôi hỏi một câu hỏi, tôi muốn được gợi ý các bước liên quan, để không bỏ sót thông tin quan trọng.
- **Current workaround:** 
Hỏi từng câu riêng lẻ
Tự tìm thêm
- **Pain signal:** 
Thiếu thông tin
Làm sai quy trình
- **Evidence / proxy evidence:** Sinh viên hỏi nhiều câu liên quan rời rạc
- **Why underserved:** Hệ thống hiện tại không chủ động hướng dẫn.

---

## 4. Strategy Statement

For [target customer]
who struggle with [underserved need],
our product helps them [core outcome]
through [distinct approach],
unlike [current alternatives],
because we can leverage [advantage].

Dành cho sinh viên đại học đang gặp khó khăn với thủ tục hành chính,
những người gặp vấn đề với việc phản hồi chậm và không rõ ràng,
sản phẩm của chúng tôi giúp họ nhận được câu trả lời ngay lập tức và có hướng dẫn cụ thể,
thông qua AI hội thoại có khả năng hỏi lại và hướng dẫn từng bước,
khác với email hỗ trợ hoặc FAQ tĩnh,
vì chúng tôi tận dụng AI hiểu ngữ cảnh và tạo câu trả lời có cấu trúc.
---

## 5. Moat Hypothesis

**Moat mechanism:** Workflow embedding + tích lũy dữ liệu (data compounding)

If we deploy [N] times in [vertical/context], the following improve:
1. Hiểu rõ các câu hỏi phổ biến của sinh viên
2. Trả lời chính xác hơn theo từng trường
3. Tối ưu cách trình bày câu trả lời

Why competitors cannot easily replicate this:
> Cần tích hợp sâu vào hệ thống từng trường và tích lũy dữ liệu hỏi–đáp theo thời gian.

---

## 6. Initial TAM / SAM / SOM view

| Layer | Estimate | Key assumptions | Confidence |
|---|---|---|---|
| TAM | [$5B–$10B] | Thị trường EdTech toàn cầu | low |
| SAM | [$50M–$200M] | Sinh viên đại học tại VN | low   |
| SOM | [$0.5M–$2M] | Triển khai 3–5 trường | low |

**Top 3 unknowns requiring further research:**
1. Trường có willing trả tiền không 
2. Khó khăn khi tích hợp hệ thống
3. Sinh viên có tin AI không

**Judgment:**
- Worth pursuing now


---

## 7. Positioning Note (2 sentences)

**What we are:**
> Trợ lý AI hỗ trợ sinh viên trả lời nhanh và rõ ràng các vấn đề hành chính, và các thủ tục pháp lý trong trường

**What we are not / not yet:**
> Không phải chatbot chung chung hay thay thế hoàn toàn con người.

---

## 8. Self-assessment before Day 17

Moat chưa đủ mạnh (dễ bị copy nếu không có data)

> [trả lời thật — đây là input quan trọng cho Day 17]

Open questions chúng tôi muốn khám phá thêm ở Day 17:
1. MVP nhỏ nhất là gì?
2. Làm sao đảm bảo câu trả lời đúng?
3. Làm sao tạo trust với sinh viên?
```

---