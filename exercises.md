# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
- `0.0`: Phản hồi gần như **giống hệt nhau** mỗi lần chạy — model chọn token có xác suất cao nhất, kết quả rất ổn định và có thể đoán trước.
- `0.5`: Vẫn mạch lạc nhưng có thêm chút đa dạng trong cách diễn đạt.
- `1.0`: Câu chữ sáng tạo hơn, đôi khi chọn góc độ bất ngờ hơn về cùng một chủ đề.
- `1.5`: Dễ lan man, lủng củng hoặc đưa ra thông tin kém chính xác hơn — model "liều lĩnh" hơn trong việc chọn token ít phổ biến.


**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
`0.1 – 0.3`Vì chatbot CSKH cần **nhất quán, chính xác và đáng tin cậy**. Khách hàng hỏi về chính sách hoàn tiền hay trạng thái đơn hàng — câu trả lời phải giống nhau dù hỏi lần 1 hay lần 10, không cần sáng tạo.
---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> khoảng 5 lần

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> Các trường hợp yêu cầu tính chính xác cao như việc trích dẫn liên quan đến pháp luật

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi người dùng đang chờ trực tiếp và response dài — ví dụ chatbot hội thoại, viết code, soạn bài viết. Thay vì nhìn màn hình trống 8–10 giây, người dùng thấy chữ xuất hiện ngay lập tức, giảm perceived latency đáng kể dù tổng thời gian xử lý không thay đổi.Non-streaming phù hợp hơn khi không có người dùng trực tiếp trong vòng lặp — như batch processing ,pipeline tự động, hoặc khi logic downstream cần toàn bộ response trước mới xử lý được (parse JSON, gọi tool, validate output). Trong những trường hợp đó, streaming chỉ làm tăng độ phức tạp code mà không mang lại lợi ích gì.

## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
