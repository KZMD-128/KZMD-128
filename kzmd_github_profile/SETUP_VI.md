# Hướng dẫn cài GitHub Profile Dashboard KZMD-128

## 1. Đưa các file vào repository profile

1. Tạo một repository **Public** có tên chính xác là `KZMD-128` (trùng username GitHub).
2. Giải nén gói này và tải toàn bộ nội dung bên trong lên repository, giữ nguyên cấu trúc:
   - `README.md`
   - `assets/kzmd-logo.svg`
   - `.github/workflows/waka-readme-stats.yml`
3. Commit các file lên nhánh mặc định (`main`).
4. Mở trang profile để kiểm tra README đã hiển thị.

GitHub chỉ hiển thị Profile README khi repository là Public, tên repository trùng username và có `README.md` ở thư mục gốc.

## 2. WakaTime (tùy chọn)

Nếu chưa dùng WakaTime, bạn có thể bỏ qua phần này. Phần README vẫn hoạt động; chỉ khu vực WakaTime chưa có số liệu.

1. Tạo tài khoản WakaTime và cài plugin WakaTime cho editor/IDE bạn sử dụng.
2. Bắt đầu ghi nhận thời gian lập trình.
3. Tạo **WakaTime OAuth Access Token** tại https://wakatime.com/oauth.
4. Trong repository `KZMD-128`, mở **Settings → Secrets and variables → Actions → New repository secret**.
5. Tạo secret tên `WAKATIME_API_KEY` và dán OAuth access token vào phần Value.
6. Vào **Actions → Update WakaTime metrics → Run workflow** để chạy lần đầu. Các lần sau workflow chạy theo lịch. Workflow dùng `GITHUB_TOKEN` mặc định của GitHub để cập nhật README; phần thống kê commit được tắt để giữ card gọn.

Không đưa OAuth token vào README, source code công khai hoặc gửi token qua chat.

**Lưu ý xác thực:** Từ ngày 1/11/2026, action `waka-readme-stats` yêu cầu WakaTime OAuth access token cho tích hợp này. Không dùng API key thông thường dành cho plugin editor. Dù tên secret vẫn là `WAKATIME_API_KEY`, giá trị cần lưu là OAuth access token.

Tài liệu action: https://github.com/anmol098/waka-readme-stats

## 3. Tùy chỉnh liên kết

- GitHub và LinkedIn đã được điền theo liên kết công khai trên profile hiện tại.
- Nút Email đang được để dạng comment để tránh công khai nhầm địa chỉ. Nếu muốn dùng, sửa `YOUR_EMAIL` trong `README.md` rồi bỏ comment bao quanh dòng Email.
- Nếu muốn thay công nghệ đang hiển thị, chỉnh phần `TECHNOLOGY STACK` trong `README.md`.

## 4. Các widget và dữ liệu

- GitHub statistics và contribution chart được lấy qua các SVG service bên ngoài, không phải số liệu viết cứng trong README.
- GitHub trophies được truy xuất động theo username.
- WakaTime cần tài khoản, IDE plugin và GitHub Actions secrets mới hiển thị số liệu.
- Các dịch vụ tạo SVG là dịch vụ bên ngoài; nếu một dịch vụ tạm thời ngừng hoạt động, khu vực ảnh tương ứng có thể không tải được.
