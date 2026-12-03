# Automation Studio updates

Kho này dùng để phát hành các bản cập nhật của Automation Studio.

Người dùng cài ứng dụng lần đầu từ `Automation-Studio-Setup.zip` trong [bản phát hành mới nhất](https://github.com/quangmom05/automation-studio-updates/releases/latest). Sau khi cài, launcher tự kiểm tra `update.json` mỗi lần mở ứng dụng, tải bản mới qua HTTPS, xác minh chữ ký và SHA-256 rồi mở ứng dụng.

Các tệp trong mỗi bản phát hành:
- `Automation-Studio-Setup.zip`: bộ cài lần đầu.
- `Automation-Studio-<version>.exe`: ứng dụng.
- `update.json`: thông tin cập nhật có chữ ký.

Khóa ký riêng không được lưu trong kho này.
