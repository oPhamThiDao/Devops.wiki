## What is Amazon EC2

### Instances and AMIs - (Amazon Machine Image)

Amazon Machine Image là 1 template chứa cấu hình phần mềm (ví dụ: hệ điều hành, máy chủ ứng dụng và các ứng dụng). Từ một AMI bạn có thể khởi chạy 1 instance, bản thân nó là một bản sao của AMI đang chạy dưới dạng máy chủ ảo trên đám mây. Bạn cũng có thể khởi tạo nhiều instances từ một AMI, điều này được thể hiện theo hình ảnh minh họa sau:

[Image]

Instances của bạn sẽ vẫn tiếp tục chạy khi bạn dừng hoặc kết thúc chúng hoặc chúng bị lỗi, Nếu một instance bị lỗi bạn có thể tạo một cái mới từ AMI.


### Instances

Mỗi một instance là một server ảo trên đám mây. Cấu hình của nó lúc khởi tạo là bảng sao của AMI mà bạn đã chỉ định khi bạn khởi chạy phiên bản.

Bạn có thể khởi chạy các instances với các loại khác nhau từ một AMI duy nhất. Mỗi loại instance type cơ bản là xác định loại phần cứng cho máy chủ cho phiên bản của bạn và chúng cung cấp khả năng tính toán và bộ nhớ khác nhau. Vì vậy bạn nên chọn instance type dựa trên dụng lượng bộ nhớ và sức mạnh tính toán mà bạn cần cho ứng dụng và phần mềm mà bạn định chạy trên phiên bản đó. Các thông tin thông số kỹ thuật của instance type bạn có thể tham khảo tại [Amazon EC2 Instance Type](https://aws.amazon.com/ec2/instance-types/).

Sau khi bạn khởi tạo một instance, nó sẽ trông giống một máy chủ truyền thống, bạn có thể tương tác với nó như bất kỳ máy tính nào và có toàn quyền điều khiển nó. Ví dụ: sử dụng lệnh sudo để chạy lệnh yêu cầu wuyeefn root.

Tài khoản AWS của bạn có giới hạn số lượng instances mà bạn có thể chạy. Để biết nhiều thông tin về giới hạn này bạn có thể tham khảo tại [How many instances can I run in Amazon EC2](https://aws.amazon.com/ec2/faqs/#how-many-instances-ec2)

### Storage for instance

Thiết bị gốc cho instance của bạn sẽ chứa image được sử dụng để khởi động instance, see more at [Amazon EC2 root deivce volume](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/RootDeviceStorage.html)

Instance của bạn có thể bao gồm khối lượng bộ nhớ cục bộ (local storage volumes), được gọi là khối lượng lưu trữ phiên bản (instance store volumes), với nó bạn có thể cấu hình tại thời điểm khởi chạy. Sau khi volumes được thêm và hợp nhất với instance của bạn, chúng sẽ sẵn sàng để bạn sử dụng. Nếu instance của bạn bị lỗi hoặc bị dừng hoặc bị chấm dứt dữ liệu trên các volumes này sẽ bị mất. Do đó những volumes này được sử dụng tốt nhất cho những dữ liệu tạp thời. Để giữ an toàn cho dữ liệu quan trọng bạn nên sử dụng chiến lược sao chép trên nhiều trường hợp hoặc lưu trữ dữ liệu liên tục của bạn trong các ổ đĩa Amazon S3 hoặc Amazon EBS.

### Security best practices

* Sử dụng AWS identity và Access Management (IAM) để kiểm soát quyền truy cập tới các nguồn tài nguyên AWS, bao gồm cả instance của bạn. Bạn có thể tạo người dùng và nhóm IAM và chỉ định thông tin xác thực bảo mật cho mỗi người dùng và kiểm soát quyền truy cập tới mỗi tài nguyên và dịch vụ của AWS. 
* Hạn chế quyền truy cập bằng cách chỉ cho phép các máy chủ hoặc mạng đáng tin cậy được phép truy cập tới instance của bạn. Ví dụ: hạn chế quyền truy cập ssh bằng cách hạn chế lưu lượng đến trên cổng 22.
* Xem lại các quy tắc nhóm bảo mật của bạn thường xuyên và chắc chắn rằng bạn áp dụng nguyên tắc ít đặt quyền nhất, chỉ mở quyền mà bạn yêu cầu. Có thể áp dụng tạo các nhóm bảo mật khác nhau để đáp ứng cho các trường hợp yêu cầu bảo mật khác nhau. 
* Tắt thông tin đăng nhập password-based cho instances được khởi chạy từ AMI của bạn, bởi trường hợp này mật khẩu có thể được tìm thấy hoặc bị bẻ khóa và là một nguy cơ bảo mật.

### Stopping and terminating instances

## Tài liệu tham khảo
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instances-and-amis.html

## Tài liệu thực hành
https://docs.google.com/spreadsheets/d/1fkE5CqF0lZ550hhm2OxzU2vehvi2NbKlbxCU7gx5-IY/edit#gid=1840843614

