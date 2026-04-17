# ASO QC Report

Ngày cập nhật: 2026-04-15  
Trạng thái: Đã QC lại sau 3 thay đổi chiến lược

## 1. Các thay đổi chiến lược đã được áp vào QC

1. App là **đa ngôn ngữ**, không được mô tả là chỉ có English/Vietnamese.
2. **ASO không được nhắc Premium, paywall, ads, limits, quota hoặc bất kỳ upsell nào.**
3. **Toàn bộ copy trên ảnh ASO phải là tiếng Anh.**

Nguồn đối chiếu:
- `G:\JM Studio\Chatify\Documents\Marketing_Advertising_Summary_SRS.md`
- `G:\JM Studio\Chatify\Documents\ASO_Target_Users_Pain_Points_Brief.md`
- `Documents/SRS.html` cho chi tiết localization

## 2. QC Rubric v2

### 2.1. Bám fact sản phẩm

- Chỉ dùng các điểm đã có trong tài liệu nguồn: chat AI, AI Skills, tạo AI Skill riêng, chọn AI model, media flow với 1 ảnh hoặc 1 PDF hoặc camera, language selection, hỗ trợ đa ngôn ngữ.
- Không bịa tính năng, không phóng đại năng lực, không thêm quota, độ chính xác, hay lợi ích chưa được xác nhận.
- Không liệt kê thêm các ngôn ngữ cụ thể ngoài phần đã được xác nhận.

### 2.2. Không dùng monetization/limit messaging

- Không nhắc Premium, upgrade, paywall, ads, free-tier, quota, limits, unlimited, no ads.
- Không kể câu chuyện theo hướng scarcity hoặc ép hành động vì giới hạn.

### 2.3. English-only copy quality

- Headline và subheadline phải là tiếng Anh.
- English phải ngắn, phổ thông, dễ hiểu nhanh trên store screenshot.
- Tránh idiom khó hiểu, slang, hoặc copy quá "quảng cáo" làm giảm clarity.

### 2.4. Đúng target users và pain points

- Concept phải khớp ít nhất một nhóm mục tiêu trong brief.
- Pain point phải có thật trong brief.
- Lời hứa giải pháp phải nối logic với feature thật của Chatify.

### 2.5. Google Play policy compliance

- Không deceptive: không mô tả sai chức năng, không dựng cảm giác app làm được việc ngoài thực tế.
- Không dùng claim kiểu `#1`, `best`, thành tích, testimonial mơ hồ, so sánh gây hiểu lầm.
- Không chèn giá, khuyến mãi, discount, hay bất kỳ trục monetization nào vào ASO.
- Tránh claim nhạy cảm, đặc biệt với hướng pháp lý.
- Nội dung và hình ảnh phải phù hợp general audience.

### 2.6. Severity rủi ro

- `Low`: chủ yếu là tối ưu wording và execution.
- `Medium`: có nguy cơ hiểu sai fact hoặc policy risk nhẹ, cần sửa trước khi triển khai.
- `High`: có claim sai sản phẩm hoặc risk policy đáng kể.
- `Critical`: deceptive hoặc vi phạm rõ, không được dùng.

## 3. Re-QC Concept A

### 3.1. Kết luận tổng

`Pass`

### 3.2. Điểm mạnh

- Đã bỏ hoàn toàn Premium/limit messaging.
- Đã chuyển toàn bộ headline/subheadline/CTA dự kiến sang tiếng Anh.
- Vẫn bám chặt các trục fact: chat AI, AI Skills, media, custom skill, model selection.
- Hướng utility rõ ràng, dễ hiểu, dễ dựng thành screenshot flow.

### 3.3. Vấn đề cần giữ chặt khi thiết kế

- Headline ảnh 1 `Start with the task, not the setup` đã tốt hơn bản cũ, nhưng visual vẫn cần tránh cảm giác app "handles everything". Đây là `claim risk` nhẹ.
- Ảnh 3 đã ghi rõ `one photo, one PDF`, đây là điểm tốt. Tuy nhiên nếu visual hiển thị nhiều thumbnail cùng lúc thì sẽ thành `visual risk`.
- Ảnh 4 không nên làm `Legal Advice` nổi bật.
- English-only làm concept này bớt lực khẩu ngữ so với bản tiếng Việt. Đây không phải policy risk, nhưng là `conversion risk` nhẹ nếu target chính là Việt Nam.

### 3.4. Mức độ rủi ro

`Low`

### 3.5. Đánh giá tác động của English-only

- Tác động: `Neutral to slightly negative` nếu chỉ xét thị trường Việt Nam.
- Lý do: concept này vốn mạnh nhờ cảm giác đời thường và khẩu ngữ; khi sang English, độ "gần miệng" giảm đi.
- Mitigation: giữ câu cực ngắn, verb-led, và để UI làm rõ use case.

### 3.6. Khuyến nghị hành động

- Đi tiếp được như một phương án dự phòng mạnh.
- Không cần làm lại concept.
- Khi triển khai thật, ưu tiên visual clarity hơn copy creativity.

## 4. Re-QC Concept B

### 4.1. Kết luận tổng

`Pass`

### 4.2. Điểm mạnh

- Đã bỏ hoàn toàn Premium/limit messaging.
- Đã chuyển toàn bộ copy ASO sang tiếng Anh với cấu trúc ngắn và rõ.
- Định vị vẫn sắc nhất ở trục AI Skills, nên khác biệt tốt hơn với các app AI chat generic.
- Progression 6 ảnh vẫn chặt: khác biệt, study, writing, media, custom skill, model choice.
- Không đóng khung app là chỉ song ngữ; đã tránh claim ngôn ngữ quá hẹp.

### 4.3. Vấn đề cần giữ chặt khi thiết kế

- Ảnh 1 `One skill for every task` mạnh và dễ nhớ, nhưng visual phải rất tiết chế số lượng skill card để không tạo `claim risk`.
- Ảnh 2 và ảnh 3 phải tránh mọi before/after hoặc wording hàm ý outcome mạnh như điểm số tốt hơn hay business result tốt hơn.
- Ảnh 4 vẫn là vùng `visual risk` nếu execution đi theo hướng scanner/OCR chuyên sâu.
- Ảnh 5 không được dùng wording kiểu "understands you completely".

### 4.4. Mức độ rủi ro

`Low`

### 4.5. Đánh giá tác động của English-only

- Tác động: `Neutral to positive`.
- Lý do: concept này vốn mạnh ở nhịp ngắn và logic task-based; chuyển sang English làm headline crisp hơn và hợp category AI app đa ngôn ngữ hơn.
- Mitigation: vẫn nên tránh idiom hoặc slogan quá bóng bẩy; plain English là đủ mạnh.

### 4.6. Khuyến nghị hành động

- Đây vẫn là concept nên đi tiếp ưu tiên.
- Không cần làm lại concept.
- Chỉ cần siết execution visual đúng fact.

## 5. QC Recommendation

### Concept nên đi tiếp

- Nên ưu tiên đi tiếp `Concept B`.

Lý do:
- Giữ được khác biệt rõ nhất sau khi bỏ premium messaging.
- Chịu English-only tốt hơn Concept A.
- Ít bị hụt lực hơn khi mất chất khẩu ngữ tiếng Việt.

### Concept dự phòng

- `Concept A` vẫn tốt và an toàn, đặc biệt nếu team muốn một hướng utility-driven, ít "branding" hơn.

### Các chỉnh sửa ưu tiên nhất trước khi sang thiết kế

1. Giữ đúng fact media:
- Chỉ 1 ảnh hoặc 1 PDF hoặc camera trong một flow rõ ràng.

2. Giữ đúng fact đa ngôn ngữ:
- Không nói app chỉ có English/Vietnamese.
- Không tự liệt kê thêm ngôn ngữ cụ thể nếu chưa có danh sách resource thật.

3. Giữ English-only copy thật đơn giản:
- Dùng câu ngắn, động từ rõ, không slogan hóa quá đà.

4. Tuyệt đối không để ASO lẫn monetization:
- Không Premium.
- Không upgrade.
- Không no ads.
- Không unlimited.
- Không free-tier limit.

## 6. Kết luận cuối

Sau khi re-QC với 3 ràng buộc mới, cả hai concept đều vẫn dùng được.

Thứ tự khuyến nghị:
1. `Concept B` đi trước.
2. `Concept A` làm phương án dự phòng hoặc nguồn tham chiếu frame utility.
