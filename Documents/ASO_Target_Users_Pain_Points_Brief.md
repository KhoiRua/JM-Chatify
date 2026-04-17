# Chatify ASO Brief: Target Users, Pain Points, Content Guardrails

Ngày cập nhật: 2026-04-15  
Nguồn chính: [Marketing_Advertising_Summary_SRS.md](./Marketing_Advertising_Summary_SRS.md)  
Đối chiếu chi tiết thêm từ: `Documents/SRS.html`

## 1. Mục tiêu tài liệu

Tài liệu này là nền tảng để xây chiến lược nội dung cho bộ ảnh ASO của Chatify.

Phạm vi:
- Xác định target users dựa trên SRS hiện có.
- Gom pain points của từng nhóm và các pain points giao nhau.
- Chốt các content guardrails để creative không bịa tính năng, không đi chệch chính sách Google Play, và bám đúng định hướng ASO hiện tại.

Định hướng ASO hiện tại cần khóa chặt:
- Không nhắc Premium, paywall, ads, quota, free-tier, hay bất kỳ giới hạn sử dụng nào.
- Chỉ nói về những gì app làm được.
- Toàn bộ copy dùng trên ảnh ASO phải là tiếng Anh.

Lưu ý trung thực:
- SRS không cung cấp persona đầy đủ theo tuổi, thu nhập hay dữ liệu nghiên cứu người dùng.
- Vì vậy, các target users bên dưới là suy luận có kiểm soát từ feature set, use case và flow sản phẩm đã có trong SRS.

## 2. Sửa fact về đa ngôn ngữ

Điểm cần chỉnh so với bản brief trước:

- Không được diễn đạt Chatify là app "chỉ hỗ trợ English và Vietnamese".
- `SRS.html` cho thấy:
  - `FR-1.3`: danh sách ngôn ngữ hỗ trợ lấy từ resource, mặc định theo ngôn ngữ hệ thống.
  - `5.5 Localization`: hỗ trợ tối thiểu English và Vietnamese, và có thể mở rộng theo Remote Config.

Kết luận đúng để dùng cho tài liệu chiến lược:
- Chatify là app đa ngôn ngữ.
- English và Vietnamese là mức tối thiểu đã được xác nhận.
- Không nên tự liệt kê thêm các ngôn ngữ cụ thể nếu workspace chưa cung cấp danh sách resource thật.

Hàm ý cho ASO:
- Các idea hiện có không bị phá vỡ vì trụ cột giá trị chính vẫn là chat AI, AI Skills, media và model selection.
- Tuy nhiên mọi chỗ từng neo app thành "song ngữ Việt - Anh" cần đổi sang framing rộng hơn như:
  - "multiple app languages"
  - "start in your app language"
  - hoặc lặng lẽ bỏ claim ngôn ngữ khỏi 6 ảnh chính nếu chưa cần làm hero message.

## 3. Facts sản phẩm có thể dùng cho ASO

Các điểm dưới đây là fact có trong SRS và phù hợp với định hướng ASO hiện tại:

- App mobile Chatify có các khối: onboarding, chat AI, AI Skills, media/attachment, settings, IAP và ads.
- Core value hiện tại là chat AI có hội thoại, streaming phản hồi và chọn AI model trong hội thoại.
- Có AI Skills và cho phép user tạo AI Skills riêng.
- Có 3 AI Skills built-in được xác nhận trong SRS: Math Solver, Legal Advice, Content Writing.
- Hỗ trợ đính kèm 1 ảnh, 1 PDF và chụp ảnh trực tiếp từ camera.
- Có language selection; danh sách ngôn ngữ lấy từ resource và mặc định theo ngôn ngữ hệ thống.
- App hỗ trợ tối thiểu English và Vietnamese, và có thể mở rộng thêm ngôn ngữ.

Lưu ý:
- Dù sản phẩm có IAP, ads và giới hạn free-tier, các điểm này không được dùng làm nội dung cho bộ ảnh ASO hiện tại.

## 4. Target Users suy luận từ SRS

## 4.1. Nhóm 1: Học sinh, sinh viên, người tự học cần trợ lý AI theo task

Lý do suy luận:
- SRS nêu rõ built-in AI Skills gồm Math Solver.
- Use case học tập được nêu trực tiếp trong tài liệu marketing summary.

Nhu cầu chính:
- Hỏi đáp nhanh khi học.
- Nhờ giải thích lại vấn đề khó theo cách dễ hiểu hơn.
- Có thể bắt đầu nhanh trên điện thoại thay vì setup dài.
- Có thể đặt câu hỏi từ ảnh hoặc tình huống thực tế.

Pain points:
- Bị ngắt mạch suy nghĩ khi app AI quá nhiều bước.
- AI quá chung chung, không đi thẳng vào việc học.
- Khó diễn đạt bài toán hay ngữ cảnh dài bằng text trên điện thoại.
- Cần chụp ảnh hoặc gửi tài liệu để hỏi thay vì gõ lại.

## 4.2. Nhóm 2: Nhân viên văn phòng, freelancer, người làm nội dung cần ra kết quả nhanh

Lý do suy luận:
- SRS có built-in skill Content Writing.
- Use case viết nội dung và hỏi đáp nhanh được nêu trực tiếp.

Nhu cầu chính:
- Viết nháp nhanh, chỉnh câu chữ, brainstorm ý tưởng.
- Hỏi đáp nhanh trong lúc làm việc.
- Chọn model phù hợp với từng tác vụ.
- Muốn một trải nghiệm "mở ra là dùng được".

Pain points:
- Thiếu ý tưởng hoặc bí câu chữ khi cần xử lý nhanh trên mobile.
- App AI thiên về demo công nghệ, ít đi thẳng vào kết quả công việc.
- Không muốn tạo prompt từ đầu mỗi lần.
- Muốn một AI có thể tùy biến theo workflow riêng thay vì chỉ chat generic.

## 4.3. Nhóm 3: Người dùng cần AI xử lý nội dung từ ảnh, PDF, camera

Lý do suy luận:
- SRS nêu rõ media flow gồm 1 ảnh, 1 PDF, camera.
- Đây là khác biệt thực tế so với app chỉ chat text.

Nhu cầu chính:
- Hỏi AI từ tài liệu hoặc ảnh ngay trên điện thoại.
- Chụp nhanh nội dung ngoài đời thực rồi tiếp tục hội thoại.
- Giảm thao tác copy-paste hoặc nhập tay.

Pain points:
- Nội dung cần hỏi nằm trong ảnh/PDF, không thuận tiện gõ lại.
- Muốn xử lý tình huống "đang học / đang họp / đang ở ngoài đường" bằng camera ngay lập tức.
- Dễ bỏ app nếu media flow rườm rà hoặc store screenshot không cho thấy giá trị đủ rõ.
- Dễ kỳ vọng quá tay nếu store listing dựng app thành scanner/OCR chuyên sâu trong khi fact hiện có chỉ là attach và hỏi trong chat.

## 4.4. Nhóm 4: Người dùng muốn một AI cá nhân hóa theo vai trò riêng

Lý do suy luận:
- SRS coi AI Skills là lợi thế lớn.
- User có thể tự tạo AI Skills với avatar, tên, mô tả, system prompt, model mặc định.

Nhu cầu chính:
- Tạo "trợ lý riêng" cho từng ngữ cảnh.
- Chuyển nhanh giữa các vai trò AI thay vì nhập lại bối cảnh.
- Muốn cảm giác app hiểu đúng việc mình cần làm.

Pain points:
- App AI phổ thông cho trải nghiệm quá giống nhau cho mọi tác vụ.
- Người dùng phải lặp lại bối cảnh hoặc style mong muốn trong mỗi cuộc chat.
- Khó duy trì workflow cá nhân khi không có preset theo task.
- Muốn kiểm soát trải nghiệm mà không cần setup kỹ thuật quá sâu.

## 4.5. Nhóm phụ cần xử lý cẩn trọng: Người cần hỗ trợ pháp lý sơ bộ

Lý do suy luận:
- App có built-in skill tên Legal Advice trong SRS.

Nhu cầu chính:
- Muốn hỏi nhanh hoặc đọc hiểu tình huống/tài liệu pháp lý ở mức ban đầu.

Pain points:
- Nội dung pháp lý khó đọc và nhiều thuật ngữ.
- Người dùng muốn có một điểm bắt đầu nhanh trước khi tự nghiên cứu tiếp.

Lưu ý quan trọng:
- Đây là segment có rủi ro claim cao.
- Nội dung ASO không nên hứa theo hướng "lawyer", "guaranteed legal outcome", "official legal advice", hay ngụ ý quan hệ chính thức với tổ chức pháp lý.

## 5. Pain Points giao nhau giữa các nhóm

Đây là các pain points chạm được nhiều nhóm user nhất, phù hợp để ưu tiên cho bộ ảnh ASO:

1. Cần AI dùng ngay, không muốn setup dài dòng.
2. Muốn ra kết quả nhanh trên mobile, trong các tình huống đang bận hoặc đang di chuyển.
3. Chat AI chung chung chưa đủ; người dùng muốn AI theo đúng task hoặc đúng vai trò.
4. Nhiều nội dung thực tế nằm trong ảnh/PDF, không tiện gõ lại.
5. Muốn app theo ngôn ngữ quen thuộc của mình thay vì bị khóa trong một ngôn ngữ duy nhất.
6. Muốn biết app có gì khác so với AI chat generic mà không phải đọc mô tả dài.
7. Cần cảm giác kiểm soát: chọn model, chọn skill, cá nhân hóa workflow.

## 6. Hàm ý chiến lược nội dung cho bộ ASO

Từ các pain points trên, bộ ảnh ASO nên xoay quanh các promise có thật sau:

- Start fast on mobile.
- Use AI Skills for specific tasks instead of one generic chat box.
- Bring photos, PDFs and camera context into the conversation.
- Create a custom AI Skill.
- Switch models inside the conversation.
- Start in the app language that fits the user, nếu sau này team muốn mở rộng storytelling về localization.

Các hướng thông điệp nên ưu tiên:
- Nhanh và gần gũi: ít bước, vào việc nhanh.
- Theo ngữ cảnh thực: học, viết, hỏi nhanh, xử lý file/ảnh.
- Cá nhân hóa: AI Skills riêng, đúng việc đúng mode.
- Trực quan: lợi ích phải nhìn ra được ngay qua UI và tình huống sử dụng.

Những gì không nên là trục kể chuyện của ASO hiện tại:
- Premium, upgrade, paywall.
- Free-tier limit, ads, reward loop.
- Mọi framing dựa trên scarcity hoặc ép hành động vì giới hạn.

## 7. Guardrails nội dung để không bịa tính năng

Những gì có thể nói:
- Chat AI trên mobile.
- AI Skills.
- Tạo AI Skill riêng.
- Chọn AI model.
- Hỗ trợ 1 ảnh, 1 PDF, camera trong chat.
- App có language selection và hỗ trợ đa ngôn ngữ.

Những gì không nên tự ý nói thêm nếu chưa có bằng chứng trong app hoặc tài liệu:
- Liệt kê thêm các ngôn ngữ cụ thể ngoài English và Vietnamese.
- Nhận diện nhiều ảnh hoặc nhiều file cùng lúc.
- OCR chuyên sâu, scan đa trang, phân tích file phức tạp.
- Kết quả "chính xác 100%", "expert", "replaces a professional".
- Bất kỳ benefit liên quan premium, no ads, unlimited, quota, free usage.
- Các con số, latency, mức tiết kiệm thời gian, độ chính xác nếu chưa được kiểm chứng.

## 8. Guardrails theo chính sách Google Play

Các guardrails dưới đây được đối chiếu từ tài liệu chính thức của Google Play Console Help, xác minh ngày 2026-04-15:

- Screenshot và graphic assets phải mô tả đúng chức năng thật của app.
- Không dùng claim xếp hạng hay thành tích kiểu "#1", "best", "app of the year", "popular".
- Không đưa thông tin giá/khuyến mại trên ảnh và text store listing.
- Screenshot nên dùng text tối thiểu; nếu có text thì phải rõ ràng và không gây hiểu sai chức năng.
- Nội dung phải phù hợp general audience.
- Không dùng nội dung khiến người dùng hiểu sai về quan hệ với tổ chức, thương hiệu, sản phẩm khác.

Suy luận áp dụng cho Chatify:
- Vì app có built-in skill Legal Advice, creative cần tránh framing theo hướng hành nghề pháp lý, bảo đảm kết quả, hay ngụ ý chứng nhận chuyên môn.
- Vì screenshot cần phản ánh đúng sản phẩm, bố cục ảnh ASO nên ưu tiên UI thật hoặc UI mô phỏng rất sát app thật.
- Vì app đa ngôn ngữ nhưng ASO hiện tại dùng English-only copy, không nên biến claim ngôn ngữ thành danh sách dài hoặc promise mơ hồ; nếu cần nói, chỉ nên nói ở mức "multiple app languages" hoặc thể hiện qua màn language selection.

## 9. Tác động khi chuyển sang English-only ASO copy

Đây là suy luận chiến lược từ product context hiện có:

Tác động tích cực:
- Tạo cảm giác gọn và quen với category AI app trên Google Play.
- Dễ tái dùng cho nhiều thị trường hơn khi app là đa ngôn ngữ.
- Dễ viết headline ngắn, sắc và nhất quán giữa 6 ảnh.

Tác động tiêu cực:
- Giảm một phần cảm giác gần gũi tức thì với user Việt nếu thị trường ưu tiên vẫn là Việt Nam.
- Các câu kiểu rất đời thường trong tiếng Việt khi chuyển sang English dễ mất độ "đã" hoặc mất nhịp.

Đánh giá tổng:
- Ở cấp độ chiến lược, chuyển sang English-only không phá vỡ hai idea hiện có.
- Tác động dự kiến là trung tính đến tích cực nếu copy English được viết ngắn, phổ thông, không dùng idiom khó hiểu và được chống lưng bởi UI rõ ràng.

Mitigation nên áp dụng:
- Dùng plain English, câu ngắn, động từ rõ.
- Tránh slang, tránh wordplay khó dịch văn hóa.
- Để UI và use case làm phần lớn công việc thuyết phục, không dồn quá nhiều nghĩa vào headline.

## 10. Ưu tiên target cho bộ ASO đầu tiên

Nếu cần ưu tiên cho 6 ảnh ASO đầu tiên, thứ tự nên là:

1. Nhóm học tập và hỏi đáp nhanh.
2. Nhóm làm việc / viết nội dung.
3. Nhóm cần xử lý ảnh, PDF, camera.
4. Nhóm muốn AI cá nhân hóa theo AI Skills.

Localization là lớp hỗ trợ quan trọng, nhưng không nhất thiết phải là hero angle trong 6 ảnh đầu nếu mục tiêu chính là kéo install bằng utility và task fit.

## 11. Nguồn tham chiếu chính sách

- Google Play Console Help: [Best practices for your store listing](https://support.google.com/googleplay/android-developer/answer/13393723?hl=en)
- Google Play Console Help: [Add preview assets to showcase your app](https://support.google.com/googleplay/android-developer/answer/1078870?hl=en)
- Google Play Console Help: [Deceptive behaviour](https://support.google.com/googleplay/android-developer/answer/16680223?hl=en-GB)

## 12. Kết luận ngắn

Từ SRS hiện tại, Chatify có 5 trụ cột giá trị có thể chuyển hóa thành ASO:

1. Chat AI nhanh trên mobile.
2. AI Skills theo đúng việc.
3. Xử lý nội dung từ ảnh/PDF/camera.
4. Tạo AI Skill riêng và chọn model theo task.
5. Đa ngôn ngữ ở cấp độ sản phẩm, dù current ASO copy được khóa là English-only.

Trọng tâm creative nên là: giải quyết việc thật, vào việc nhanh, đúng vai trò, đúng ngữ cảnh, dùng plain English, và tuyệt đối không hứa những gì app chưa có.
