## What is Amazon EC2

### Instances and AMIs - (Amazon Machine Image)

Amazon Machine Image là 1 template chứa cấu hình phần mềm (ví dụ: hệ điều hành, máy chủ ứng dụng và các ứng dụng). Từ một AMI bạn có thể khởi chạy 1 instance, bản thân nó là một bản sao của AMI đang chạy dưới dạng máy chủ ảo trên đám mây. Bạn cũng có thể khởi tạo nhiều instances từ một AMI, điều này được thể hiện theo hình ảnh minh họa sau:

[Image]

Instances của bạn sẽ vẫn tiếp tục chạy khi bạn dừng hoặc kết thúc chúng hoặc chúng bị lỗi, Nếu một instance bị lỗi bạn có thể tạo một cái mới từ AMI.


### Instances

Mỗi mội instance là một server ảo trên đám mây. Cấu hình của nó lúc khởi tạo là bảng sao của AMI mà bạn đã chỉ định khi bạn khởi chạy phiên bản.

Bạn có thể khởi chạy các instances với các loại khác nhau tù một AMI duy nhất. 


## Tài liệu tham khảo
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instances-and-amis.html

## Tài liệu thực hành
https://docs.google.com/spreadsheets/d/1fkE5CqF0lZ550hhm2OxzU2vehvi2NbKlbxCU7gx5-IY/edit#gid=1840843614