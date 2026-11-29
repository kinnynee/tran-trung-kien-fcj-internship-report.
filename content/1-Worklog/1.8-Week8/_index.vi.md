---
title: "Worklog Tuần 8"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

Chủ đề: Bắt đầu workshop FLASHRUSH và học CloudWatch  
Thời gian: 09/11/2026 – 13/11/2026

### Mục tiêu tuần 8:

* Hệ thống hóa vai trò của CloudWatch Logs, Metrics và Alarms trong giám sát tài nguyên và ứng dụng.
* Tổng hợp cách tra cứu log, đọc biểu đồ metric và lựa chọn ngưỡng cảnh báo.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Ôn tập Amazon CloudWatch, tìm hiểu vai trò của Logs, Metrics và Alarms trong việc giám sát tài nguyên và ứng dụng trên AWS.<br>Xác định phạm vi FLASHRUSH, mục tiêu flash sale và các kết quả cần kiểm tra. | 09/11/2026 | 09/11/2026 | [Tài liệu Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)<br>[Workshop FLASHRUSH](../../5-workshop/) |
| 3 | Tìm hiểu cấu trúc Log Group, Log Stream và cách tra cứu bản ghi để theo dõi hoạt động, nhận diện thông báo lỗi.<br>Phác thảo kiến trúc và luồng đặt hàng; xác định vai trò của từng dịch vụ. | 10/11/2026 | 10/11/2026 | [Tài liệu CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)<br>[Workshop FLASHRUSH](../../5-workshop/) |
| 4 | Tìm hiểu các chỉ số CloudWatch Metrics, cách đọc biểu đồ và xác định thời điểm tài nguyên có dấu hiệu bất thường.<br>Chuẩn bị môi trường, Region, quyền truy cập và danh sách tài nguyên thực hành. | 11/11/2026 | 11/11/2026 | [Tài liệu CloudWatch Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/working_with_metrics.html)<br>[Workshop FLASHRUSH](../../5-workshop/) |
| 5 | Tìm hiểu cách cấu hình CloudWatch Alarm, lựa chọn ngưỡng cảnh báo và phân biệt các trạng thái OK, ALARM, INSUFFICIENT_DATA.<br>Chuẩn bị phần hạ tầng DynamoDB, SQS và IAM theo kiến trúc workshop. | 12/11/2026 | 12/11/2026 | [Tài liệu CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)<br>[Workshop FLASHRUSH](../../5-workshop/) |
| 6 | Xây dựng tình huống cảnh báo mẫu; đối chiếu log, metric và alarm để xác định nguyên nhân lỗi. Lập checklist kiểm tra và dọn tài nguyên.<br>Đối chiếu cấu hình hạ tầng, sắp xếp ảnh và ghi lại các điểm cần kiểm tra tiếp. | 13/11/2026 | 13/11/2026 | [Tài liệu Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)<br>[Workshop FLASHRUSH](../../5-workshop/) |

### Kết quả đạt được tuần 8:

* Đã hệ thống hóa vai trò của CloudWatch Logs, Metrics và Alarms trong giám sát tài nguyên và ứng dụng.
* Đã tổng hợp cách tra cứu log, đọc biểu đồ metric và lựa chọn ngưỡng cảnh báo.
* Đã xây dựng tình huống cảnh báo mẫu cùng checklist kiểm tra và dọn tài nguyên.

Trong lúc học CloudWatch, tôi tập trung vào nơi lưu log, ý nghĩa của metric và điều kiện để alarm đổi trạng thái. Tôi đã ghi lại một tình huống cảnh báo mẫu cùng các bước kiểm tra, dọn tài nguyên. Phần thực hành giám sát của FLASHRUSH vẫn cần kết quả riêng.
