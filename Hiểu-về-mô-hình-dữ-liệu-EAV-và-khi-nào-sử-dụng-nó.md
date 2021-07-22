Một vấn đề mà nhiều nhà phát triển gặp phải khi xác định và phân tích các yêu cầu dữ liệu là tình huống mà một số thuộc tính khác nhau có thể được sử dụng để mô tả một đối tượng, nhưng chỉ có một số thuộc tính thực sự áp dụng cho từng đối tượng.

Một tùy chọn là tạo một bảng với một cột đại diện cho từng thuộc tính; điều này phù hợp với các đối tượng có một số thuộc tính cố định, trong đó tất cả hoặc hầu hết các thuộc tính đều có giá trị cho hầu hết các đối tượng. Tuy nhiên, trong trường hợp của chúng tôi, chúng tôi sẽ kết thúc với các bản ghi trong đó phần lớn các cột sẽ trống vì các thuộc tính có thể không xác định hoặc không thể áp dụng được.

Để giải quyết vấn đề trên, bạn có thể áp dụng mô hình EAV (Thực thể, Thuộc tính, Giá trị). Mô hình này còn được gọi dưới một số tên thay thế bao gồm mô hình 'đối tượng-thuộc tính-giá trị' và 'lược đồ mở'.

Trong mô hình dữ liệu EAV, chỉ các giá trị không trống được lưu trữ trong cơ sở dữ liệu, trong đó mỗi cặp thuộc tính-giá trị (hoặc khóa-giá trị) mô tả một thuộc tính của một thực thể nhất định. Các bảng EAV thường được mô tả là 'dài và gầy' trong đó 'dài' đề cập đến nhiều hàng mô tả thực thể và 'gầy' đề cập đến số lượng nhỏ các cột được sử dụng.

Trong bài viết này, chúng ta sẽ khám phá mô hình EAV và cách triển khai của nó, đồng thời hiển thị các ứng dụng trong thế giới thực - bao gồm cả việc xem xét cách Magento sử dụng mô hình này.

Đầu tiên một số ghi chú nhanh ...

Các thuộc tính đối tượng được lưu trữ trong một bảng có ba cột: thực thể, thuộc tính và giá trị. Đối tượng đại diện cho mục dữ liệu đang được mô tả, chẳng hạn như một sản phẩm hoặc một chiếc ô tô.

Thuộc tính đại diện cho dữ liệu mô tả một thực thể, chẳng hạn như một sản phẩm sẽ có giá, trọng lượng và nhiều đặc điểm khác.

Giá trị là giá trị của thuộc tính đó, ví dụ: sản phẩm của chúng tôi có thể có giá thuộc tính là 9,99 bảng Anh. Ngoài ra, các giá trị có thể được tách biệt dựa trên kiểu dữ liệu, vì vậy sẽ có các bảng EAV riêng biệt cho chuỗi, số nguyên, ngày tháng và văn bản dài. Việc phân chia các loại được thực hiện để giúp hỗ trợ lập chỉ mục và cho phép cơ sở dữ liệu thực hiện kiểm tra xác thực loại nếu có thể.