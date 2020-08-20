## Security Group cho VPC là gì?

Security Group (SG) là một lớp tường lửa ảo được AWS phát triển và cung cấp dùng để điều khiển, kiểm soát truy cập giữa các Instance. Khi bạn khởi tạo một máy chủ ảo EC2 Instance trong VPC, bạn có thể chỉ định tối đa năm security cho instance đó và sau khi tạo 1 instance bạn có thể thay đổi SG đó. 
 
SG sẽ hoạt động ở các instance level chứ không phải ở subnet level. Do đó mỗi instance trong subnet trong VPC của bạn có thể được gán cho một SG khác nhau.
 
Nếu bạn khởi chạy 1 instance bàng API Amazon EC2 hoặc công cụ commandline mà không chỉ định SG thì instance sẽ được tự động gán với SG mặc định cho VPC. Còn nếu tạo trên Amazon EC2 console bạn có thể tùy chọn 1 SG mới cho instance.

Với mỗi nhóm bảo mật, bạn có thể thêm rules để kiểm soát truy cập vào instance và 1 bộ rules để kiểm soát lưu lượng đi. 

Bạn có thể thiết lập Network ACLs với các rules tương tự như các SG của mình để thêm lớp bảo mật bổ sung vào VPC của bạn.

## Thông tin cơ bản về SG

Danh sách các đặc điểm cơ bản của các SG cho VPC

* Trước khi bạn lên kế hoạch xây dựng một hệ thống Security Groups phức tạp bao gồm cả trăm Security Groups cho một VPC đơn lẻ. Thì bạn cần nhận thức trước một số giới hạn (limit) cho phép của Security Group như sau (chi tiết xem tại [Amazon VPC quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)):
	* Chỉ được phép tạo 100 Security Group/VPC .
	* Giới hạn 250 rule tường lửa Security Group cho mỗi card mạng của các máy chủ instance. Như vậy bạn có thể tính toán đơn giản là, tạo 5 Security Group x 50 rule hoặc 10 Security Group x 25 rule.
	* Giới hạn chỉ 16 Security Group cho mỗi card mạng máy chủ instance.
* Bạn có thể chỉ định các rules riêng biệt cho lưu lượng truy cập vào và ra.
* Khi khởi tạo một Security Groups bạn cần lưu ý các đặc điểm sau:
	* Tên và mô tả có thể dài tối đa 255 ký tự.
	* Tên và mô tả được giới hạn trong các ký tự sau: a-z, A-Z, 0-9, dấu cách và ._-: / () #, @ [] + = &; {}! $ *.
	* Khi tên chứa khoảng trắng ở cuối, chúng tôi cắt bớt khoảng trắng khi lưu tên. Ví dụ: nếu bạn nhập "Nhóm bảo mật thử nghiệm" cho tên, chúng tôi lưu trữ tên đó là "Nhóm bảo mật thử nghiệm".
	* Tên SG không được bắt đầu bằng sg- vì chúng chỉ ra một nhóm bảo mật mặc định.
	* Tên SG phải là duy nhất trong VPC.
	* Rule mặc định chiều inbound traffic: cấm tất cả traffic chiều vào.
	* Rule mặc định chiều outbound traffic: cho phép tất cả traffic chiều ra.
* SG chỉ có thể được sử dụng trong VPC và được chỉ định ngay khi tạo nó.
* Có một điều thú vị đó là AWS EC2 Security Group không có rule ‘deny‘ nhưng nếu traffic truy cập không thoả mãn bất kì rule nào thì sẽ bị ‘drop‘ mặc định bởi firewall AWS Security Group.

## Security Group mặc định cho VPC

Mặc định tài khoản AWS của bạn có 1 security group mặc định cho VPC mặc định của mỗi một region (vùng). Nếu bạn không chỉ ra 1 security group khi tạo instance, thì instance của bạn sẽ được gắn với security group mặc định của VPC

Một security group mặc định có tên là <default-ID> được gán tự động bởi AWS.

Một số luật của security group mặc định:

* Cho phép truy cập giữa các instance cùng được gán vào 1 security group mặc định
* Cho phép lưu lượng truy cập từ instance đi ra bên ngoài
* Bạn có thể thêm hoặc xóa luật cho bất kỳ security group mặc định nào.


## Security group rules
Các rule trong Security Group được dùng để lọc traffic sẽ được chia làm 2 bảng : inbound và outbound . Với ‘Inbound‘ là các rule tường lửa lọc chiều traffic đi vào EC2 Instance. Còn ‘Outbound‘ là các rule tường lửa lọc chiều traffic đi ra từ EC2 Instance.

Security Group là một tường lửa dạng stateful, nên có thể track được các kết nối vào và ra cũng như hiểu được trạng thái của gói tin (xem gói tin có thuộc một kết nối đang được mở không). Ví dụ như kết nối traffic chiều vào inbound SSH thì phía outbound hệ thống Security Group sẽ hiểu phải cho phép kết nối chiều ra về SSH source IP phải được mở.

Mỗi rule của Security Group sẽ bao gồm 5 phần: ‘Type’, ‘Protocol’, ‘Port Range’, ‘Source’ và ‘Description‘ áp dụng cho cả 2 bảng ‘Inbound‘ và ‘Outbound‘.

* **Type**: một danh sách các giao thức dịch vụ phổ biến (well-known port – Danh sách các port dịch vụ phổ biến trên Internet) sẽ được hiển thị để bạn có thể lựa chọn nhanh chóng như SSH, RDP, HTTP,… Tất nhiên nếu bạn có nhu cầu khác bạn vẫn có thể tuỳ chỉnh thông tin giao thức bạn cần mở rule.

* **Protocol**: thông thường phần này sẽ bị ‘Che mờ’ nếu bạn lựa chọn thông tin giao thức phổ biến ở phần ‘Type’. Còn nếu bạn lựa chọn việc tinh chỉnh (custom) thì bạn có thể chỉ định giao thức TCP hoặc UDP, ICMP..

* **Port Range**: giá trị này quy định thông tin port cụ thể hoặc dải port bạn mong muốn rule lọc traffic phải kiểm duyệt. Nếu chọn custom rule thì bạn sẽ được chỉnh, còn chọn Type giao thức đã định sẵn thì không được.

* **Source**: bạn có thể chỉ định giá trị dãy mạng subnet hoặc một địa chỉ IP cụ thể. Bạn cũng có thể chỉ định một thông tin AWS Security Group khác được đính kèm sử dụng. Còn nếu bạn muốn bất cứ IP Public Internet nào cũng có thể truy cập được thì hãy sử dụng giá trị ‘Anywhere (0.0.0.0/0)’.

* **Description**: phần này dùng để note lại thông tin miêu tả rule của bạn được tạo ra cho mục đích gì.

## Hướng dẫn tạo Security Group
Bước 1: Ở giao diện quản lý của VPC, Chọn “Security Groups” ở menu -> bấm button “Create security group”
![Screenshot from 2020-08-21 00-37-26](https://user-images.githubusercontent.com/15027306/90806135-cc1eae00-e346-11ea-8afa-e552c94b8e73.png)
Bước 2: Điền đầy đủ thông tin vào các ô input

– Security group name: Tên của Security Group
– Description: Đặc tả thông tin
– VPC: ID của VPC của bạn (Lựa chọn từ Menu xổ xuống)

![Screenshot from 2020-08-21 00-44-46](https://user-images.githubusercontent.com/15027306/90807380-97135b00-e348-11ea-8423-1a8e2362f654.png)

Bước 3: Bấm button [Add Rule ] để thêm rule cho Inbound và Outbound

![Screenshot from 2020-08-21 00-50-18](https://user-images.githubusercontent.com/15027306/90807302-7ba85000-e348-11ea-90aa-c4a92ad3f0b6.png)
