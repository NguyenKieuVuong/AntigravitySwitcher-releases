# AntigravitySwitcher

Ứng dụng desktop Windows (Wails v2 + Go + React/TypeScript) giúp quản lý đa tài khoản Google cho **Antigravity IDE**, theo dõi hạn mức quota theo thời gian thực và tự động chuyển đổi tài khoản (AutoSwitch) không gián đoạn khi chạm ngưỡng hoặc cạn quota.

[Bản phát hành (Releases)](https://github.com/NguyenKieuVuong/AntigravitySwitcher-releases/releases) · [Lịch sử thay đổi](CHANGELOG.md)

---

## Chọn đúng bản tải về (Windows x64)

Bản v0.4.6 giữ số liệu Codex kèm cảnh báo khi lỗi mạng, phân biệt PAYGO thiếu dữ liệu với 0%, giữ cảnh báo khi đồng bộ Unified, chỉ cho chuyển thủ công với PAYGO đã nhận diện và hiển thị chu kỳ Codex theo dữ liệu trả về. Bảng dưới áp dụng cho bộ cài v0.4.6. Khi tải từ [GitHub Releases](https://github.com/NguyenKieuVuong/AntigravitySwitcher-releases/releases), hãy dùng tệp và checksums.txt của cùng phiên bản đã công bố.

| Nhu cầu | Tệp tải về | Đặc điểm |
|---|---|---|
| **Cài đặt chuẩn (MSI Installer)** | `AntigravitySwitcher-setup-0.4.6.msi` | Cài vào `C:\Program Files\AntigravitySwitcher`, tự tạo shortcut trên **Start Menu** và **Desktop**, hỗ trợ cài đè nâng cấp tự động (`MajorUpgrade`) và gỡ cài đặt chuẩn trong Windows Settings. |
| **Chạy ngay không cần cài (Portable EXE)** | `AntigravitySwitcher-0.4.6-windows-x64.exe` | 1 tệp thực thi duy nhất đã nhúng sẵn giao diện, font Google Sans offline và icon; tải về nhấp đúp chạy ngay không cần quyền Administrator. |
| **Xác thực toàn vẹn tệp** | `checksums.txt` | Chứa mã băm SHA-256 chuẩn của cả bản `.msi` và bản `.exe`. |

---

## Kiểm tra SHA-256 trước khi chạy

Sau khi tải về từ [GitHub Releases công khai](https://github.com/NguyenKieuVuong/AntigravitySwitcher-releases/releases), đối chiếu mã băm với `checksums.txt` bằng PowerShell:

```powershell
Get-FileHash .\AntigravitySwitcher-setup-0.4.6.msi -Algorithm SHA256
Get-FileHash .\AntigravitySwitcher-0.4.6-windows-x64.exe -Algorithm SHA256
```

---

## Yêu cầu hệ thống & Lưu ý dữ liệu khi chuyển máy

- **Hệ điều hành:** Windows 10 / Windows 11 (64-bit).
- **Thành phần cần có:** **Microsoft Edge WebView2 Runtime** (mặc định có sẵn trên Windows 11 và Windows 10 cập nhật) và **Antigravity IDE**.
- **Bảo mật dữ liệu cục bộ:** Danh sách tài khoản và cấu hình được lưu tại `%LOCALAPPDATA%\AntigravitySwitcher` và mã hóa bằng **Windows DPAPI** (gắn liền với máy và user Windows hiện tại). Khi chạy trên máy khác, mở ứng dụng và đăng nhập OAuth hoặc import lại tài khoản thay vì copy thư mục dữ liệu cũ.

---

## Tính năng chính

- **Quản lý đa tài khoản linh hoạt:** Thêm tài khoản qua Google OAuth, quét phiên đăng nhập Chrome hoặc import từ cơ sở dữ liệu 9Router; bảo vệ token bằng Windows DPAPI.
- **Theo dõi Quota theo nhóm Model:** Hiển thị trực tiếp mức còn lại và bộ đếm ngược reset theo từng giây cho `Gemini Models` và `Claude and GPT models`, nhận diện chính xác trạng thái `LOCKED` (tài khoản Free bị khóa nhóm Pro/Ultra) và `WARNING`.
- **AutoSwitch 0-Delay & Tier Affinity:** Tự động đổi tài khoản theo mức ưu tiên gói (`ULTRA > PRO >= activeTier > FREE`), phát hiện lỗi cạn quota tức thì (kể cả `"AI Credit overages"`, `"quota will refresh"`, `"baseline quota"`), hỗ trợ **Standby Wait** (`WAITING`) chờ reset khi tất cả tài khoản tạm hết lượt.
- **Đồng bộ Antigravity IDE (`2.37.0+`):** Tự phát hiện `language_server` qua `hub_<port>.json`, cập nhật live `IDEVersion`, kiểm tra luồng hoạt động 5 phút trước khi reload để tránh ngắt ngang phiên làm việc.
- **Chạy nền System Tray & Đánh thức tức thì:** Thu nhỏ xuống khay hệ thống, tự phục hồi icon khi `explorer.exe` khởi động lại (`TaskbarCreated`), và tự bật lại cửa sổ đang chạy ẩn khi người dùng mở thêm lần nữa.
- **Tự động cập nhật trong ứng dụng (Auto-Updater):** Tự kiểm tra bản phát hành mới từ kho công khai `NguyenKieuVuong/AntigravitySwitcher-releases`, tải trực tiếp đúng bản MSI hoặc Portable EXE đang dùng, đối chiếu SHA-256 với `checksums.txt` và cài đặt/khởi động lại ngay trong app.

---

## Các bản cập nhật gần đây

- **[Version 0.4.6](https://github.com/NguyenKieuVuong/AntigravitySwitcher-releases/releases/tag/v0.4.6)** *(2026-12-24)* — AutoSwitch bỏ qua PAYGO đã nhận diện, kể cả khi dịch vụ dự phòng chỉ trả về FREE. Codex hiển thị đúng chu kỳ và cảnh báo khi đang dùng số liệu cũ.

- **[Version 0.4.3](CHANGELOG.md#version-043---2026-12-19-sửa-lỗi-autoswitch-đẩy-tài-khoản-workspace--gemini-teams-premium--nhận-diện-tier-workspacepayg)** *(2026-12-19)* — Sửa lỗi AutoSwitch tự đẩy tài khoản Workspace / Gemini Teams Premium khi chọn model trả phí, nhận diện ứng viên theo nhóm `ClaudeGPT` (`3p`) mở khóa, mở rộng `normalizeTier` cho gói Workspace/Teams/PAYG và bổ sung enrich license từ `businessaicode`.
- **[Version 0.4.2](CHANGELOG.md#version-042---2026-12-19-hỗ-trợ-antigravity-2420-gemini-helium-in-place-reload-autoswitch-an-toàn-hơn--codex-desktop-reload)** *(2026-12-19)* — Hỗ trợ Antigravity `2.42.0` (`Gemini Helium`), giữ cờ khóa/cảnh báo điều khoản từ `ineligibleTiers`, xếp hạng AutoSwitch Weekly an toàn + ưu tiên reset sớm + `ManualGrace` (`90s`), làm mới phiên tại chỗ (`GetAuthStatus` → `AuthLogout`), tùy chọn reload Codex Desktop êm mượt trên Windows, nút đổi hiển thị hạn mức `Còn lại / Đã dùng` và cập nhật 1 chạm.
- **[Version 0.4.1](CHANGELOG.md#version-041---2026-12-17-giao-diện-v4-mới-codex-switcher-proxydiagnostics--hỗ-trợ-antigravity-2411-unified-slot)** *(2026-12-17)* — Giao diện V4 mới (2 tab `Antigravity` | `Codex`), Codex multi-account switcher (DPAPI + PKCE OAuth), cấu hình Proxy & Diagnostics ẩn bí mật, và hỗ trợ chuẩn Antigravity `2.41.1` Unified Slot + Quota Fallback.
- **[Version 0.3.0](CHANGELOG.md#version-030---2026-12-16-tự-động-cập-nhật-trong-ứng-dụng-auto-updater--sửa-lỗi-chuyển-tài-khoản-antigravity-2x)** *(2026-12-16)* — Bổ sung trình tự động cập nhật trong app (tải & xác minh SHA-256 từ kho công khai `AntigravitySwitcher-releases`), sửa lỗi chuyển tài khoản Antigravity 2.x (Unified Slot + `ConfirmedEmail`), và tách kho phát hành Zero-Code công khai.
- **[Version 0.2.2](CHANGELOG.md#version-022---2026-12-16-đánh-thức-cửa-sổ-tức-thì-phục-hồi-system-tray--đóng-gói-phát-hành-2-bản-windows)** *(2026-12-16)* — Đánh thức cửa sổ tức thì qua Win32 Named Event IPC (`Local\`), phục hồi System Tray khi `explorer.exe` restart (`TaskbarCreated`), thêm cờ `--version` và quy trình phát hành 2 bản Windows x64 (`MSI` + `Portable EXE`) kèm `checksums.txt`.
- **[Version 0.2.1](CHANGELOG.md#version-021---2026-12-09-đồng-bộ-antigravity-2370-cập-nhật-nhóm-model--nhận-diện-lỗi-quota-mới)** *(2026-12-09)* — Đồng bộ Antigravity `2.37.0` qua `hub_<port>.json`, hiển thị `ModelsHint` động, đánh dấu `[LOCKED]` cho nhóm trả phí trên tài khoản Free, nhận diện thông báo hết quota mới và tích hợp Google Sans offline.

Xem đầy đủ ghi chú từng phiên bản tại [CHANGELOG.md](CHANGELOG.md).

---

## Cấu trúc dự án & Build / Phát hành từ mã nguồn

### Yêu cầu môi trường build

- **Go** `1.26+`
- **Node.js & npm** (build `frontend/`)
- **Wails CLI** `v2` (`go install github.com/wailsapp/wails/v2/cmd/wails@latest`)
- **WiX CLI** `v5` (`dotnet tool install --global wix --version 5.*`) để đóng gói `.msi`

### Quy trình nâng cấp & phát hành (Lane Release)

1. Thêm mục phiên bản mới `## [Version X.Y.Z] - YYYY-MM-DD: <tiêu đề>` (gồm `### Thay đổi` và `### Hướng dẫn cập nhật`) vào [CHANGELOG.md](CHANGELOG.md).
2. Đồng bộ version và chạy test:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\bump_version.ps1 -Version X.Y.Z
   ```
3. Build cả 2 bản (`MSI` + `Portable EXE`) và tạo `dist\checksums.txt`:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\build_windows.ps1
   ```
4. Chạy thử kiểm tra các cổng chặn trước khi đẩy:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\publish_release_github.ps1 -DryRun
   ```
5. Đẩy source lên repo Private (`NguyenKieuVuong/AntigravitySwitcher`) và công bố Zero-Code GitHub Release lên repo Public (`NguyenKieuVuong/AntigravitySwitcher-releases`):
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\publish_release_github.ps1
   ```
