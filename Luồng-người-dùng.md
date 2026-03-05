# User Flows

## 1. Đăng ký/Đăng nhập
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

## 2. Đặt đồ ăn
```mermaid
flowchart TD
A[User logs into the app] --> B[Open NewFeed / Search]
B --> C[Select restaurant or food post]
C --> D[View restaurant profile]
D --> E[Browse menu]
E --> F[Select food item]
F --> G[Add item to cart]
G --> H[Open cart]
H --> I[Review order]
I --> J[Confirm order]
J --> K[System sends order to seller]
K --> L[Seller accepts order]
L --> M[Order preparing]
M --> N[Order delivering]
N --> O[Order completed]
```
***
# Danh mục điều hướng
* [Project Overview](https://github.com/L01-10h37/Assignment/wiki/T%E1%BB%95ng-quan-d%E1%BB%B1-%C3%A1n)
* [Market Reserch](https://github.com/L01-10h37/Assignment/wiki/Nghi%C3%AAn-c%E1%BB%A9u-th%E1%BB%8B-tr%C6%B0%E1%BB%9Dng)
* [MVP Features](https://github.com/L01-10h37/Assignment/wiki/T%C3%ADnh-n%C4%83ng-MVP)
* [User Flows](https://github.com/L01-10h37/Assignment/wiki/Lu%E1%BB%93ng-ng%C6%B0%E1%BB%9Di-d%C3%B9ng)

***