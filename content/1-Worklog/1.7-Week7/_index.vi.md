---
title: "Worklog Tuần 7"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

Chủ đề: Lựa chọn cơ sở dữ liệu  
Thời gian: 02/11/2026 – 06/11/2026

### Mục tiêu tuần 7:

* Tìm hiểu Amazon RDS và DynamoDB ở mức tổng quan.
* Xem xét yêu cầu dữ liệu, sao lưu, quyền truy cập và chi phí khi chọn dịch vụ.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Xác định dữ liệu ứng dụng cần lưu và các thao tác đọc, ghi cơ bản để làm cơ sở lựa chọn cơ sở dữ liệu. | 02/11/2026 | 02/11/2026 | [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/)<br>[Tài liệu DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 3 | Tìm hiểu Amazon RDS, mô hình cơ sở dữ liệu quan hệ và các cấu hình kết nối, truy cập cần xem xét. | 03/11/2026 | 03/11/2026 | [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/) |
| 4 | Tìm hiểu DynamoDB, bảng, item và khóa; so sánh cách tổ chức dữ liệu với cơ sở dữ liệu quan hệ. | 04/11/2026 | 04/11/2026 | [Tài liệu DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 5 | Xem các lựa chọn sao lưu, kiểm soát quyền và yếu tố chi phí của RDS hoặc DynamoDB theo yêu cầu ứng dụng. | 05/11/2026 | 05/11/2026 | [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/)<br>[Tài liệu DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 6 | Tổng hợp tiêu chí lựa chọn dịch vụ và ghi lại hướng thực hành tiếp theo; cập nhật nhật ký theo kết quả thực tế. | 06/11/2026 | 06/11/2026 | [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/)<br>[Tài liệu DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |

### Kết quả đạt được tuần 7:

* Đã tổng hợp các tiêu chí lựa chọn giữa RDS và DynamoDB cho một ứng dụng ở mức ghi chép học tập; chưa có minh chứng triển khai hoặc số liệu thực hành.
* Đã ghi nhận các yếu tố cần xem xét gồm loại dữ liệu, thao tác đọc/ghi, sao lưu, quyền truy cập và chi phí.
* Đã xác định hướng thực hành tiếp theo dựa trên yêu cầu dữ liệu của ứng dụng.

Để so sánh RDS và DynamoDB, tôi bắt đầu từ cách ứng dụng đọc và ghi dữ liệu. Sau đó tôi xem thêm việc sao lưu, phân quyền và chi phí. Phần hiện có là bản tổng hợp tiêu chí; tôi chưa có số liệu thực hành để đánh giá hai dịch vụ trong một hệ thống đang chạy.
