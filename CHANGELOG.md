# Changelog

## [1.2.0] - 2026-12-22
### Added
- Hỗ trợ model **Gemini 3.5 Flash Lite** và **Gemini 3.5 Flash** trong AI Center.
- Giới hạn **10 lượt gọi/ngày** cho gói Free Built-in AI (`FREE_AI_DAILY_LIMIT`).
- Bộ tự động dọn file tạm (`temp/`, `uploads/`) cũ hơn 24 giờ và `LogEntry` cũ hơn 30 ngày.
- Ra mắt phiên bản Web (`https://app-create-repositories.vercel.app`) và trang tải Desktop (`https://app-create-repositories.vercel.app/download`).
- Đồng bộ phân loại repository (`Tất cả kho`, `Kho cá nhân`, `Kho tổ chức`) và tự động phát hiện Organization.

### Fixed
- Xóa hàng đợi (`Clear Queue`) chuyển sang soft-delete (`hiddenFromQueue`) để giữ nguyên dữ liệu trong Lịch sử.
- Sửa lọc cứng `githubUser` khiến Lịch sử trống khi đẩy repository vào Organization.
- Đồng bộ URL updater `latest.json` sang `Bulk-Repository-Creator/App-create-repo` (`v1.2.0`).

### Security
- Xóa toàn bộ API Key / OAuth Secret hardcode khỏi mã nguồn backend.
- Chỉ ghi `github_token` vào SQLite settings khi chạy bản Desktop đơn người dùng.
- Cấu hình cookie `HttpOnly` chuẩn cross-origin (`SameSite=None`, `Secure`) cho bản Web.

## [1.1.0] - 2026-07-18
- Bản phát hành Windows đầu tiên có Tauri auto-updater, đồng bộ GitHub, lịch sử và đa ngôn ngữ Việt/Anh.
