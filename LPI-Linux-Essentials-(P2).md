## Sức mạnh của command line
### 1. Lưu trữ tập tin trong thư mục user home.
**Các tiện ích sao lưu**
* tar
	* Gửi các công việc sao lưu tới phương tiện truyền thông như ổ đĩa, .. (tape drives, other disk drivers, ..) 
	* Nếu bạn muốn tạo một bản sao lưu của home được gọi là `backup.tar` tới một ổ USB ngoài, có thể làm như sau: `tar -cvf /media/usb/backup.tar /home` với:
		*	 `-c` tạo một kho lưu trữ mới
		*	 `-v` chế độ verbose
		*	 `-f` chỉ định tệp tar
		*	 Các để giải nén tệp: `tar-xvf backup.tar`
		*	 `-x` trích xuất từ một kho lưu trữ
		*	 `-f` chỉ định tệp nén
		
	* Nén các tệp tar này bằng cách sử dụng:
		*	gzip, gunzip, bzip, và bzip2
		*	phần mở rộng của tệp gzip và gunzip (extensions): `.gz`
		*	với bzip2: `.bz2`
		*	Nén một file file2.text bằng GZIP: `gzip file2.txt` -> kết quả tạo file `file2.text.gz`
		*	Giải nén loại file `.gz`: `gunzip file2.txt.gz` hoặc `gzip -d file2.text.gz`
		*	Cách nén 1 file file2.text bằng BZIP2: `bzip2 file2.text` -> kết quả tạo file `file2.text.bz2`
		*	Cácg giải nén loại file `.bz2`: `bunzip2 file2.text.bz2`
		
*	dd	
	*	dd có thể sử dụng để tạo một image file của toàn bộ đĩa cứng.
		*	Cú pháp: `dd if=device_file of=output_file`
		*	ví dụ: `dd if=/dev/sdb of=/mnt/backdrive/drivebackup`

### 2. Tìm kiếm và trích xuất dữ liệu từ file.
### 3. Biến lệnh thành tập lệnh (turning commands into a script)

## Hệ điều hành Linux
### 1. Chọn hệ điều hành
### 2. Tìm hiểu về phần cứng máy tính
### 3. Nơi dữ liệu được lưu trữ
### 4. Máy tính của bạn trên mạng

## Bảo mật và quyền cho file
### 1. Bảo mật cơ bản và xác định loại người dùng.
### 2. Tạo user và group
### 3. Quản lý quyền và quyền sở hữu (permissions và ownership)
### 4. Thư mục và tệp đặc biệt.