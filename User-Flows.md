# 1. Đăng ký/Đăng nhập
```mermaid
flowchart TD
A[Người dùng mở ứng dụng] --> B[Màn hình Đăng nhập / Đăng ký]
B --> C[Nhập số điện thoại]
C --> D[Hệ thống gửi OTP qua SMS]
D --> E[Người dùng nhập OTP]
E --> F{OTP hợp lệ?}
F -->|Có| G[Xác thực thành công]
G --> H[Chuyển đến trang Home / NewFeed]
F -->|Không| I[Hiển thị lỗi]
I --> E
F -->|OTP hết hạn| J[Yêu cầu OTP mới]
J --> D
```
# 2. Xem NewFeed
```mermaid
flowchart TD
A[Người dùng đăng nhập] --> B[Mở trang NewFeed]
B --> C[Hệ thống hiển thị bài đăng]
C --> D[Xem bài đăng của quán]
D --> E[Xem hình ảnh món ăn]
E --> F[Chọn xem chi tiết]
F --> G[Chuyển đến hồ sơ quán hoặc món ăn]
```
# 3. Tìm kiếm và phân loại quán ăn
```mermaid
flowchart TD
A[Người dùng mở ứng dụng] --> B[Chọn chức năng Search]
B --> C[Nhập từ khóa]
C --> D[Hệ thống hiển thị danh sách quán]
D --> E[Áp dụng bộ lọc]
E --> F[Lọc theo giá]
E --> G[Lọc theo loại món]
E --> H[Lọc theo rating]
F --> I[Chọn quán]
G --> I
H --> I
I --> J[Xem hồ sơ quán]
```
#4. Xem hồ sơ quán ăn
```mermaid
flowchart TD
A[Người dùng chọn một quán] --> B[Mở trang hồ sơ quán]
B --> C[Xem thông tin quán]
C --> D[Xem hình ảnh]
D --> E[Xem menu]
E --> F[Xem đánh giá]
F --> G[Chọn đặt món]
```
# 5. Xem bảng xếp hạng quán ăn
```mermaid
flowchart TD
A[Người dùng mở mục Ranking] --> B[Hệ thống hiển thị bảng xếp hạng]
B --> C[Top quán ăn rating cao]
B --> D[Quán phổ biến trong tuần]
B --> E[Quán mới nổi]
C --> F[Chọn quán]
D --> F
E --> F
F --> G[Xem hồ sơ quán]
```
# 6. Đặt đồ ăn
```mermaid
flowchart TD
A[Người dùng đăng nhập] --> B[Mở NewFeed / Search]
B --> C[Chọn quán ăn hoặc bài đăng]
C --> D[Xem hồ sơ quán]
D --> E[Xem menu]
E --> F[Chọn món ăn]
F --> G[Thêm vào giỏ hàng]
G --> H[Mở giỏ hàng]
H --> I[Kiểm tra đơn hàng]
I --> J[Xác nhận đặt món]
J --> K[Hệ thống gửi đơn đến người bán]
K --> L[Người bán xác nhận đơn]
L --> M[Đang chuẩn bị]
M --> N[Đang giao]
N --> O[Hoàn thành đơn hàng]
```
# 7. Viết đánh giá quán ăn
```mermaid
flowchart TD
A[Người dùng mở trang quán] --> B[Chọn Write Review]
B --> C[Chọn số sao]
C --> D[Viết nội dung đánh giá]
D --> E[Tải lên ảnh hoặc video]
E --> F[Nhập thời gian giao hàng]
F --> G[Gửi đánh giá]
G --> H[Hệ thống đăng review]
H --> I[Review hiển thị trên hồ sơ quán và NewFeed]
```
# 8. Quản lý đơn hàng (Người bán)
```mermaid
flowchart TD
A[Người bán đăng nhập] --> B[Mở trang Order Management]
B --> C[Xem danh sách đơn]
C --> D[Chọn một đơn hàng]
D --> E{Xử lý đơn}
E --> F[Xác nhận đơn]
E --> G[Hủy đơn]
F --> H[Cập nhật trạng thái Preparing]
H --> I[Cập nhật trạng thái Delivering]
I --> J[Hoàn thành đơn]
J --> K[Người mua nhận được thông báo]
```
---

# 9. Danh mục điều hướng
* [Project Overview](https://github.com/L01-10h37/Assignment/wiki/T%E1%BB%95ng-quan-d%E1%BB%B1-%C3%A1n)
* [Market Research](https://github.com/L01-10h37/Assignment/wiki/Nghi%C3%AAn-c%E1%BB%A9u-th%E1%BB%8B-tr%C6%B0%E1%BB%9Dng)
* [Business Canvas](https://github.com/L01-10h37/Assignment/wiki/M%C3%B4-h%C3%ACnh-kinh-doanh)
* [MVP Features](https://github.com/L01-10h37/Assignment/wiki/T%C3%ADnh-n%C4%83ng-MVP)

---
*Cập nhật lần cuối: 05/03/2026*
*Người thực hiện: Nguyễn Phú Vinh*