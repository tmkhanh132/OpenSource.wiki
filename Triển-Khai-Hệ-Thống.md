Triển khai hệ thống trên CMS. (Chưa cài đặt các tính năng được yêu cầu)

![Cửa Hàng](http://i.imgur.com/FqU5BGZ.png)

### Tổng quan trang web

* Người quản lý phụ trách việc quản lý tài khoản khách hàng, quản lý sản phẩm, quản lý tình hình buôn bán của cửa hàng thông qua chức năng quản lý khách hàng và quản lý sản phẩm của trang web.
* Khách hàng mua sản phẩm của cửa hàng. Trang web hổ trợ những tính năng cho khách hàng trong việc mua sản phẩm.

-- Đa ngôn ngữ: trang web sẽ có 2 loại ngôn ngữ là tiếng Anh, tiếng Việt để phục vụ cho khách hàng trong và ngoài nước.

-- Tìm kiếm: Tiềm kiếm sản phẩm thông qua tên sản phẩm, giá tiền, sản phẩm nổi bậc, sản phẩm mới.

-- Thanh toán: Sẽ có 2 phương thức là thanh toán trực tiếp khi nhận hàng và thanh toán thông qua paypal.

-- Hổ trợ live chat: Giúp giải đáp thắc mắc của khách hàng và giải quyết các vấn đề về sản phẩm trong vòng 24 tiếng.

* Trang web sẽ hướng tới tính năng gửi mail tự động cho khách hàng để tăng lợi nhuận kinh doanh cho chủ cửa hàng. 

### Nội dung cài đặt trong hệ thống

Drupal sử dụng các module để phụ trách cho các tính năng riêng. Nhờ đó nhóm sẽ sử dụng các module có sẵn để thực các chức năng trong trang web.

* Module commerce: dùng để thực hiện các nhóm chức năng quản lý sản phẩm, thêm giỏ hàng, thanh toán, thuế trong trang web.
* Module Stock commerce: dùng để thực hiện chức năng quản lý kho hàng.
* Module Paypal: thực hiện chức năng thanh toán trực tiếp.
* Multi-Language: gồm các module Entity Translation, Title, Variable, Internationalization để thực hiến chức năng đa ngôn ngữ.
* Module Drupal Live chat: thực hiện chức năng hổ trợ trực tuyến.
* Module Block: thao tác vị trí các hiển thị component trang web.
* Search
* Module views fluid grid



