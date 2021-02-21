## Amazon RDS là gì?

Amazon RDS (Amazon Relational Database Service) là dịch vụ đám mây do Amazon Web Services phát triển, nó giúp bạn dễ dàng thiết lập, vận hành và thay đổi quy mô cơ sở dữ liệu quan hệ trên đám mây. Dịch vụ này cung cấp dung lượng có thể thay đổi kích cỡ với mức chi phí hiệu quả trong khi tự động hóa các tác vụ quản trị mất nhiều thời gian, chẳng hạn như cung cấp phần cứng, thiết lập cơ sở dữ liệu, vá lỗi và sao lưu. Dịch vụ này cho phép bạn tập trung vào các ứng dụng của mình nhằm giúp ứng dụng có hiệu suất, tính sẵn sàng, mức độ bảo mật cũng như khả năng tương thích cao như mong đợi.

## Tổng quan về Amazon RDS

Amazon RDS đảm nhận nhiều nhiệm vụ quản lý khó hay cũng như đơn giản của các quản trị cơ sở dữ liệu quan hệ:

- Khi bạn mua một máy chủ, bạn sẽ nhận được CPU, bộ nhớ, storage, IOPS và tất cả được gói lại với nhau. Nhưng với Amazon RDS chúng được tách riêng để bạn có thể mở rộng quy mô chúng một các độc lập. Ví dụ: nếu bạn cần nhiều CPU hơn hay ít IOPS hơn hoặc bộ nhớ lớn hơn bạn có thể dễ dàng phân bỏ chúng.
- Amazon RDS quản lý các bản sao lưu, vá phần mềm, tự động phát hiện lỗi và khôi phục.
- Để mang lại trải nghiệm dịch vụ được quản lý, Amazon RDS không cung cấp quyền truy cập shell vào các phiên bản DB. Nó cũng hạn chế quyền truy cập vào các quy trình và bảng hệ thống nhất định yêu cầu các đặc quyền nâng cao.
- Bạn có thể thực hiện sao lưu tự động khi cần hoặc tự tạo backup snapshot của riêng mình. Bạn có thể sử dụng các bản sao lưu này để khôi phục cơ sở dữ liệu. Quá trình khôi phục Amazon RDS hoạt động đáng tin cậy và hiệu quả.
- Các hệ quản trị cơ sở dữ liệu quan hệ mà Amazon đang hỗ trợ: SQL Server, MariaDB, MySQL, MariaDB, PostgreSQL, Oracle, Microsoft SQL Server, Aurora.
- Bạn có thể có được tính khả dụng cao với phiên bản chính và phiên bản phụ đồng bộ mà bạn có thể thất bại khi có sự cố. Bạn cũng có thể sử dụng MariaDB, Microsoft SQL Server, MySQL, Oracle và PostgreSQL đọc bản sao để tăng tỷ lệ đọc.
- Ngoài bảo mật trong gói cơ sở dữ liệu của bạn, bạn có thể kiểm soát những ai có thể truy cập cơ sở dữ liệu RDS của bạn bằng cách sử dụng AWS Identity and Access Management (IAM) để xác định người dùng và quyền. Bạn cũng có thể giúp bảo vệ cơ sở dữ liệu của mình bằng cách đưa chúng vào một đám mây ảo riêng.

## DB instances
