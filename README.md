# Automation Studio

Ứng dụng Windows hỗ trợ đăng bài lên Fanpage và nhóm Facebook. Tác giả: **Nguyễn Huy Quảng**.

## Tải ứng dụng

### [⬇ TẢI BỘ CÀI WINDOWS (.zip) — BẢN MỚI NHẤT](https://github.com/quangmom05/automation-studio-updates/releases/latest/download/Automation-Studio-Setup.zip)

**Cài đặt trong 3 bước:**

1. Tải tệp ZIP ở liên kết trên và **giải nén**.
2. Mở thư mục vừa giải nén, nhấp đúp **`Install.cmd`**.
3. Mở **Automation Studio** từ biểu tượng trên Desktop hoặc trong Start Menu.

Nếu đã cài từ **trước phiên bản 2026.12.3.3**, hãy chạy bộ cài này một lần để nhận launcher mới. Sau đó ứng dụng sẽ kiểm tra bản cập nhật mỗi khi mở. Khi có thay đổi đối với chính launcher, bản cài đặt mới vẫn cần được chạy lại.

## Các tệp trong trang Releases

| Tệp | Dùng để làm gì? |
| --- | --- |
| **`Automation-Studio-Setup.zip`** | Bộ cài dành cho người dùng. Tải tệp này khi cài mới hoặc cập nhật launcher. |
| `Automation-Studio-<phiên bản>.exe` | Tệp ứng dụng do launcher dùng khi cập nhật tự động. |
| `update.json` | Thông tin phiên bản và chữ ký để launcher xác minh bản cập nhật. |

[**Xem phiên bản mới nhất và ghi chú thay đổi →**](https://github.com/quangmom05/automation-studio-updates/releases/latest)

Ứng dụng hiện chưa có chữ ký nhà phát hành Windows, nên Windows có thể hiện cảnh báo khi cài. Hãy kiểm tra tệp được tải từ đúng kho `quangmom05/automation-studio-updates`.

<details>
<summary>Thông tin kỹ thuật về cập nhật</summary>

Launcher tải bản mới qua HTTPS, xác minh chữ ký và SHA-256, rồi kiểm tra các tệp ứng dụng trước khi mở. Các bản phát hành được khóa bất biến trên GitHub. Khóa ký riêng không nằm trong kho này.

</details>
