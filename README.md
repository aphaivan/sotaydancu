# Quản Lý Dân Cư — Ấp Hải Vân (Google Sheets + GitHub Pages)

Gói triển khai gồm:
- `index.html`: Ứng dụng web tĩnh (không chứa dữ liệu thật, không chứa mật khẩu).
- `Code.gs`: Mã Google Apps Script gắn vào Google Sheet **QUAN_LY_DAN_CU_AP_HAI_VAN** (tab `Danh sách chia hộ`, 20 cột A–T).

## Bước 1: Triển khai Google Apps Script
1. Mở Google Sheet **QUAN_LY_DAN_CU_AP_HAI_VAN**.
2. Vào **Tiện ích mở rộng (Extensions) → Apps Script**.
3. Dán nội dung file `Code.gs` vào trình soạn thảo. Nên đặt giá trị cho `API_KEY` để chặn truy cập trái phép.
4. Bấm **Triển khai (Deploy) → Tùy chọn triển khai mới (New deployment)** → chọn **Ứng dụng web (Web app)**.
5. Thực thi dưới dạng: **Tôi (Me)**. Quyền truy cập: **Bất kỳ ai (Anyone)**.
6. Bấm **Triển khai**, cấp quyền, rồi sao chép URL dạng `https://script.google.com/macros/s/.../exec`.

## Bước 2: Đưa lên GitHub Pages
1. Tạo repository mới trên GitHub.
2. Tải file `index.html` lên thư mục gốc (`/`).
3. Vào **Settings → Pages → Build and deployment → Branch: `main` / `/(root)` → Save**.
4. Mở địa chỉ GitHub Pages vừa tạo → bấm nút **Kết nối Sheet** → dán URL Apps Script và `API_KEY` (nếu có).
