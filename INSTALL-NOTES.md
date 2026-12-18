# Hướng dẫn cài đặt (cinematic-video-master V2.4)

## Tóm tắt trạng thái phiên bản

- **V2.4 (2026-12-03)**: nâng cấp module chân dung Ultra-Realistic Portrait Engine V1.4 → V1.5 Emotional Realism Edition; bổ sung sáu khả năng về tính chân thực cảm xúc (động lực cảm xúc, cường độ cảm xúc, chuyển hướng chú ý, vòng đời cảm xúc, tính nhất quán chất da theo thời gian, kiểm tra tính đầy đủ prompt). V1.5 chưa đóng băng, đang chờ xác minh thực chiến.
- **V2.3 (2026-12-03)**: Life Documentary Engine V1.0 được đánh dấu đã qua xác minh thực chiến sơ bộ EXP-LIFE-006 (95/100 theo đánh giá chủ quan của người dùng), chưa đóng băng và không khẳng định mọi khả năng đã ổn định.
- **V2.3-dev**: thêm module chuyên môn thứ tư Life Documentary Engine V1.0.
- **V2.2**: nâng cấp module chân dung V1.3 → V1.4 Natural Performance Edition, tái cấu trúc cơ chế diễn xuất Level 1/2/3.
- **V2.1**: nâng cấp module chân dung V1.2 → V1.3 Efficiency Edition, đơn giản hóa xác nhận nhu cầu và workflow hằng ngày.
- **V2.0**: tinh giản cấu trúc, chỉ giữ ba module cốt lõi chân dung/phong cảnh/camera movement; loại bỏ Wedding Director Engine V1.0.
- **V1.5-dev**: thêm hệ thống thẩm mỹ chất da Cinematic Clean Skin với ba chế độ Clean Skin, Natural Skin và Luxury Beauty.
- **V1.4-dev**: thêm module thứ ba Cinematic Camera & Storyboard Engine V1.0.
- **V1.3-dev**: nâng cấp module phong cảnh Cinematic Landscape Engine V1.0 → V1.1 dựa trên kinh nghiệm EXP-001/EXP-002.
- **V1.2-dev**: thêm module thứ hai Cinematic Landscape Engine V1.0.
- **V1.1-dev**: bản nâng cấp thuần văn bản đầu tiên của thư mục phát triển độc lập.

Chi tiết lịch sử đầy đủ xem trong `CHANGELOG.md`. Các bản ghi thử nghiệm lịch sử và tài liệu gốc được giữ nguyên; không sửa hoặc ghi đè case đã lưu trữ.

## Nguồn và phạm vi

- Nguồn: https://github.com/masonmosen/muse-video-prompt-skill
- Tác giả gốc: Mason Mosen, giấy phép MIT.
- Thư mục này là bản phát triển độc lập; bản gốc được giữ nguyên tại repo upstream.
- Các nâng cấp chỉ sửa file Markdown thuần văn bản trong thư mục skill này; không sửa repo gốc, không cài script/dependency, không gọi API trả phí, không tiêu hạn mức tạo video và không gọi dịch vụ bên ngoài.

## Phương pháp cài đặt

- Đọc file văn bản gốc từ GitHub, rà soát thủ công rồi chép vào thư mục này.
- Không sao chép hoặc chạy script bên thứ ba chưa qua rà soát.
- Không cài dependency bổ sung.

## Nội dung đã loại bỏ

- `bin/extract_frames.py`: script bên thứ ba, không dùng; việc trích xuất frame được thực hiện thủ công.
- `references/dialogue.md`: chứa thiết lập giọng Đài Loan mặc định, không phù hợp với bản thích ứng này.
- `references/integration.md` và `references/cases/`: phụ thuộc skill/case library khác chưa được cài đặt, không ảnh hưởng đến skill này.

## Điểm thích ứng của bản này

- Giao tiếp với người dùng bằng tiếng Việt; prompt tạo video mặc định bằng tiếng Anh.
- Xóa thiết lập giọng Đài Loan mặc định; ngôn ngữ và giọng nhân vật do từng yêu cầu sáng tạo quyết định.
- Xóa hướng dẫn hạn chế khu vực đã lỗi thời, giữ lại nhắc nhở tương thích cần thiết.
- Xóa lệnh gọi script trong bước xác minh, thay bằng trích xuất frame thủ công.

## Kết luận rà soát

`SKILL.md`, `references/prompt-template.md`, `references/model-notes.md`, `references/consistency.md` và `references/stitch-workflow.md` là mô tả workflow thuần văn bản. Không phát hiện prompt độc hại, chỉ dẫn ẩn, truyền dữ liệu ra ngoài, đọc thông tin nhạy cảm hoặc gọi công cụ trái phép. Việc tạo video, nối continuation, ghép video và trích xuất frame đều được thực hiện bằng công cụ cục bộ hiện có sau khi người dùng xác nhận; bản thích ứng không yêu cầu thêm quyền mới.

## Nội dung được giữ lại

- Cấu trúc prompt sáu phần.
- Ngôn ngữ camera chuẩn điện ảnh.
- Lập kế hoạch video nhiều phân đoạn.
- Chiến lược giữ nhất quán nhân vật.
- Workflow kiểm tra và nghiệm thu chất lượng.
