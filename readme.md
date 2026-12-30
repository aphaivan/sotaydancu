# Hệ Thống Quản Lý Dân Cư — Ấp Hải Vân

Trang web nội bộ hỗ trợ **lãnh đạo Ấp Hải Vân** tra cứu, thống kê, cập nhật thông tin hộ gia đình và nhân khẩu nhanh chóng trên cả máy tính lẫn điện thoại. Dữ liệu được đồng bộ trực tiếp theo thời gian thực với **Google Sheets** thông qua **Google Apps Script**, không cần thuê máy chủ hay cài đặt phần mềm phức tạp.

---

## Tính năng chính

### 1. Tổng quan & Thống kê trực quan
- **6 chỉ số KPI nổi bật:** Tổng nhân khẩu, Còn ở địa phương, Vắng / Chuyển đi, Số hộ gia đình, Có BHYT và Đã khám sức khỏe (KSK).
- **Biểu đồ động (Chart.js):**
  - Phân bố nhân khẩu theo từng Tổ.
  - Cơ cấu nhóm tuổi (`0–17`, `18–35`, `36–59`, `60+`) kèm tỷ lệ phần trăm.
  - Tỷ lệ tham gia BHYT và Khám sức khỏe định kỳ.
- **Bảng tổng hợp theo Tổ:** Có thanh tiến độ trực quan và nút **In báo cáo** sẵn sàng in ấn.
- **Phân loại lọc nhanh (3 nhóm):**
  - *Quản lý hộ & Giới tính:* Hộ rõ, Hộ không rõ, Tổng Nam, Tổng Nữ.
  - *Tình trạng cư trú:* Còn ở, Vắng mặt, Bán nhà, Nước ngoài, Chết.
  - *Quản lý độ tuổi:* Dưới 16 tuổi, Từ 18–27 tuổi, Trên 60 tuổi, Trên 75 tuổi.

### 2. Danh sách dân cư (Hiển thị theo chủ hộ)
- Danh sách chính hiển thị gọn **1 dòng / 1 thẻ cho mỗi chủ hộ**, kèm số thành viên, số người còn ở, tỷ lệ BHYT/KSK, địa chỉ và trạng thái phân loại.
- **Bấm vào hộ hoặc nút `Xem cả hộ`** để mở hộp thoại xem đầy đủ tất cả thành viên trong hộ (đưa chủ hộ lên đầu, kèm tuổi, CCCD, SĐT, tình trạng cư trú, BHYT/KSK, ghi chú và nút *Xem / Sửa* từng người).
- **Tìm kiếm & lọc đa tiêu chí:** Tìm theo họ tên, CCCD, SĐT, chủ hộ, STT hộ, Tổ; lọc kết hợp theo Tổ, Giới tính, Tình trạng cư trú, BHYT, Phân loại và Độ tuổi.
- **Nhập / Xuất CSV:** Xuất danh sách nhân khẩu đã lọc ra file `.csv` (mở chuẩn tiếng Việt UTF-8 trên Excel) hoặc nhập dữ liệu hàng loạt từ CSV.

### 3. Quản lý theo hộ
- Tự động gom nhóm toàn bộ nhân khẩu theo **STT hộ** và **Họ và tên chủ hộ**.
- Hỗ trợ tìm kiếm nhanh cả theo **tên thành viên**, bấm trực tiếp vào thẻ hộ để xem chi tiết cả hộ và nút **+ Thêm thành viên** điền sẵn thông tin hộ.

### 4. Tương thích điện thoại & Giao diện tối giản
- Thiết kế bảng điều khiển hiện đại với thanh menu tối bên trái (tự thu gọn thành menu trượt trên điện thoại), ô tìm kiếm nhanh trên thanh tiêu đề, nền sáng dễ đọc.
- **Không yêu cầu tạo tài khoản cá nhân** — chỉ cần nhập **Mã PIN** dùng chung đúng 1 lần trên mỗi thiết bị.

---

## Kiến trúc hệ thống

| Thành phần | Công nghệ / Nền tảng | Vai trò |
| :--- | :--- | :--- |
| **Giao diện (Frontend)** | 1 file `index.html` duy nhất (HTML/CSS/JS thuần, Chart.js 4.4.1, phông *Be Vietnam Pro*) | Chạy trực tiếp trên GitHub Pages, tương thích máy tính và điện thoại. |
| **Kết nối (Backend API)** | Google Apps Script Web App (`Code.gs`) | Kiểm tra Mã PIN phía máy chủ Google, đọc/ghi dữ liệu an toàn bằng `LockService`. |
| **Cơ sở dữ liệu** | Google Sheets (`QUAN_LY_DAN_CU_AP_HAI_VAN`) | Lưu trữ tập trung 20 cột thông tin (A–T) tại tab `Danh sách chia hộ`. |

---

## Bảo mật dữ liệu

- Mã nguồn `index.html` công khai **không chứa dữ liệu dân cư thật** và **không chứa Mã PIN**.
- **Mã PIN** (`ACCESS_PIN`) được cấu hình riêng trong `Code.gs` phía máy chủ Google Apps Script.
- Khi chưa kết nối Google Sheets, ứng dụng tự chuyển sang **chế độ cục bộ** (lưu tạm trên trình duyệt `localStorage`) để xem trước hoặc thử nghiệm giao diện.

---

## Hướng dẫn triển khai nhanh

1. **Cấu hình Google Sheets & Apps Script:**
   - Mở file Google Sheet `QUAN_LY_DAN_CU_AP_HAI_VAN` (tab `Danh sách chia hộ`).
   - Vào **Tiện ích mở rộng → Apps Script**, dán mã `Code.gs` (có thể sao chép ngay trong tab **Cài đặt & Hướng dẫn** trên web).
   - Đặt Mã PIN tại dòng `const ACCESS_PIN = '...';`.
   - Bấm **Triển khai → Tùy chọn triển khai mới → Ứng dụng web** (Thực thi dưới quyền: **Tôi**, Quyền truy cập: **Bất kỳ ai**).
2. **Đưa lên GitHub Pages:**
   - Tải file `index.html` lên thư mục gốc (`/`) của repository GitHub.
   - Vào **Settings → Pages** → chọn Branch **main**, thư mục **/(root)** → **Save**.
3. **Sử dụng:**
   - Mở đường link GitHub Pages, bấm **Kết nối Sheet**, nhập **Mã PIN** để tải và đồng bộ dữ liệu chung của ấp.

---

## Cấu trúc thư mục

```text
├── index.html   # Toàn bộ giao diện & logic ứng dụng quản lý dân cư
└── README.md    # Tài liệu giới thiệu và hướng dẫn triển khai
```
