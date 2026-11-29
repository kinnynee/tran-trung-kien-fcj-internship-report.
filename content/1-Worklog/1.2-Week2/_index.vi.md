---
title: "Worklog Tuần 2"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

Chủ đề: Tính sẵn sàng và giám sát ứng dụng  
Thời gian: 28/09/2026 – 02/10/2026

### Mục tiêu tuần 2:

* Hệ thống kiến thức về Security và tìm hiểu Reliability.
* Tìm hiểu nội dung AWS Cloud & AI Day Hanoi và Watch Party tại TP.HCM.
* Tìm hiểu Multi-AZ, cách giám sát bằng CloudWatch và cơ chế cảnh báo qua SNS.
* Phân biệt vai trò của Application Load Balancer và EC2 Auto Scaling trong ứng dụng web.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tổng hợp kiến thức Security; tìm hiểu Reliability và các yêu cầu khi thiết kế hệ thống ổn định. | 28/09/2026 | 28/09/2026 | [Quản trị quyền truy cập với IAM](https://000002.awsfcaj.com/vi/)<br>[Tính sẵn sàng với Auto Scaling Group](https://000006.awsfcaj.com/vi/) |
| 3 | Tham dự AWS Cloud & AI Day Watch Party tại TP.HCM; theo dõi nội dung phát trực tuyến từ Hà Nội và ghi chép về Agentic AI, phát triển phần mềm, dữ liệu và vận hành ứng dụng. | 29/09/2026 | 29/09/2026 | [Tài liệu bổ trợ: Kiro Spec-Driven Development](https://000180.awsfcaj.com/vi/)<br>[Bài thu hoạch Event 2](../../4-eventparticipated/4.2-event2/) |
| 4 | Tìm hiểu High Availability, Fault Tolerance, Availability Zone và Single Point of Failure. Xem mô hình EC2 ở hai AZ kết hợp ALB; ghi chú vai trò của Health Check và các thành phần phụ thuộc như database. | 30/09/2026 | 30/09/2026 | [Load Balancer và tính sẵn sàng](https://000006.awsfcaj.com/vi/4-setup-load-balancer/)<br>[Triển khai ứng dụng với Auto Scaling Group](https://000006.awsfcaj.com/vi/) |
| 5 | Tìm hiểu CloudWatch Metrics, Logs, Alarms và thông báo qua SNS. Xem cách theo dõi CPU, nhu cầu thu thập chỉ số RAM bằng agent và cách lựa chọn ngưỡng, thời gian đánh giá cảnh báo. | 01/10/2026 | 01/10/2026 | [AWS CloudWatch Workshop](https://000008.awsfcaj.com/vi/)<br>[CloudWatch Alarms và thông báo SNS](https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/) |
| 6 | Nghiên cứu Application Load Balancer, Target Group, Health Check và EC2 Auto Scaling. Ghi chú dung lượng tối thiểu, mong muốn, tối đa; thời gian khởi động instance, lưu session và chi phí khi mở rộng. | 02/10/2026 | 02/10/2026 | [Thiết lập Load Balancer](https://000006.awsfcaj.com/vi/4-setup-load-balancer/)<br>[Tạo Auto Scaling Group](https://000006.awsfcaj.com/vi/6-create-auto-scaling-group/) |

### Kết quả đạt được tuần 2:

* Nhận biết mối liên hệ giữa bảo mật, tính sẵn sàng và khả năng khôi phục của hệ thống.
* Ghi nhận các chủ đề Cloud, AI và hiện đại hóa ứng dụng trong chương trình AWS Cloud & AI Day.
* Giải thích được vai trò của Multi-AZ và nhận diện điểm lỗi đơn trong mô hình ứng dụng tham khảo.
* Phân biệt Metrics, Logs và Alarms; biết những thông tin cần xem khi thiết kế cảnh báo vận hành.
* Phân biệt việc phân phối lưu lượng của ALB với việc điều chỉnh số lượng instance của Auto Scaling; ghi lại các vấn đề về session và dữ liệu dùng chung cần giải quyết khi thiết kế.

Với sơ đồ EC2 ở hai Availability Zone và ALB phía trước, tôi tìm hiểu cách ứng dụng duy trì tính sẵn sàng. Khi học CloudWatch, tôi tách hai câu hỏi: cần theo dõi chỉ số nào và điều kiện nào sẽ kích hoạt cảnh báo. Tôi mới phân tích kiến trúc tham khảo, chưa thực hiện thử nghiệm gây lỗi.
