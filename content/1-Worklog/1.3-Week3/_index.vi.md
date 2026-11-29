---
title: "Worklog Tuần 3"
date: 2026-10-09
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

Chủ đề: Mạng, lưu trữ và luồng xử lý ứng dụng  
Thời gian: 05/10/2026 – 09/10/2026

### Mục tiêu tuần 3:

* Tìm hiểu cách chia subnet, định tuyến và kiểm soát truy cập trong Amazon VPC.
* Hệ thống kiến thức về lưu trữ dữ liệu trên S3 và xử lý theo sự kiện với Lambda.
* Kết nối các dịch vụ đã học vào một kiến trúc web tham khảo, xem lại quyền truy cập và chi phí.
* Tìm hiểu các yêu cầu về dữ liệu, kiểm thử và vận hành AI Agent qua sự kiện AWS for Software & Financial Services Companies Day.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu VPC, Public/Private Subnet, Route Table, Internet Gateway và NAT Gateway. So sánh Security Group với Network ACL; xem cách bố trí ALB ở Public Subnet và EC2 backend ở Private Subnet. | 05/10/2026 | 05/10/2026 | [Amazon VPC: subnet, định tuyến và firewall](https://000003.awsfcaj.com/vi/) |
| 3 | Nghiên cứu S3 Bucket/Object, Versioning, Storage Classes và Lifecycle Rules. Ghi chú cách khôi phục phiên bản dữ liệu, lựa chọn lớp lưu trữ và kiểm tra quyền truy cập Bucket/Object. | 06/10/2026 | 06/10/2026 | [Khởi đầu với Amazon S3](https://000057.awsfcaj.com/vi/)<br>[S3 Bucket Versioning](https://000057.awsfcaj.com/vi/8-versioning/)<br>[S3: quyền truy cập, Storage Classes và Lifecycle](https://000057.awsfcaj.com/vi/12-notes/) |
| 4 | Tìm hiểu AWS Lambda và mô hình API Gateway gọi Lambda. Xem runtime, handler, Execution Role; ghi chú giới hạn thời gian thực thi, độ trễ khởi động và các yếu tố cần cân nhắc khi chọn serverless. | 07/10/2026 | 07/10/2026 | [Serverless với Lambda, API Gateway và SAM](https://000066.awsfcaj.com/vi/) |
| 5 | Tham dự AWS for Software & Financial Services Companies Day tại Sheraton Saigon Grand Opera Hotel; tìm hiểu AI Agent, dữ liệu AI-ready, AWS Transform và nội dung về Kiro, AgentCore. Tổng hợp cách VPC, EC2, ALB, Auto Scaling, S3 và CloudWatch phối hợp trong một kiến trúc web tham khảo. | 08/10/2026 | 08/10/2026 | [Kiến trúc ứng dụng với Auto Scaling Group](https://000006.awsfcaj.com/vi/)<br>[Tài liệu bổ trợ: Kiro Spec-Driven Development](https://000180.awsfcaj.com/vi/)<br>[Bài thu hoạch Event 3](../../4-eventparticipated/4.3-event3/) |
| 6 | Rà soát kiến trúc theo các yêu cầu Security, Reliability và Cost Optimization. Xem lại quyền IAM, các thành phần dự phòng và lý do sử dụng từng tài nguyên; ghi chú chi phí cần dự tính, sắp xếp tài liệu và lập danh sách lab tiếp theo. | 09/10/2026 | 09/10/2026 | [Quản trị chi phí và sử dụng tài nguyên với IAM](https://000064.awsfcaj.com/vi/)<br>[Quản lý chi phí với AWS Budgets](https://000007.awsfcaj.com/vi/) |

### Kết quả đạt được tuần 3:

* Phân biệt Public Subnet và Private Subnet; hiểu vai trò của định tuyến, Security Group và Network ACL trong việc kiểm soát lưu lượng.
* Hệ thống được cách sử dụng Versioning và Lifecycle trên S3, cùng các yếu tố về quyền truy cập và chi phí khi chọn Storage Class.
* Mô tả được luồng API Gateway gọi Lambda và những cấu hình cần xem trước khi triển khai function.
* Phác thảo kiến trúc web với ALB, EC2, Auto Scaling, S3 và CloudWatch; ghi lại các câu hỏi về session, database dự phòng và phạm vi quyền IAM.
* Ghi nhận các yêu cầu về dữ liệu, kiểm thử, giám sát và kiểm soát quyền của AI Agent từ sự kiện ngày 08/10; tìm hiểu cách viết requirements, design và tasks trước khi dùng AI hỗ trợ lập trình.
* Lập danh sách nội dung cần thực hành tiếp, gồm thiết lập VPC, cấu hình IAM, triển khai backend, tạo CloudWatch Alarm và kiểm tra quyền truy cập S3.

Khi xem luồng của một ứng dụng tham khảo, tôi thử nối những phần đã học về VPC, S3 và Lambda, rồi kiểm tra quyền truy cập cần có ở từng bước. Sau sự kiện ngày 08/10, tôi chú ý hơn đến dữ liệu đầu vào và các trường hợp lỗi khi viết test case.
