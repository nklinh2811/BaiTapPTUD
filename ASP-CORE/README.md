# IMAGIX CINEMA – Website Bán Vé & Quản Lý Phim (ASP.NET Core MVC)

## 1. Giới thiệu & Mục tiêu
- **Sinh viên thực hiện:** Ngô Khánh Linh – MSSV: `31241027738`
- **Môn học:** Phát triển ứng dụng Thương mại điện tử (ASP.NET Core MVC)
- **Website trực tuyến:** [http://uehptudw31241027738.somee.com](http://uehptudw31241027738.somee.com)
- **Mục tiêu:** Xây dựng hệ thống thương mại điện tử bán vé xem phim trực tuyến theo phong cách giao diện Dark Cinema hiện đại, hỗ trợ quản trị danh mục phim/thể loại, giỏ hàng bằng Session, đặt hàng trực tuyến và gửi email xác nhận tự động.

## 2. Công nghệ sử dụng
- **Backend:** ASP.NET Core 10.0 MVC, Entity Framework Core, ASP.NET Core Identity
- **Database:** Microsoft SQL Server (triển khai trên Somee.com)
- **Frontend:** HTML5, CSS3 (Dark Cinema UI, CSS Grid Responsive), Bootstrap 5, Razor View
- **Tiện ích mở rộng:** Session State (`Newtonsoft.Json`), SMTP Gmail (`System.Net.Mail`)

## 3. Chức năng chính
- **Quản lý Phim & Thể loại (CRUD):** Thêm, xem chi tiết, sửa, xóa phim và thể loại; hỗ trợ upload và lưu trữ hình ảnh poster vào `wwwroot/images`.
- **Giỏ hàng (Shopping Cart):** Thêm vé phim vào giỏ, tính tổng số lượng/thành tiền theo thời gian thực qua `Session` và hiển thị tóm tắt trên thanh điều hướng.
- **Đặt hàng & Thanh toán (Checkout):** Lưu thông tin hóa đơn (`HoaDon`, `ChiTietHoaDon`) và thông tin giao nhận (`ShippingDetail`) xuống SQL Server, đồng thời gửi email xác nhận đơn hàng tới khách hàng qua Gmail SMTP.
- **Giao diện Responsive:** Tương thích tốt trên cả màn hình máy tính và thiết bị di động.

## 4. Cấu trúc thư mục
```text
ASP-CORE/
├── README.md
├── SourceCode/          # Mã nguồn dự án ASP.NET Core MVC
│   ├── Controllers/     # MoviesController, GenresController, HomeController
│   ├── Data/            # ApplicationDbContext & Migrations
│   ├── Extension/       # SessionExtensions, EmailServiceNew
│   ├── Models/          # Movie, Genre, HoaDon, ChiTietHoaDon, ShippingDetail
│   ├── Views/           # Giao diện Razor Views (Dark Cinema UI)
│   ├── wwwroot/         # Tài nguyên tĩnh (CSS, JS, images)
│   └── appsettings.example.json
├── Report/              # Báo cáo kết quả thực hiện (.docx)
└── images/              # Ảnh chụp màn hình minh chứng