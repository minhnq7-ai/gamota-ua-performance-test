# Audit bài làm v2 → thay đổi ở v3

Audit độc lập bản `dynasty-origins-ua-plan-v2.html` (bài test UA Performance — Gamota), thực hiện bởi phiên review thứ hai. Kết luận chung: **khung chiến lược và mô hình số của v2 đứng vững** — toàn bộ bảng allocation (installs × CPI = spend, ARPU × installs = revenue, blended ROAS 48.5%, blended CPI $4.05, tổng 70K pre-reg / 220K paid install / $892K media) được tính lại và **khớp 100%**. Các lỗi tìm thấy nằm ở scorecard, độ phủ so với đề, và một vài giả định lạc quan chưa có sensitivity.

## Lỗi phải sửa (đã sửa ở v3)

1. **Scorecard 1.5 tính sai weighted score ở 5/7 dòng.** Với trọng số 25/25/20/15/10/5:
   - Japan & Korea: 4.05 → **3.95**
   - Thailand: 3.70 → **3.73**
   - Singapore: 3.55 → **3.63**
   - Philippines: 3.20 → **3.30**
   - Indonesia: 3.05 → **3.20**
   Thứ hạng & phân tầng không đổi, nhưng đây là lỗi hội đồng dễ bấm máy kiểm tra nhất.

2. **ROAS accounting mập mờ.** Blended ROAS7 48.5% tính trên $892K media install, bỏ $70K pre-reg ra khỏi mẫu số mà không nói rõ. V3 thêm stress-test: tính cả pre-reg → đúng **45.0%** (vẫn chạm target), đồng thời chỉ ra doanh thu của ~35K install từ pre-reg chưa được cộng vào tử số → đệm thực tế dày hơn con số thể hiện.

3. **Pre-reg → install 50% là high-end không có sensitivity.** Benchmark ngành 20–50%. V3 chuyển thành khoảng 35–50% (25–35K install) + phương án bù nếu chỉ đạt 35% (~$30K tCPI tại SEA).

4. **Bar chart "Payer D7" vẽ width 5% cho giá trị 2.5%** — phóng đại thị giác. Sửa còn 3%.

## Thiếu so với đề (đã bổ sung ở v3)

5. **"Mỗi kênh bao nhiêu tiền, vì sao"** — v2 chỉ có % install theo kênh, chưa có CPI & $ theo kênh. V3 thêm 2 cột: Google AC $300K ($3.90) · Meta $222K ($3.60) · TikTok $115K ($2.90) · DSP $109K ($4.50) · ASA $146K ($8.30) — tổng khớp $892K / CPI blend $4.05.

6. **OS split chưa quy ra tiền.** V3: iOS ~59K paid install · CPI ~$5.6 → ~$330K (37% media); Android ~161K · ~$3.5 → ~$562K (63%).

7. **Loại chiến dịch chưa có KPI + ngân sách** (đề yêu cầu tường minh). V3 gắn vào từng card: Pre-reg $70K (CPR $0.4–2.5) · tCPI ~$490K/55% (CPI ≤ target, D1 ≥ 40%) · Value ~$294K/33% (ROAS7 ≥ 45%/market) · Retargeting ~$108K/12% (install→payer CVR +20–30%).

8. **Đề cho phép pacing "tuần (hoặc ngày)"** — v2 dừng ở tuần. V3 thêm mục 3.6: pacing ngày D1–D7 của Week 1 (40/25/20/15/13/12/10K = 135K) + logic D1 spike từ pre-reg push & featuring.

9. **Thiếu bước validate trước khi cam kết tiền lớn.** Lần đầu go-international mà đổ thẳng JP/KR theo benchmark là rủi ro. V3 thêm **Phase −1: tech-launch Philippines (T-12→T-8, ~$15K)** với gate D1 ≥ 35–40% trước khi bấm pre-reg JP/KR — chuẩn ngành soft-launch.

10. **NRU theo tuần chưa tường minh** (đề hỏi "đẩy NRU"). V3 thêm ≈NRU vào từng tuần (122K/68K/50K/32K ≈ 272K, khớp giả định register rate 90%).

11. **Đề gợi ý demo "VD, banner"** — v2 có 2 video-frame 9:16 + 1 1:1, chưa có banner ngang đúng nghĩa. V3 thêm concept ④: static banner 1200×628 "Ban 1 · Pick 5" cho Meta feed/GDN.

12. **Mapping bài ↔ đề mục** — thêm badge "Đề mục 1/2/3" ở đầu mỗi phần để hội đồng chấm dò được ngay bài trả lời đủ đề.

## Fact-check (web, 07/2026)

- 三國志·戦略版 vượt **$1B doanh thu** (Alibaba/Lingxi) — xác nhận ([36Kr Japan](https://36kr.jp/127536/), [Sensor Tower JP](https://app.sensortower.com/overview/1524742294?country=JP)).
- 三國志王戰 (BBGame) positioning anti-P2W là **thật, nguyên văn trên official site**: 「不開荒，不鎖將，不重置」([3kingswar.bbgame.com.tw](https://3kingswar.bbgame.com.tw/), [4Gamers](https://www.4gamers.com.tw/news/detail/74662/3kings-war-slg-game-pre-registration-bb-game)) → luận điểm "wedge phải là Ban-Pick" đứng vững.
- JP/SG là 2 market CPI premium nhất APAC; strategy CPI toàn cầu iOS ~$5.5 / Android ~$4 ([Business of Apps](https://www.businessofapps.com/ads/cpi/research/cost-per-install/), [Mapendo](https://mapendo.co/blog/mobile-games-cpi-2025)) → JP $8–12 cho mid-core card/strategy là hợp lý ở mức thận trọng.
- Pre-reg→install: store CVR trung bình ~25–27%, reward tăng mạnh CVR ([AppTweak](https://www.apptweak.com/en/aso-blog/average-app-conversion-rate-per-category), [Business of Apps](https://www.businessofapps.com/data/mobile-game-conversion-rates/)) → 50% là high-end, đã chuyển thành range + sensitivity.

## Đã kiểm tra và giữ nguyên

- Toàn bộ toán bảng allocation 3.1, ví dụ chuỗi metric Thái Lan (2.1), tổng pre-reg/installs/budget, blended ROAS/CPI: **đúng**.
- Cấu trúc 4 phần + phụ lục, 4 quyết định gốc, tier hoá thị trường, logic cap PH bằng payback, thesis hybrid creative: **giữ nguyên** — đây là phần mạnh nhất của bài.
