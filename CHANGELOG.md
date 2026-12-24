# Changelog — AntigravitySwitcher

## [Version 0.4.6] - 2026-12-24: Giữ hạn mức Codex khi mất kết nối và phân biệt PAYGO

### Thay đổi

- Khi làm mới Codex gặp lỗi tạm thời, giữ hạn mức cùng thời điểm đo cũ và hiển thị cảnh báo. Tách yêu cầu đăng nhập lại khỏi lỗi mạng.
- Tuần tự hóa làm mới trên cùng tài khoản. Lưu số dư kể cả khi không có cửa sổ hạn mức. Hiển thị mã gói chi tiết khi rê chuột.
- Antigravity không suy ra 0% cho PAYGO chỉ vì có thời điểm đặt lại. Giữ bảo vệ chi phí khi giấy phép trả về thiếu dữ liệu.

- AutoSwitch bỏ qua PAYGO đã nhận diện cả khi kiểm tra lại trước khi chuyển và khi dịch vụ dự phòng chỉ trả về FREE. Tài khoản này vẫn chuyển thủ công được.
- Giữ cảnh báo xác minh Unified. Cải thiện nhận diện Teams Premium và hiển thị chu kỳ hạn mức Codex. Hộp cập nhật không còn hiển thị số phiên bản cũ trong lúc chờ dữ liệu.

### Hướng dẫn cập nhật

1. Tải AntigravitySwitcher-setup-0.4.6.msi hoặc AntigravitySwitcher-0.4.6-windows-x64.exe và đối chiếu SHA-256 bằng Get-FileHash với checksums.txt của v0.4.6. Hai gói Windows chưa ký số.
2. Thoát Switcher ở khay hệ thống trước khi nâng cấp MSI hoặc thay tệp portable.
3. Làm mới hạn mức trước khi bật AutoSwitch. Nếu chưa rõ cách tính phí, hãy loại tài khoản đó khỏi danh sách tự chuyển.

## [Version 0.4.5] - 2026-12-24: Bản thử nội bộ · Giữ cảnh báo Unified, bảo vệ chi phí PAYGO và hiển thị hạn mức Codex

### Thay đổi

- Giữ cảnh báo, trạng thái đình chỉ, yêu cầu xác minh và dữ liệu hạn mức khi đọc thông tin gói bổ sung. Bỏ qua yêu cầu xác minh có mã gói khác với cả gói hiện tại và gói trả phí.
- Tách PAYGO khỏi ENTERPRISE. AutoSwitch loại tài khoản đã nhận diện tính phí theo mức sử dụng cả khi chọn và khi kiểm tra lại ngay trước chuyển. Vẫn có thể chuyển thủ công.
- Codex hiển thị cảnh báo khi API báo bị giới hạn, kể cả khi phần trăm còn cao. Thẻ và chi tiết dùng thời lượng do API cung cấp, hỗ trợ cửa sổ đơn và chu kỳ tháng.
- Cập nhật phiên bản IDE dự phòng lên 2.43.1. Giữ nhận diện phiên bản thực tế từ dịch vụ IDE.
- Bao gồm phần nhận diện Teams Premium từ bản thử nội bộ 0.4.4.

### Hướng dẫn cập nhật

1. Đối chiếu SHA-256 của tệp đã chọn với `checksums.txt` cùng phiên bản bằng Get-FileHash trên PowerShell.
2. Thoát Switcher ở khay hệ thống rồi chạy `AntigravitySwitcher-setup-0.4.5.msi` để nâng cấp hoặc dùng `AntigravitySwitcher-0.4.5-windows-x64.exe` nếu đang chạy bản portable.
3. Làm mới hạn mức và kiểm tra nhãn PAYGO trước khi bật AutoSwitch. Khi chưa rõ loại tính phí, tắt tài khoản đó khỏi AutoSwitch.

## [Version 0.4.4] - 2026-12-20: Bản thử nội bộ · Nhận diện chính xác gói Gemini Teams Premium (`paidTier`) qua `loadCodeAssist`

### Thay đổi

- **Gắn header `X-Aicode-Account-Track: consumer` cho các yêu cầu `cloudcode-pa`:**
  - Cập nhật `doJSON` gửi kèm `X-Aicode-Account-Track: consumer` (đồng bộ hành vi với `language_server.exe`), giúp `v1internal:loadCodeAssist` trả về đầy đủ trường `paidTier` thay vì báo `GOOGLE_TOS_NOT_SUPPORTED_BY_CLIENT`.
- **Enrich `paidTier` best-effort cho tài khoản Workspace / Gemini Teams Premium:**
  - Trong `tryAicodeQuota`, khi cả `aicode.googleapis.com/v1alpha:fetchLicenses` và `businessaicode.googleapis.com/v1beta:fetchLicenses` trả về `FREE`/`UNKNOWN`, tự động gọi best-effort `daily-cloudcode-pa.googleapis.com/v1internal:loadCodeAssist` để đọc `paidTier` (`ws-gemini-teams-premium-tier` → `ENTERPRISE`, `g1-pro-tier` → `PRO`), giữ nguyên dữ liệu hạn mức tuần từ `aicode` và không ảnh hưởng tài khoản cá nhân hay tài khoản `FREE` thật.
  - Bảo toàn tier trả phí đã nhận từ `loadCodeAssist` khi rơi vào nhánh fallback `aicode`.
- **Kiểm thử tự động:** Bổ sung unit test xác minh header `X-Aicode-Account-Track: consumer` và luồng enrich `paidTier` (`ws-gemini-teams-premium-tier` → `ENTERPRISE`, `g1-pro-tier` → `PRO`).


## [Version 0.4.3] - 2026-12-19: Sửa lỗi AutoSwitch đẩy tài khoản Workspace / Gemini Teams Premium & nhận diện tier Workspace/PAYG

### Thay đổi

- **Không tự động đẩy tài khoản Workspace / FREE đang khỏe khi chọn model trả phí:**
  - Gỡ bỏ quy tắc chủ động failover khi `IsPaidOnlyModel(modelKey) && snap.Tier == TierFree` trong `EvaluateTelemetrySync` để tránh AutoSwitch tự đá tài khoản Workspace / Gemini Teams Premium (khi API consumer trả về `free-tier`) về tài khoản PRO sau khi hết `ManualGrace` (`90s`).
  - Các tình huống lỗi thực tế (`StatusBanned`, `StatusNeedVerify`, `StatusNeedsOAuth`, `StatusWarning`, `StatusExhausted`, quota `<= 2%`, pool `Locked`, hoặc lỗi `429` / `SUBSCRIPTION_REQUIRED` từ stream) vẫn được tự động chuyển đổi bình thường.
- **Nhận diện khả năng chạy model trả phí theo pool `ClaudeGPT` (`3p`) mở khóa:**
  - Thêm `accountSupportsPaidModels(tier, snap)` áp dụng ở cả bước lọc ứng viên và Stage 3 Preflight: ngoài tài khoản khác `FREE`, chấp nhận tài khoản có nhóm `ClaudeGPT` (`3p`) đang mở khóa (`!Locked && (Has5h || HasWeekly)`).
- **Mở rộng nhận diện gói Workspace / Teams / PAYG & enrich license:**
  - Cập nhật `normalizeTier` nhận diện đầy đủ mã tier Antigravity `2.42.0` (`ws-gemini-teams-premium-tier`, `ws-gemini-teams-standard-tier`, `ws-ai-ultra-business-tier`, `ge-workspace-*`, `gcp-ge-*`, `agy-business-paygo-tier`, `ws-paygo-*`, `starter`, `premium`, `plus`).
  - Bổ sung gọi best-effort `businessaicode.googleapis.com/v1beta:fetchLicenses` khi `/v1alpha:fetchLicenses` consumer trả về `FREE`/`UNKNOWN` (không làm lỗi quá trình đồng bộ nếu API trả `403` hoặc `{}`).
- **Kiểm thử tự động:** Bổ sung unit test cho `EvaluateTelemetrySync`, lọc ứng viên `3p` mở khóa, `normalizeTier` và enrich license `businessaicode`.

### Hướng dẫn cập nhật

1. **Tải đúng bản Windows x64 tại [GitHub Releases `v0.4.3`](https://github.com/NguyenKieuVuong/AntigravitySwitcher-releases/releases/tag/v0.4.3):**
   - **Bản cài đặt chuẩn (MSI):** `AntigravitySwitcher-setup-0.4.3.msi` — tự nâng cấp đè bản cũ và giữ nguyên lối tắt Start Menu & Desktop.
   - **Bản chạy ngay (Portable):** `AntigravitySwitcher-0.4.3-windows-x64.exe` — thay thế file `.exe` cũ và chạy trực tiếp.
2. **Kiểm tra SHA-256 trên PowerShell trước khi chạy:**
   ```powershell
   Get-FileHash .\AntigravitySwitcher-setup-0.4.3.msi -Algorithm SHA256
   Get-FileHash .\AntigravitySwitcher-0.4.3-windows-x64.exe -Algorithm SHA256
   ```
3. **Từ bản `v0.3.0` trở đi:** Có thể bấm nút **Cập nhật** ngay trong ứng dụng để tự tải, xác minh SHA-256 và cài đặt tự động.

---

## [Version 0.4.2] - 2026-12-19: Hỗ trợ Antigravity 2.42.0 (Gemini Helium), In-Place Reload, AutoSwitch an toàn hơn & Codex Desktop Reload

### Thay đổi

- **Tương thích Antigravity `2.42.0` (`Gemini Helium`) & bảo toàn trạng thái điều khoản:**
  - Bổ sung phân loại `Gemini Helium` vào nhóm `PoolGemini` (mở cho cả gói **FREE**), nâng `FallbackIDEVersion` lên `2.42.0` và cập nhật nhãn model mới (`Gemini Neon`, `Gemini Carbon`, `Gemini Hydrogen`, `Gemini Helium`, `Orchestrator`).
  - Phân tích `ineligibleTiers` từ `loadCodeAssist` để giữ nguyên cảnh báo/khóa điều khoản (`StatusBanned` / `StatusWarning`) ngay cả khi API vẫn trả về dữ liệu quota.
- **Cứng hóa xếp hạng AutoSwitch & bảo vệ Manual Switch:**
  - Khắc phục lỗi xếp hạng khi thiếu dữ liệu Weekly: tài khoản có đủ dữ liệu Weekly luôn đứng trước tài khoản thiếu Weekly; khi hòa `%` Weekly ưu tiên tài khoản có mốc `WeeklyReset` sớm hơn.
  - Bổ sung cửa sổ bảo vệ `ManualGrace` (`90s`) sau khi người dùng chuyển tài khoản thủ công để AutoSwitch không tự nhảy đè ngay lập tức (trừ lỗi cứng `Banned` / `NeedVerify` / `NeedsOAuth`).
- **Làm mới phiên tại chỗ (In-Place Reload), Identity Guard & dọn hub cũ:**
  - Thêm RPC `GetAuthStatus` và quy trình thử làm mới phiên tại chỗ (`GetAuthStatus` → `AuthLogout` → ghi lại credential → xác nhận) trước khi fallback sang `KillLS` + Double-Write.
  - Chặn ghi credential với email rỗng và tự dọn các tệp `hub_*.json` của PID đã thoát.
- **Tự động tải lại Codex Desktop êm mượt trên Windows (tùy chọn):**
  - Bổ sung tùy chọn `Tự động tải lại Codex Desktop` trong Cài đặt (mặc định tắt): phát hiện tiến trình `OpenAI.Codex_*` bằng Win32 thuần, đóng êm bằng `WM_CLOSE` và mở lại qua `shell:AppsFolder\<PFN>!App` không nháy cửa sổ đen sau khi đổi `~/.codex/auth.json`.
- **Tiện ích giao diện mới:**
  - Bổ sung nút chuyển chế độ hiển thị hạn mức **`Còn lại` / `Đã dùng`** trong Cài đặt (màu cảnh báo luôn tính theo mức còn lại).
  - Nâng cấp nút **Cập nhật** 1 chạm: tự cài đặt ngay khi tải xong và xác thực SHA-256 hợp lệ.

### Hướng dẫn cập nhật

1. **Tải đúng bản Windows x64 tại [GitHub Releases `v0.4.2`](https://github.com/NguyenKieuVuong/AntigravitySwitcher-releases/releases/tag/v0.4.2):**
   - **Bản cài đặt chuẩn (MSI):** `AntigravitySwitcher-setup-0.4.2.msi` — tự nâng cấp đè bản cũ và giữ nguyên lối tắt Start Menu & Desktop.
   - **Bản chạy ngay (Portable):** `AntigravitySwitcher-0.4.2-windows-x64.exe` — thay thế file `.exe` cũ và chạy trực tiếp.
2. **Kiểm tra SHA-256 trên PowerShell trước khi chạy:**
   ```powershell
   Get-FileHash .\AntigravitySwitcher-setup-0.4.2.msi -Algorithm SHA256
   Get-FileHash .\AntigravitySwitcher-0.4.2-windows-x64.exe -Algorithm SHA256
   ```
3. **Từ bản `v0.3.0` trở đi:** Có thể bấm nút **Cập nhật** ngay trong ứng dụng để tự tải, xác minh SHA-256 và cài đặt tự động.

---

## [Version 0.4.1] - 2026-12-17: Giao diện V4 mới, Codex Switcher, Proxy/Diagnostics & hỗ trợ Antigravity 2.41.1 Unified Slot

### Thay đổi

- **Giao diện V4 mới (Responsive Light/Dark/Warm & 2 Tab):**
  - Thiết kế lại lưới thẻ tài khoản, hộp thoại nhập/cài đặt và bố cục responsive hỗ trợ 3 giao diện (`Dark`, `Light`, `Warm`) cùng song ngữ Tiếng Việt / English.
  - Bổ sung 2 tab tách biệt **`[ Antigravity ] | [ Codex ]`**, cửa sổ cấu hình Proxy và xem log chẩn đoán an toàn (Diagnostics).
- **Hỗ trợ Codex Multi-Account Switcher (`internal/codex`):**
  - Lưu trữ nhiều tài khoản Codex trong kho mã hóa Windows DPAPI (`codex_accounts/`), chụp phiên hiện tại và chuyển đổi nguyên tử `~/.codex/auth.json` (giữ nguyên trường mở rộng, dọn API key cũ).
  - Hỗ trợ đăng nhập OpenAI PKCE OAuth (`localhost:1455`), tự động làm mới token và theo dõi quota 5h / tuần trực tiếp qua `chatgpt.com/backend-api/wham/usage`.
- **Hỗ trợ Antigravity `2.41.1` Unified Slot, Quota Fallback & Chống AutoSwitch nhầm:**
  - Sửa `reloader` và `SwitchAccount` để ghi chuẩn `"unified": true` vào `gemini:antigravity-unified` + `jetski-standalone-oauth-token-unified` và giữ nguyên `~/.gemini/antigravity-unified-session` thay vì làm đăng xuất IDE.
  - Bổ sung fallback `aicode.googleapis.com/v1alpha:fetchQuotaStatus` + `fetchLicenses` khi `loadCodeAssist` trả về `projectValidationError` hoặc `onboardUser` lỗi `400 INVALID_ARGUMENT`.
  - Gia cố `Pool.SyncAccount` và `EvaluateTelemetrySync`: giữ nguyên dữ liệu quota khỏe gần nhất khi gặp lỗi mạng/telemetry tạm thời, tránh kích hoạt AutoSwitch nhầm; thêm Single-Pool Cooldown Guard (`3m`).
- **Proxy, Diagnostics an toàn & Cải tiến Auto-Updater:**
  - Thêm bộ phân giải System/Env/Custom Proxy trên Windows (tự bypass loopback `internal/core/netx`) và lưu `ProxyURL` trong `prefs.json`.
  - Thêm bộ ghi log ring-buffer tự động ẩn JWT, OAuth token, API key và email (`internal/core/diag`).
  - Gia cố Auto-Updater trong app (`internal/core/updater`) kiểm tra & cài đặt bản cập nhật an toàn hơn.

### Hướng dẫn cập nhật

1. **Tải đúng bản Windows x64 tại [GitHub Releases `v0.4.1`](https://github.com/NguyenKieuVuong/AntigravitySwitcher-releases/releases/tag/v0.4.1):**
   - **Bản cài đặt chuẩn (MSI):** `AntigravitySwitcher-setup-0.4.1.msi` — tự nâng cấp đè bản cũ và giữ nguyên lối tắt Start Menu & Desktop.
   - **Bản chạy ngay (Portable):** `AntigravitySwitcher-0.4.1-windows-x64.exe` — thay thế file `.exe` cũ và chạy trực tiếp.
2. **Kiểm tra SHA-256 trên PowerShell trước khi chạy:**
   ```powershell
   Get-FileHash .\AntigravitySwitcher-setup-0.4.1.msi -Algorithm SHA256
   Get-FileHash .\AntigravitySwitcher-0.4.1-windows-x64.exe -Algorithm SHA256
   ```
3. **Từ bản `v0.3.0` trở đi:** Có thể bấm nút **Cập nhật** ngay trong ứng dụng để tự tải, xác minh SHA-256 và cài đặt tự động.

---

## [Version 0.3.0] - 2026-12-16: Tự động cập nhật trong ứng dụng (Auto-Updater) & sửa lỗi chuyển tài khoản Antigravity 2.x

### Thay đổi

- **Tự động cập nhật trong ứng dụng (In-App Auto-Updater):**
  - Tự động kiểm tra bản phát hành mới từ kho công khai `NguyenKieuVuong/AntigravitySwitcher-releases` sau khi mở app 3 giây và định kỳ mỗi 6 giờ (kèm nút kiểm tra thủ công).
  - Hiển thị nút cập nhật trên thanh tiêu đề (chấm trạng thái + số phiên bản mới) và banner nhắc nâng cấp (`UpdateModal` hỗ trợ Tiếng Việt / English và giao diện Dark / Light / Warm).
  - Tải 1 chạm có thanh tiến trình trực tiếp (`%`, MB), tự động chọn đúng định dạng đang dùng (**MSI Installer** hoặc **Portable EXE**), kiểm chứng SHA-256 đối chiếu với `checksums.txt` và hỗ trợ nút **Cài đặt & Khởi động lại** (`msiexec /i` cho bản MSI hoặc tự thay thế & mở lại an toàn cho bản Portable EXE).
- **Sửa lỗi chuyển tài khoản trên Antigravity Desktop 2.x (Unified Slot):**
  - Xóa sạch và đồng bộ cả slot Legacy lẫn Unified (`~/.gemini/antigravity-unified-session`, `jetski-standalone-oauth-token-unified`, Windows Credential Manager Unified targets), đọc `writer_id` từ cả 2 slot và ghi chuẩn chuỗi `lastLoginIsGcpTos`.
  - Dừng `language_server` với exit code `42` (`LanguageServerRestartExitCode`), xác nhận `ConfirmedEmail` sau khi respawn, fail-fast khi OAuth refresh token bị thu hồi (`unauthorized_client`) và đồng bộ `activeEmail` trực tiếp từ `GetUserStatus()`.
- **Tách kho phát hành Zero-Code công khai:** Kho mã nguồn giữ **Private** (`NguyenKieuVuong/AntigravitySwitcher`), toàn bộ bản cài đặt và lịch sử thay đổi phát hành công khai tại `NguyenKieuVuong/AntigravitySwitcher-releases`.

### Hướng dẫn cập nhật

1. **Tải đúng bản Windows x64 tại [GitHub Releases `v0.3.0`](https://github.com/NguyenKieuVuong/AntigravitySwitcher-releases/releases/tag/v0.3.0):**
   - **Bản cài đặt chuẩn (MSI):** `AntigravitySwitcher-setup-0.3.0.msi` — tự nâng cấp đè bản cũ và giữ nguyên lối tắt Start Menu & Desktop.
   - **Bản chạy ngay (Portable):** `AntigravitySwitcher-0.3.0-windows-x64.exe` — thay thế file `.exe` cũ và chạy trực tiếp.
2. **Kiểm tra SHA-256 trên PowerShell trước khi chạy:**
   ```powershell
   Get-FileHash .\AntigravitySwitcher-setup-0.3.0.msi -Algorithm SHA256
   Get-FileHash .\AntigravitySwitcher-0.3.0-windows-x64.exe -Algorithm SHA256
   ```
3. **Từ bản `v0.3.0` trở đi:** Ứng dụng hỗ trợ tự kiểm tra, tải và nâng cấp trực tiếp ngay trong cửa sổ **Cập nhật** mà không cần tải thủ công.

---

## [Version 0.2.2] - 2026-12-16: Đánh thức cửa sổ tức thì, phục hồi System Tray & đóng gói phát hành 2 bản Windows

### Thay đổi

- **Đánh thức cửa sổ tức thì (Second-Instance Wakeup):** Bổ sung cơ chế Win32 Named Event IPC (`Local\AntigravitySwitcher_Wakeup_Event`) kết hợp `AllowSetForegroundWindow(ASFW_ANY)` và fallback mutex `Local\`, giúp khi mở lại `AntigravitySwitcher.exe` lúc app đang chạy ẩn ở System Tray thì cửa sổ chính lập tức hiện và focus thay vì thoát im lặng.
- **Tự động phục hồi System Tray:** Xử lý sự kiện Windows `"TaskbarCreated"` trong `tray_windows.go` (`EnsureVisible()`), tự khôi phục biểu tượng khay hệ thống khi `explorer.exe` khởi động lại.
- **Đóng gói phát hành 2 bản Windows x64 & kiểm tra toàn vẹn:**
  - Thêm cờ `--version` / `-v` trong CLI và chuẩn hóa metadata PE (`wails.json`, `VERSION`, `internal/core/version`).
  - Phát hành đồng thời 2 bản: **Portable EXE** (`AntigravitySwitcher-0.2.2-windows-x64.exe`) chạy ngay và **MSI Installer** (`AntigravitySwitcher-setup-0.2.2.msi`) đóng gói bằng WiX v5 kèm `checksums.txt` (SHA-256).
- **Tổng hợp tính năng nền tảng có sẵn trong bản phát hành đầu tiên:**
  - Quản lý đa tài khoản Google cho Antigravity IDE (OAuth, scan Chrome / import DB 9Router), lưu trữ bảo mật cục bộ bằng Windows DPAPI.
  - Theo dõi quota theo thời gian thực cho 2 nhóm chính (`Gemini Models` và `Claude and GPT models`), đếm ngược thời gian reset và nhận diện chính xác trạng thái `LOCKED` / `WARNING`.
  - AutoSwitch failover 0-delay khi chạm ngưỡng/hết quota (bao gồm các thông báo `"AI Credit overages"`, `"quota will refresh"`, `"baseline quota"`), hỗ trợ **Tier Affinity** (`ULTRA > PRO >= activeTier > FREE`), **Standby Wait** (`WAITING`) và tiếp tục luồng hoạt động trong 5 phút.
  - Đồng bộ live `IDEVersion` và phát hiện `language_server` qua daemon `hub_<port>.json` của Antigravity `2.37.0`.
  - Giao diện React/TS nhúng font Google Sans offline và icon 3D tùy chỉnh.

### Hướng dẫn cập nhật

1. **Chọn bản phù hợp cho Windows x64:**
   - **Cài đặt chuẩn (khuyến nghị cho máy dùng lâu dài):** Tải `AntigravitySwitcher-setup-0.2.2.msi`, đối chiếu SHA-256 với `checksums.txt`, đóng AntigravitySwitcher nếu đang chạy rồi mở file `.msi` để cài vào `C:\Program Files\AntigravitySwitcher` (tự tạo shortcut Start Menu & Desktop và hỗ trợ cài đè nâng cấp tự động).
   - **Chạy ngay không cần cài (Portable):** Tải `AntigravitySwitcher-0.2.2-windows-x64.exe`, đối chiếu SHA-256 với `checksums.txt` rồi nhấp đúp để chạy trực tiếp.
2. **Kiểm tra SHA-256 trên PowerShell trước khi chạy:**
   ```powershell
   Get-FileHash .\AntigravitySwitcher-setup-0.2.2.msi -Algorithm SHA256
   Get-FileHash .\AntigravitySwitcher-0.2.2-windows-x64.exe -Algorithm SHA256
   ```
3. **Yêu cầu & dữ liệu khi sang máy mới:** Máy đích chạy Windows 10/11 64-bit có sẵn **WebView2 Runtime** và Antigravity IDE. Dữ liệu tài khoản lưu tại `%LOCALAPPDATA%\AntigravitySwitcher` được mã hóa bằng **Windows DPAPI** gắn theo máy/user Windows, nên sang máy khác cần đăng nhập OAuth hoặc import lại tài khoản.

---

## [Version 0.2.1] - 2026-12-09: Đồng bộ Antigravity 2.37.0, cập nhật nhóm model & nhận diện lỗi quota mới

### Thay đổi

- Cập nhật `FallbackIDEVersion = "2.37.0"` và đồng bộ `IDEVersion` trực tiếp theo runtime từ `hub_<port>.json` (`lsVersion`) khi IDE tự cập nhật nền.
- Phân tích mô tả động `Models within this group: ...` từ `retrieveUserQuotaSummary` vào `PoolSummary.ModelsHint` để hiển thị danh sách model trực tiếp trên thẻ tài khoản (`AccountCard.tsx`).
- Nhận diện nhóm bị khóa trên tài khoản `FREE` (`claude-opus-5-5-disabled`, `claude-sonnet-5-5-disabled`) để hiển thị `[LOCKED]` thay vì `--`, đồng thời mở rộng `IsPaidOnlyModel` cho các model trả phí (`Neon`, `Carbon`, `Argon`, `Orchestrator`, Claude/3p).
- Bổ sung nhận diện các thông báo cạn quota mới (`"AI Credit overages"`, `"quota will refresh"`, `"baseline quota"`) để AutoSwitch chuyển tài khoản tức thì.
- Hợp nhất taxonomy quota (`PoolGemini`, `PoolClaudeGPT`), tự làm sạch dữ liệu cache cũ (`SanitizeQuotaMatrix`), hỗ trợ Thread Continuation cửa sổ 5 phút, đếm ngược trực tiếp mỗi giây và tích hợp bộ font Google Sans offline cùng icon 3D mới.

### Hướng dẫn cập nhật

1. Đóng phiên bản `AntigravitySwitcher.exe` cũ nếu đang chạy trong System Tray.
2. Thay thế bằng file thực thi bản mới hoặc nâng cấp lên phiên bản `v0.2.2` trở lên theo hướng dẫn phát hành mới nhất.
