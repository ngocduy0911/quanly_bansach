# 📚 Website Quản Lý Bán Sách

## Giới thiệu

Website Quản Lý Bán Sách là hệ thống hỗ trợ quản lý và kinh doanh sách trực tuyến. Hệ thống cho phép khách hàng tìm kiếm, xem thông tin sách và đặt mua sách. Đồng thời, quản trị viên có thể quản lý sách, danh mục, khách hàng và đơn hàng một cách hiệu quả.

## Mục tiêu dự án

* Xây dựng website bán sách trực tuyến.
* Hỗ trợ quản lý thông tin sách và danh mục sách.
* Quản lý khách hàng và đơn hàng.
* Tối ưu hóa quy trình bán hàng và theo dõi doanh thu.

## Chức năng chính

### Đối với khách hàng

* Đăng ký tài khoản.
* Đăng nhập/Đăng xuất.
* Xem danh sách sách.
* Tìm kiếm sách theo tên hoặc danh mục.
* Xem chi tiết sách.
* Thêm sách vào giỏ hàng.
* Đặt hàng trực tuyến.
* Xem lịch sử mua hàng.

### Đối với quản trị viên

* Quản lý sách (Thêm, sửa, xóa).
* Quản lý danh mục sách.
* Quản lý khách hàng.
* Quản lý đơn hàng.
* Thống kê doanh thu.
* Quản lý tài khoản người dùng.

## Công nghệ sử dụng

### Frontend

* HTML5
* CSS3
* JavaScript
* Bootstrap

### Backend

* PHP / Laravel

### Database

* MySQL

### Công cụ hỗ trợ

* XAMPP
* Visual Studio Code
* Git & GitHub

## Cấu trúc hệ thống

```text
Website Quan Ly Ban Sach
│
├── app/
├── public/
├── resources/
├── routes/
├── database/
├── storage/
└── README.md
```

## Giao diện hệ thống

### Trang chủ

Hiển thị danh sách sách nổi bật và các danh mục sách.

![Trang chủ](images/home.png)

### Danh sách sách

Hiển thị toàn bộ sách có trong hệ thống.

![Danh sách sách](images/books.png)

### Chi tiết sách

Hiển thị thông tin chi tiết của từng cuốn sách.

![Chi tiết sách](images/detail.png)

### Giỏ hàng

Cho phép khách hàng quản lý sản phẩm trước khi đặt hàng.

![Giỏ hàng](images/cart.png)

### Trang quản trị

Quản lý sách, đơn hàng và khách hàng.

![Trang quản trị](images/admin.png)

## Cài đặt và chạy dự án

### Clone dự án

```bash
git clone https://github.com/your-username/book-store-management.git
```

### Cài đặt thư viện

```bash
composer install
npm install
```

### Cấu hình môi trường

```bash
cp .env.example .env
```

Cập nhật thông tin kết nối cơ sở dữ liệu trong file `.env`.

### Tạo khóa ứng dụng

```bash
php artisan key:generate
```

### Chạy migration

```bash
php artisan migrate
```

### Khởi động dự án

```bash
php artisan serve
```

Truy cập:

```text
http://127.0.0.1:8000
```

## Kết quả đạt được

* Xây dựng thành công website bán sách trực tuyến.
* Quản lý sách và đơn hàng hiệu quả.
* Giao diện thân thiện, dễ sử dụng.
* Hỗ trợ khách hàng đặt hàng nhanh chóng.

## Hướng phát triển

* Tích hợp thanh toán trực tuyến.
* Tích hợp đánh giá và bình luận sách.
* Gửi email xác nhận đơn hàng.
* Xây dựng ứng dụng di động.

## Thành viên thực hiện

* Nguyễn Văn A
* Trần Văn B
* Lê Văn C

## Giấy phép

Dự án được thực hiện phục vụ mục đích học tập và nghiên cứu.
