# 1. Impact and Effort Matrix
<table>
<tr>
<td width="70%" valign="top">

<img width="100%" src="https://github.com/user-attachments/assets/58d5fb0f-779a-4b25-ae6e-d4e7e3207777" />

</td>

<td width="30%" valign="top">

## 1.1 MVP Features:

* [Đăng ký / Đăng nhập](#21-đăng-kýđăng-nhập)
* [Đánh giá cửa hàng / món ăn](#22-đánh-giá-cửa-hàngmón-ăn)
* [Tìm kiếm và phân loại](#23-tìm-kiếm-và-phân-loại)
* [Hồ sơ quán ăn](#24-hồ-sơ-quán-ăn)
* [Xếp hạng quán ăn](#25-xếp-hạng-quán-ăn)
* [NewFeed](#26-newfeed)
* [Đặt đồ ăn](#27-đặt-đồ-ăn)
* [Quản lý đơn hàng](#28-quản-lý-đơn-hàng)
## 1. Future Features:

* FoodMap
* Cổng thanh toán
</td>
</tr>
</table>

# 2. MVP Features

Minimum Viable Product (MVP) của hệ thống tập trung vào việc giải quyết các vấn đề chính mà sinh viên gặp phải khi tìm kiếm và đặt đồ ăn trong ký túc xá. Các tính năng được lựa chọn nhằm cung cấp giá trị cốt lõi cho người dùng trong khi vẫn giữ chi phí và độ phức tạp phát triển ở mức hợp lý.


## 2.1. Đăng ký/Đăng nhập
Hệ thống cho phép người dùng tạo tài khoản và đăng nhập bằng số điện thoại. Người dùng sẽ xác thực tài khoản thông qua mã OTP được gửi qua SMS.
Chức năng này giúp:
* Xác định danh tính người dùng
* Ngăn chặn spam hoặc đánh giá giả
* Lưu trữ lịch sử hoạt động của người dùng

_**Why MVP: Đăng ký và đăng nhập bằng số điện thoại đảm bảo mỗi đánh giá đều gắn với một tài khoản người dùng, và thông tin dùng để phục vụ cho chức năng đặt đồ ăn**_
## 2.2. Đánh giá cửa hàng/món ăn


Người dùng có thể đánh giá chất lượng của một cửa hàng sau khi trải nghiệm dịch vụ. Mỗi đánh giá có thể bao gồm:
* Số sao (rating từ 1 đến 5)
* Nội dung văn bản
* Ảnh hoặc video về món ăn
* Thời gian giao hàng thực tế

Đánh giá có thể được phản hồi từ cửa hàng và người dùng khác, có số phiếu đồng tình và không đồng tình như trên reddit 

_**Why MVP: Tính năng này tạo ra sự minh bạch về chất lượng quán ăn và giúp sinh viên tránh các cửa hàng có chất lượng kém.**_


## 2.3. Tìm kiếm và phân loại
Cho phép sinh viên tìm kiếm quán ăn theo:
* Tên quán
* Loại món ăn (cơm, bún, trà sữa…)
* Giá tiền
* Khu vực
* Rating

**_Why MVP: Giải quyết việc tìm kiếm đồ ăn trên các nhóm Facebook rất khó do hệ thống tìm kiếm không tối ưu. Tính năng này giúp sinh viên nhanh chóng tìm được quán ăn phù hợp._**

## 2.4. Hồ sơ quán ăn 
Mỗi quán ăn sẽ có một trang hồ sơ riêng hiển thị các thông tin quan trọng, cho phép người mua theo dõi như:
* Tên quán
* Hình ảnh quán và món ăn
* Menu và giá các món
* Khu vực hoặc vị trí
* Điểm đánh giá trung bình
* Các đánh giá từ người dùng

_**Why MVP: Hồ sơ quán hiển thị thông tin của quán, giúp người mua dễ dàng so sánh và lựa chọn quán ăn, theo dõi.**_
## 2.5. Xếp hạng quán ăn
Hệ thống sẽ hiển thị bảng xếp hạng các quán ăn dựa trên các tiêu chí như:
* Điểm đánh giá trung bình
* Số lượng đánh giá
* Mức độ phổ biến của quán
Ứng dụng có thể hiển thị các danh sách như:
* Top quán ăn được đánh giá cao nhất
* Quán ăn phổ biến trong tuần
* Quán ăn mới được nhiều người quan tâm

_**Why MVP: Xếp hạng giúp sinh viên nhanh chóng tìm được các quán ăn đáng tin cậy mà không cần đọc quá nhiều đánh giá.**_
## 2.6. NewFeed

Trang NewFeed hiển thị gợi ý món ăn/cửa hàng đang theo dõi hoặc phù hợp, các review nổi bật của người dùng, bài viết của người bán để quảng bá món ăn.

_**Why MVP: Tính năng này giúp tăng mức độ tương tác của người dùng.**_

## 2.7. Đặt đồ ăn

Ứng dụng cho phép sinh viên đặt món trực tiếp từ các quán ăn trong hệ thống và theo dõi trạng thái đơn hàng.

**_Why MVP: Giúp sinh viên tiết kiệm thời gian và thuận tiện hơn khi đặt đồ ăn._**
## 2.8. Quản lý đơn hàng

Tính năng quản lý đơn hàng cho phép các cửa hàng theo dõi và xử lý các đơn đặt món từ người mua thông qua ứng dụng.

_**Why MVP: Tính năng quản lý đơn hàng giúp cửa hàng dễ dàng xử lý các đơn đặt món từ sinh viên và đảm bảo quá trình giao nhận diễn ra minh bạch và hiệu quả. Điều này giúp giảm tình trạng nhận đơn nhưng giao trễ hoặc bỏ đơn, một vấn đề phổ biến trong các nhóm đặt đồ ăn trên mạng xã hội.**_

---

# 3. Navigation
* [Project Overview](https://github.com/L01-10h37/Assignment/wiki/T%E1%BB%95ng-quan-d%E1%BB%B1-%C3%A1n)
* [Market Research](https://github.com/L01-10h37/Assignment/wiki/Nghi%C3%AAn-c%E1%BB%A9u-th%E1%BB%8B-tr%C6%B0%E1%BB%9Dng)
* [Business Canvas](https://github.com/L01-10h37/Assignment/wiki/M%C3%B4-h%C3%ACnh-kinh-doanh)
* [User Flows](https://github.com/L01-10h37/Assignment/wiki/Lu%E1%BB%93ng-ng%C6%B0%E1%BB%9Di-d%C3%B9ng)

--- 
*Cập nhật lần cuối: 04/03/2026*
*Người thực hiện: Nguyễn Minh Tuấn*