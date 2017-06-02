Welcome to the HuongdanThuchanh wiki!
# 1. Giới thiệu về project.

Nhóm thực hiện xây dựng một trang web thương mại điện tử chuyên buôn bán các loại điện thoại di động. Nhóm sẽ sử dụng Drupal để thực hiện project này.

Người dùng khi truy cập vào website có thể xem các mặt hàng, tìm kiếm mặt hàng theo tên. Mỗi người dùng sẽ có một tài khoản riêng (nếu chưa có thì có thể đăng ký). Các mặt hàng mà người dùng chọn đặt hàng sẽ được lưu lại theo mỗi account và chờ thanh toán. 

Ngoài ra quản trị viên sẽ có tài khoản riêng để quản lý sản phẩm và tài khoản người dùng. Chức năng quản lý sẽ bao gồm: tìm kiếm, thêm, xóa, sửa.


# 2. Prototype thiết kế giao diện

**Cửa hàng**
 
![Cửa Hàng](http://i.imgur.com/89SiMrY.png)

**Chọn hàng**
 
![Chọn Hàng](http://i.imgur.com/tICIcrm.png)

**Đặt hàng**

![Đặt Hàng](http://i.imgur.com/ppeGQRH.png)

**Thanh toán**

![Thanh Toán](http://i.imgur.com/wj1527B.png)
 
**Đăng ký**

![Đăng Ký](http://i.imgur.com/VKFWBT2.png)
 
**Đăng nhập**
 
![Đăng Nhập](http://i.imgur.com/iu4Ygfo.png)

**Thông tin tài khoản**

![Thông Tin tài khoản](http://i.imgur.com/evVKrla.png)


# 3.Sơ đồ use case và đặc tả hệ thống
 
![Use_Case_Diagram](http://i.imgur.com/Ns8dFSh.png)

## UC 01:	Đăng ký

* Mô tả:	Đăng ký tài khoản 

* Tác nhân:	Khách hàng

* Use case liên quan:	Đăng Nhập

* Tiền điều kiện:	Không có

* Dòng sự kiện chính:

1. Nhập id 

2. Nhập mật khẩu

3. Nhập lại mật khẩu

4. Nhập email

5. Bấm nút  ‘Đăng ký’


## UC 02	Đăng nhập

* Mô tả:	Đăng nhập tài khoản vào hệ thống .

* Tác nhân:	Khách hàng.

* Use case liên quan:	Đặt Hàng, Đăng Ký.

* Tiền điều kiện:	Đã có tài khoản

* Dòng sự kiện chính:

1.Nhập id .

2.Nhập mật khẩu.

3.Bấm nút ‘Đăng nhập’.

4.Kiểm tra tài khoản.

5.[Hợp lệ]Đăng nhập vào hệ thống.

6.Kiểm tra tình trạng thân thiết.


## UC 03	Đặt hàng

* Mô tả:	Cho khách hàng đặt hàng sản phẩm cần mua.

* Tác nhân:	Khách hàng.

* Use case liên quan:	Đặt hàng, thanh toán, đăng nhập.

* Tiền điều kiện:	Đã có tài khoản và đăng nhập.

* Dòng sự kiện chính:

1.Chọn một sản phẩm.

2.Đặt hàng.

3.Hệ thống đưa ra thông tin của đơn hàng trong đó có các thông tin ( tên sản phảm, mã sản phẩm,…).

4.Hoàn tất việc đặt hàng.



## UC 04:	Thanh Toán

* Mô tả:	Khách hàng điền thông tin cá nhân (số điện thoại, địa chỉ, họ tên) để giao hàng.

* Tác nhân:	Khách hàng

* Use case liên quan:	Đặt hàng, thanh toán, đăng nhập.

* Tiền điều kiện:	Đã chọn sản phẩm và nhấn “Đặt hàng” ở Use Case Đặt Hàng.

* Dòng sự kiện chính:

1.	Điền thông tin cả nhân.

2.	Khách hàng nhấn Thanh Toán.

## UC 05	Tìm kiếm

* Mô tả:	Cho khách hàng tìm kiếm sản phẩm cần mua.

* Tác nhân:	Khách hàng.

* Use case liên quan:	Không có.

* Tiền điều kiện:	Không có.

* Dòng sự kiện chính:

1. Khách hàng điền tên sản phẩm.

2. Khách hàng bấm nút Tìm kiếm.



## UC 06	Hủy đơn hàng

* Mô tả:	Nhân viên bán hàng hủy đơn hàng nếu không phù hợp

* Tác nhân:	Nhân viên bán hàng

* Use case liên quan:	Hủy đơn hàng

* Tiền điều kiện:	Có đơn hàng trong hệ thống

* Dòng sự kiện chính:

1.Nhập mã đơn hàng hàng cần hủy

2.Hệ thống hiển thị đơn hàng ( mã đơn hàng, tên khách hàng, địa chỉ…)

3.Bấm nút ‘Hủy’

4.Hủy hoàn tất hóa đơn


## CRUD UC 07: Quản lý sản phâm <<crud>>

1.Quan lý chọn

•	Tạo: bước 1a

•	Truy xuất: bước 1b

•	Cập nhật: bước 1c

•	Xóa : bước 1d

Bước 1a: Tạo

•	1a.1 Tạo sản phẩm

Bước 1b: Truy xuất

•	1b.1 Quản lý truy xuất dữ liệu theo: tên, mã sản phẩm

•	1b.2 Hệ thông hiện thị danh sách theo yêu cầu

Bước 1c: Cập nhật

•	1c.1 bao gồm bước 1b truy xuất

•	1c.2 người dùng cung cấp giá trị mới để cập nhật

Bước 1d: Xóa

•	1d.1 người dùng xác đinh/ lựa chọn thông tin sản phẩm cần xóa

## CRUD UC 08: Quản lý Khách hàng <<crud>>

1.Quan lý chọn

•	Tạo: bước 1a

•	Truy xuất: bước 1b

•	Cập nhật: bước 1c

•	Xóa : bước 1d

Bước 1a: Tạo

•	1a.1 Tạo tài khoản mới

Bước 1b: Truy xuất

•	1b.1 Quản lý truy xuất dữ liệu theo: tên, mã khách hàng

•	1b.2 Hệ thông hiện thị danh sách theo yêu cầu

Bước 1c: Cập nhật

•	1c.1 bao gồm bước 1b truy xuất

•	1c.2 người dùng cung cấp giá trị mới để cập nhật

Bước 1d: Xóa

•	1d.1 người dùng xác đinh/ lựa chọn thông tin khách hàng cần xóa

# 4. Các chức năng của trang web.
Về kỹ thuật nhóm sẽ sử dụng CMS Drupal version 7 để thực hiện.

### Khách hàng

* Đăng ký
* Đăng nhập
* Tìm kiếm sản phẩm theo nhiều hình thức(giá tiền, loại sản phẩm, sản phẩm mới, sản phẩm nổi bậc)
* Thanh toán trực tiếp qua Paypal
* Đa ngôn ngữ( tiến Anh, tiếng Việt)
* Hỗ trợ live chat trực tuyến
* Coupon
* Quản lý đơn hàng

### Admin

* Quản lý Khách hàng
* Quản lý sản phẩm
* Chỉnh sửa nội dung, quảng cáo
* Quản lý đổi trả hàng, khiếu nại
