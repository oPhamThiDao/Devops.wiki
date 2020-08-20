## Security Group cho VPC là gì?

Security Group (SG) là một lớp tường lửa ảo được AWS phát triển và cung cấp dùng để điều khiển, kiểm soát truy cập giữa các Instance. Khi bạn khởi tạo một máy chủ ảo EC2 Instance trong VPC, bạn có thể chỉ định tối đa năm security cho instance đó và sau khi tạo 1 instance bạn có thể thay đổi SG đó. 
 
SG sẽ hoạt động ở các instance level chứ không phải ở subnet level. Do đó mỗi instance trong subnet trong VPC của bạn có thể được gán cho một SG khác nhau.
 
Nếu bạn khởi chạy 1 instance bàng API Amazon EC2 hoặc công cụ commandline mà không chỉ định SG thì instance sẽ được tự động gán với SG mặc định cho VPC. Còn nếu tạo trên Amazon EC2 console bạn có thể tùy chọn 1 SG mới cho instance.

Với mỗi nhóm bảo mật, bạn có thể thêm rules để kiểm soát truy cập vào instance và 1 bộ rules để kiểm soát lưu lượng đi. 

Bạn có thể thiết lập Network ACLs với các rules tương tự như các SG của mình để thêm lớp bảo mật bổ sung vào VPC của bạn.

## Thông tin cơ bản về SG

Danh sách các đặc điểm cơ bản của các SG cho VPC

* Số lượng SG mà bạn có thể tạo cho mỗi VPC, số rules bạn có thể thêm vào mỗi SG và số lượng SG mà bạn có thể liên kết với giao diện mạng đều có giới hạn, số lượng giới hạn bạn có thể xem tại [Amazon VPC quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html).
* Bạn có thể chỉ định các rules riêng biệt cho lưu lượng truy cập vào và ra.
* Khi tạo nhóm bảo mật, bạn phải cung cấp tên và mô tả cho nhóm đó. Các quy tắc sau được áp dụng:
	* Tên và mô tả có thể dài tối đa 255 ký tự.
	* Tên và mô tả được giới hạn trong các ký tự sau: a-z, A-Z, 0-9, dấu cách và ._-: / () #, @ [] + = &; {}! $ *.
	* Khi tên chứa khoảng trắng ở cuối, chúng tôi cắt bớt khoảng trắng khi lưu tên. Ví dụ: nếu bạn nhập "Nhóm bảo mật thử nghiệm" cho tên, chúng tôi lưu trữ tên đó là "Nhóm bảo mật thử nghiệm".
	* Tên nhóm bảo mật không được bắt đầu bằng sg- vì chúng chỉ ra một nhóm bảo mật mặc định.
	* Tên nhóm bảo mật phải là duy nhất trong VPC.
* Nhóm bảo mật chỉ có thể được sử dụng trong VPC mà bạn chỉ định khi bạn tạo nhóm bảo mật.