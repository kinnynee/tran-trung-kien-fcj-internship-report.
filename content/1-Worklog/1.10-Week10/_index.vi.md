---
title: "Worklog Tuần 10"
date: 2026-11-23
publishDate: 2026-11-22
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

Chủ đề: Hoàn thiện workshop FLASHRUSH và template báo cáo
Thời gian: 23/11/2026 – 27/11/2026

Tôi vừa hoàn thiện workshop đã bắt đầu từ tuần 8, vừa tiếp tục học AWS. Nội dung học tập tập trung vào kiến trúc, phân quyền, kiểm thử và chi phí để phục vụ bài thực hành. Các công việc trong bảng được hoàn thành trong ngày bắt đầu.

### Mục tiêu tuần 10:

* Hoàn thiện hướng dẫn và minh chứng workshop, xử lý các phần triển khai và kiểm thử còn thiếu trước hạn nộp.
* Rà soát đủ các mục template và sự thống nhất giữa tiếng Việt và tiếng Anh.
* Chuẩn bị bản nộp để rà soát cuối và nộp ngày 30/11.

* Tiếp tục học kiến trúc AWS, phân quyền, kiểm thử và quản lý chi phí trong lúc làm workshop.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Ôn vai trò của các dịch vụ AWS trong kiến trúc FLASHRUSH; xem lại luồng dữ liệu và phạm vi quyền truy cập.<br>Rà soát toàn bộ hướng dẫn workshop; đối chiếu từng bước với cấu hình và minh chứng. | 23/11/2026 | 23/11/2026 | [Workshop FLASHRUSH](../../5-workshop/)<br>[Tài liệu tham khảo](https://aws.amazon.com/architecture/) |
| 3 | Tìm hiểu cách viết yêu cầu đầu vào, đầu ra và test case; phân biệt lỗi ứng dụng với lỗi phân quyền.<br>Bổ sung các phần triển khai hoặc kiểm thử còn thiếu; kiểm tra lại kết quả sau khi sửa. | 24/11/2026 | 24/11/2026 | [Workshop FLASHRUSH](../../5-workshop/)<br>[Tài liệu tham khảo](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| 4 | Ôn nguyên tắc cấp quyền tối thiểu, cách theo dõi log và các yếu tố ảnh hưởng đến chi phí tài nguyên.<br>Hoàn thiện phần bảo mật, chi phí, giám sát và hướng dẫn cleanup; ghi đúng kết quả đã kiểm chứng. | 25/11/2026 | 25/11/2026 | [Workshop FLASHRUSH](../../5-workshop/)<br>[Tài liệu tham khảo](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| 5 | Học cách trình bày trình tự triển khai, kết quả mong đợi và hướng xử lý lỗi trong tài liệu kỹ thuật.<br>Rà soát đủ các mục template, ngày tháng, đóng góp cá nhân và nội dung Việt–Anh. | 26/11/2026 | 26/11/2026 | [Workshop FLASHRUSH](../../5-workshop/)<br>[Tài liệu tham khảo](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| 6 | Ôn quản lý chi phí và cách kiểm tra tài nguyên còn sót sau bài thực hành.<br>Chốt nội dung, kiểm tra build, ảnh và liên kết; chuẩn bị bản nộp ngày 30/11. | 27/11/2026 | 27/11/2026 | [Workshop FLASHRUSH](../../5-workshop/)<br>[Tài liệu tham khảo](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-aws-cost-management.html) |

### Kết quả đạt được tuần 10:

Workshop có ảnh và ghi chép về cấu hình DynamoDB, SQS và IAM để đối chiếu với các bước hướng dẫn.

Video demo ghi lại kết quả thực hành đăng nhập, checkout, kiểm tra quyền truy cập, xử lý đơn lặp, tồn kho và cảnh báo email, làm minh chứng cho các nội dung kiểm thử trong workshop.
