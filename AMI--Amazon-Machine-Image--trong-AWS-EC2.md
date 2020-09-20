## AMI là gì?
Hiểu đơn giản thì AMI chính là OS mà bạn lựa chọn sử dụng khi khởi tạo máy chủ ảo Instance.

Bạn cần phải chỉ định rõ nguồn AMI khi bạn muốn tạo một máy chủ ảo Instance EC2. Bạn có thể tạo nhiều Instance từ 1 nguồn AMI duy nhất khi bạn cần nhiều Instance có chung cấu hình. Hay bạn cũng có thể sử dụng những AMI khác nhau để tạo các Instance với những cấu hình riêng biệt.

Một AMI sẽ bao gồm các đặc điểm sau :

* Một hoặc nhiều EBS, hoặc instance-store-backed AMIs, template cho root volume của máy chủ ảo Instance ví dụ như hệ điều hành (OS), application server, hay những application cần thiết…
* Launch permissions : quyền kiểm soát tài khoản AWS nào được phép sử dụng AMI để khởi tạo máy chủ ảo Instance.
* Block Device Mapping: chỉ định volumes nào sẽ được map với instance khi instance khởi tạo.

## AMI types
Khi lựa chọn AMI bạn sẽ dựa trên các tiêu chí sau:
* Region (see Regions and Zones):  chia theo khu vực mà AMI cho phép sử dụng hoặc hỗ trợ sử dụng , giống region của máy chủ ảo Instance EC2.

* Operating system: chia theo hệ điều hành gồm Linux, Windows,…

* Architecture (32-bit or 64-bit): kiến trúc vi xử lý mà bạn lựa chọn là 32bit hay 64bit

* Launch permissions: quyền truy cập và sử dụng AMI của bạn.

* Storage for the root device: phân chia theo nơi lưu trữ Root Device.

**Launch permissions**
Quyền khởi chạy được phân 3 loại sau:

|Loại quyền| Mô tar|
|---|--|
|public| cho phép truy cập sử dụng AMI từ tất cả tài khoản AWS.|
|explicit | cấp phép sử dụng cho tài khoản AWS sử dụng AMI.|
|implicit | chỉ có người sở hữu của AMI mới được sử dụng.|

**Storage for the Root Device**

Trong những tiêu chí trên thì Storage cho Root Device là cái bạn cần quan tâm nhất bởi nó ảnh hưởng lớn đến việc khởi động, lưu trữ.. của instance.

Tất cả AMIs được phần loại thành Amazon EBS-backed và Amazon instance store-backed:
* Amazon EBS-backed: Root device cho một instance được khởi chạy từ AMI là một ổ đĩa Amazon EBS được tạo từ một Amazon EBS snapshot.
* Amazon instance store-backed: root device cho một instance được khởi chạy từ một AMI là một ổ đĩa lưu trữ instance được tạo từ một template được lưu trữ trên Amazone S3

Dưới đây là sự so sánh khác nhau giữa 2 loại AMI naỳ

|Đặc điểm| Amazon EBS-backed | Amazon instance store-backed|
|--|--|--|
|Thời gian Boot|	Thường ít hơn 1 phút |	Thường ít hơn 5 phút|
|Giới hạn dữ liệu|	16TiB|	10TiB|
|Upgrade Instance|	Có thể thay đổi instance type, kernel, ram… khi instance stop|	Không thể thay đổi thuộc tính của instance|
|Phí tổn|	Tính phí cho phần sử dụng instance, sử dụng Amazon EBS volume và lưu trữ AMI|	Tính phí cho phần sử dụng instance và lưu AMI trên S3|
|Tạo AMI|	Chỉ cần sử dụng 1 câu command|	Yêu cầu cài đặt và sử dụng AMI tools|
|Stop State|	Instance có thể đưa về stop state|	Instance không thể đưa về stop state|

## Virtualization Types
Linux AMI của AWS sử dụng một trong 2 loại ảo hoá  gồm : Paravirtual (PV) và Hardware Virtual Machine (HVM).

Sự khác biệt chính giữa PV và HVM là cách thức mà chúng boot OS cũng như những ưu điểm lợi thế về thành phần phần cứng bổ sung như (CPU, Network, Storage,…) để đạt được hiệu suất tốt nhất.

## Shared AMIs


## Createing an instance store-backed AMI
## Amazon Linux
Amazon có tự build một số bản Linux Distro dựa trên nhân Red Hat Enterprise Linux. Các bản Distro này được gọi chung là Amazon Linux AMI do chính chủ Amazon build, hỗ trợ và bảo trì. Một số ưu điểm của các Amazon Linux AMI như sau :

* Ổn định, bảo mật và môi trường tối ưu hoạt động cho ứng dụng khi chạy trên máy chủ ảo AWS EC2 hơn do chính Amazon đặt ra các tiêu chuẩn khi build AMI riêng.
* Cung cấp repository riêng cho các phiên bản chương trình phổ biến như : MySQL, PostgreSQL, Python, Ruby, Tomcat và một số chương trình khác.
* Đã cài đặt sẵn các chương trình tích hợp tương tác với dịch vụ AWS như : AWS Cli, Amazon EC2 API, AMI Tools, thư viện Boto cho Python, Elastic Load Balacing tool,..
