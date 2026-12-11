# DPM Toolkit - bản phát hành

Extension Chrome / Edge hỗ trợ làm việc với form DPM: hiện Field Code, điền dữ liệu test, kiểm tra form trong Admin,
xuất / nhập cấu hình. Repo này chỉ chứa **các bản đóng gói** và `version.json` (extension đọc file này để báo khi có bản mới).

Tải bản mới nhất: [Releases](../../releases/latest), chọn `dpm-toolkit-chrome-<version>.zip` (dùng cho cả Chrome và Edge).

## Cài lần đầu

1. Tạo một thư mục **cố định** để giữ extension, ví dụ `C:\Tools\dpm-toolkit` (đừng để trong Downloads).
2. Giải nén file zip vào thư mục đó.
3. Mở `chrome://extensions` (Edge: `edge://extensions`), bật **Developer mode**.
4. Bấm **Load unpacked**, chọn thư mục ở bước 1.
5. Ghim icon DPM Toolkit lên thanh công cụ; bấm icon (hoặc Alt+Shift+D) để mở panel.

## Cập nhật khi có bản mới

Khi có bản mới, icon hiện chữ **NEW** và panel hiện thông báo kèm nút **Tải về**.

1. Tải file zip của bản mới.
2. Giải nén **đè vào đúng thư mục đã cài** (chọn ghi đè tất cả).
3. Trong panel bấm **Đã cập nhật - tải lại** (hoặc bấm nút tải lại của extension ở trang `chrome://extensions`).

Giữ nguyên thư mục thì cài đặt (Settings, bộ giá trị, phím tắt) được giữ lại. Nếu giải nén sang thư mục khác và
Load unpacked lại, trình duyệt coi đó là extension mới: cài đặt cũ không còn.

Edge có thể hỏi "Tắt extension ở chế độ developer" khi khởi động: chọn giữ lại.

## Kiểm tra file tải về

Mỗi bản có `SHA256SUMS.txt`. Trên Windows (PowerShell): `Get-FileHash .\dpm-toolkit-chrome-<version>.zip` và so với dòng tương ứng.

## Quyền riêng tư

Extension chỉ đọc `version.json` của repo này (một lần trong vài giờ, không kèm thông tin gì về người dùng); có thể tắt
trong Settings → Giới thiệu → "Báo khi có bản mới". Mọi thao tác khác chỉ diễn ra trên trang DPM bạn đang mở.
