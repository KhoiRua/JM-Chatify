# Tóm Tắt SRS Cho Marketing & Advertising

**Nguồn:** `Documents/SRS.html`  
**Phạm vi:** Chỉ giữ lại các thông tin có giá trị cho marketing, quảng cáo, tăng trưởng người dùng, và đo lường hiệu quả chiến dịch.

## 1. Bức tranh sản phẩm

- Ứng dụng là **Chatify** cho mobile, có các khối chính: onboarding, chat AI, AI Skills, media/attachment, settings, IAP và ads.
- Ứng dụng hỗ trợ tối thiểu **English** và **Vietnamese**; danh sách ngôn ngữ hỗ trợ lấy từ resource và có thể mở rộng thêm theo Remote Config.
- Hệ thống đã có sẵn **Firebase Remote Config, Firebase Analytics, Crashlytics**, nên campaign và monetization có thể được tối ưu theo dữ liệu thực tế.

## 2. Các functions trong app để phục vụ content ASO/ADS

### FR-1. Splash & Language Selection

- Đây là điểm chạm first-run đầu tiên, phù hợp cho content về "quick start" và "dễ dùng ngay từ lần mở đầu".
- Hỗ trợ chọn ngôn ngữ, nên có thể tách content theo từng thị trường/ngôn ngữ mục tiêu thay vì đóng khung ở riêng English và Vietnamese.

### FR-2. Onboarding

- Có 3 slide giới thiệu tính năng.
- Sau slide 2 có thể hiển thị Native Ad Full Screen nếu Remote Config bật.
- Đây là nguồn ý tưởng cho **store screenshots**, **app preview video**, và **paid ads creative** theo kiểu problem-solution.

### FR-3. Chat

- Là function lõi của app và là value proposition quan trọng nhất.
- Có typing indicator, stream/append response, gửi text, và hỗ trợ conversation.
- Có giới hạn free-tier, nên content quảng cáo cần gắn với pain point "hết lượt chat" và giải pháp "xem ads / lên Premium".

### FR-4. Select AI Model

- User có thể đổi AI model trong hội thoại.
- Có model Free và Premium, nên content có thể nhấn mạnh "chọn đúng model cho đúng nhu cầu".

### FR-5. AI Skills

- Lưu ý nội bộ: team phát triển có thể gọi chức năng này là **AI Profile**, nhưng trên app và trong truyền thông phải dùng tên **AI Skills**.

- User có thể tạo AI Skills riêng với avatar, tên, mô tả, system prompt, và model mặc định.
- Có 3 built-in profile: **Math Solver**, **Legal Advice**, **Content Writing**.
- Đây là lợi thế lớn cho ASO/ADS vì có thể biến thành content theo use case:
  - học tập
  - pháp lý
  - viết nội dung
  - cá nhân hóa AI

### FR-6. Media & Camera

- Hỗ trợ đính kèm 01 ảnh, 01 PDF, và chụp ảnh trực tiếp.
- Đây là góc content tốt cho các ad angle như:
  - AI đọc ảnh
  - AI hỗ trợ tài liệu/PDF
  - AI xử lý nội dung từ camera

### FR-7. Settings

- Có Personalization, AI Skills Management, Language, Rate us, Share, Privacy, About.
- Đây là nhóm function hỗ trợ **retention content** và **organic growth content**.
- Đặc biệt `Share` và `Rate us` là hai hành vi nên được kích hoạt bằng content và in-app prompt đúng thời điểm.

### FR-8. IAP / Paywall

- Có paywall với Weekly, Monthly, Yearly, Lifetime.
- Function này là nền để viết content chuyển đổi: "unlock premium", "no ads", "unlimited chat", "premium models".

### FR-9. Ads

- Có Native Full Screen sau onboarding.
- Free user chạm limit sẽ thấy Rewarded Ads.
- Đây là cơ sở để xây content theo mô hình:
  - free experience
  - reward loop
  - upgrade loop

### FR-10. System

- Bao gồm menu, history, new conversation, upgrade, quit dialog.
- Phần này ít dùng cho ad creative hơn, nhưng hữu ích cho content về "đa tác vụ", "quản lý lịch sử", "nâng cấp nhanh".

## 3. Gợi ý content angle cho ASO và ADS

- **Pain point angle:** hết lượt chat, cần AI dùng ngay, cần model mạnh hơn, muốn không bị ads làm phiền.
- **Use case angle:** học tập, viết nội dung, hỗ trợ pháp lý, hỏi đáp nhanh, đọc ảnh/PDF, trò chuyện cá nhân hóa.
- **Premium angle:** unlimited chat, no ads, unlock models, priority experience.
- **Retention angle:** share app, rate us, tạo AI Skills riêng, lưu lịch sử hội thoại.
- **Localization angle:** không nên đóng khung app là chỉ song ngữ; hiện trạng đúng là app hỗ trợ tối thiểu English và Vietnamese, có language selection, và có thể mở rộng thêm ngôn ngữ.

Lưu ý vận dụng cho bộ ASO hiện tại:
- Không dùng `Premium angle` hoặc `Pain point angle` liên quan free-tier limit/ads/paywall trong nội dung screenshot ASO.
- Bộ ASO hiện tại chỉ nên kể các điểm mà app làm được ở cấp độ feature và use case.

## 4. Những điểm quan trọng cho marketing

- Onboarding gồm **3 slide giới thiệu tính năng**.
- Sau **slide 2** có thể hiển thị **Native Ad Full Screen** nếu Remote Config bật.
- Free user bị giới hạn **mặc định 2 tin nhắn**. Khi chạm giới hạn sẽ hiện trạng thái **Reach The Limit** và CTA **Watch Ads**.
- Khi xem **Rewarded Ads** xong, user sẽ được cộng thêm **2 free-tier message**.
- Sau **3 lần** xem rewarded ads, lần thứ **4** sẽ hiện dialog hỏi mua **IAP** trước khi tiếp tục xem ads.
- Premium sẽ **tắt toàn bộ ads**, **bỏ giới hạn tin nhắn**, và **mở khóa model Premium**.

## 5. Cấu trúc kiếm tiền

- Paywall hỗ trợ các gói từ Google Play Billing:
  - Weekly
  - Monthly
  - Yearly
  - Lifetime
- Paywall có thể mở ở 3 điểm:
  - User bấm **Premium**
  - User chạm **limit chat**
  - User chọn **model Premium**
- Sau khi mua thành công cần cập nhật entitlement ngay để:
  - ẩn ads
  - bỏ giới hạn
  - mở khóa model
- Có hỗ trợ **Restore Purchase**.

## 6. Cơ hội tăng trưởng và retention

- Menu có các mục:
  - **Rate us**
  - **Share**
  - **Privacy**
  - **About**
  - **Upgrade**
  - **History**
  - **New Conversation**
- Đây là các điểm chạm tốt cho:
  - referral
  - review acquisition
  - upsell Premium
  - lifecycle marketing
- Màn **Settings** có **Personalization** và **AI Skills Management**, phù hợp để nhắc giá trị Premium hoặc gợi ý nâng cấp.

## 7. Đo lường và tối ưu

- Firebase Analytics có thể theo dõi các event quan trọng như:
  - hoàn thành onboarding
  - chạm limit free chat
  - xem rewarded ad
  - mở paywall
  - chuyển đổi mua hàng
  - share
  - rate us
- Remote Config điều khiển:
  - tần suất ads
  - ad IDs
  - một phần logic hiển thị
- Điều này cho phép marketing/monetization A/B test mà không cần phát hành app mới.
- Crashlytics đã có sẵn, nên các campaign lớn cần được theo dõi theo **crash-free rate**.

## 8. Ràng buộc quan trọng

- Không được log **nội dung hội thoại**.
- Nếu dùng analytics cho marketing, chỉ nên gửi **metadata event**, không gửi text chat.
- Tài liệu yêu cầu tuân thủ **Google Play Data Safety** và có **Privacy Policy**.
- Thông điệp quảng cáo nên phân biệt rõ **free** và **premium**, vì trải nghiệm user phụ thuộc mạnh vào free-tier limit.

## 9. Các câu hỏi marketing cần chốt sớm

- Free-tier limit cuối cùng là **bao nhiêu tin nhắn mỗi ngày hoặc mỗi phiên**?
- Thông điệp chính của app là:
  - năng suất
  - giải trí
  - hay cá nhân hóa AI
- Kênh ưu tiên là:
  - paid acquisition
  - ASO
  - referral
  - lifecycle marketing
- Có cần chiến lược riêng cho các gói:
  - Weekly
  - Monthly
  - Lifetime

## 10. Bảng tóm tắt hành động

| Hạng mục | Ý nghĩa cho marketing/ads |
|---|---|
| Onboarding | Chèn native ad, đo completion, tối ưu first-run funnel |
| Free-tier limit | Tạo nhu cầu xem rewarded ads và upsell IAP |
| Paywall | Đẩy thông điệp premium, gói giá, và lợi ích rõ ràng |
| Share/Rate us | Khai thác organic growth và review acquisition |
| Analytics/Remote Config | Theo dõi và tối ưu campaign theo dữ liệu thực |

## 11. Kết luận ngắn

Phần marketing/advertising của SRS tập trung vào 3 trụ cột:

1. **Monetization bằng ads + IAP**
2. **Retention/growth bằng share, rate us, onboarding**
3. **Tối ưu bằng Remote Config + Analytics**

Nếu cần, tài liệu tiếp theo nên chốt thêm: **free-tier policy**, **định vị thương hiệu**, và **thông điệp quảng cáo chính**.
