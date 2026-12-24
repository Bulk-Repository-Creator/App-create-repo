# Bulk Repository Creator — Releases & Auto-Update

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.2.2-green.svg)](https://github.com/Bulk-Repository-Creator/App-create-repo/releases/latest)

Kho lưu trữ **metadata phát hành và manifest tự động cập nhật (Tauri Updater)** cho **[Bulk Repository Creator](https://github.com/Bulk-Repository-Creator/App_create_repositories)** — ứng dụng giúp chọn nhiều thư mục dự án, tự động tạo repository GitHub, sinh mô tả/README bằng AI và đẩy commit hàng loạt.

> **Lưu ý:** Repo này chỉ chứa thông tin phát hành (`latest.json`, `VERSION`, `checksums.txt`, `release-notes.md`). Mã nguồn đầy đủ nằm tại [Bulk-Repository-Creator/App_create_repositories](https://github.com/Bulk-Repository-Creator/App_create_repositories).

---

## Liên kết nhanh

| Mục | Đường dẫn |
| --- | --- |
| **Trang tải Desktop (Windows)** | https://app-create-repositories.vercel.app/download |
| **Phiên bản Web** | https://app-create-repositories.vercel.app |
| **GitHub Releases (Tải trực tiếp)** | https://github.com/Bulk-Repository-Creator/App-create-repo/releases |
| **Mã nguồn chính** | https://github.com/Bulk-Repository-Creator/App_create_repositories |

---

## Phiên bản hiện tại

| Thuộc tính | Giá trị |
| --- | --- |
| **Version** | `1.2.2` |
| **Ngày phát hành** | `2026-12-22` |
| **Nền tảng** | Windows 10 / 11 (`x86_64`) |
| **Tệp cài đặt** | `Bulk Repository Creator_1.2.2_x64-setup.exe`, `.msi`, `.nsis.zip`, `Portable.exe` |

Xem chi tiết tại [CHANGELOG.md](CHANGELOG.md) và [releases/latest/release-notes.md](releases/latest/release-notes.md).

---

## Tauri Auto-Updater Manifest

Ứng dụng Desktop tự động kiểm tra cập nhật tại:

```text
https://raw.githubusercontent.com/Bulk-Repository-Creator/App-create-repo/main/releases/latest/latest.json
```

Mọi bản phát hành đều đi kèm chữ ký số (`.sig`) và mã kiểm tra SHA-256 trong `checksums.txt`.
