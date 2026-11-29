---
title: "Worklog Tuần 9"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

Chủ đề: Workshop FLASHRUSH và học Infrastructure as Code  
Thời gian: 16/11/2026 – 20/11/2026

### Mục tiêu tuần 9:

* Tổng hợp kiến thức IaC, cấu trúc template CloudFormation và stack CDK.
* Hoàn thiện bản phác thảo hạ tầng gồm mạng, quyền IAM, môi trường chạy ứng dụng và lưu trữ.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu Infrastructure as Code (IaC) và lợi ích của việc quản lý, triển khai hạ tầng AWS thông qua mã nguồn.<br>Hoàn thiện hướng dẫn triển khai các thành phần ứng dụng và kết nối với hạ tầng. | 16/11/2026 | 16/11/2026 | [Tổng quan AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)<br>[Workshop FLASHRUSH](../../5-workshop/) |
| 3 | Tìm hiểu cấu trúc template AWS CloudFormation và stack AWS CDK; xác định tài nguyên, tham số, thuộc tính và đầu ra.<br>Kiểm tra luồng đặt hàng và dữ liệu Products, Orders; lưu kết quả thực tế. | 17/11/2026 | 17/11/2026 | [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)<br>[Workshop FLASHRUSH](../../5-workshop/) |
| 4 | Phác thảo cấu hình hạ tầng cho bài thực hành, xác định các thành phần mạng, quyền IAM, môi trường chạy ứng dụng và lưu trữ.<br>Kiểm tra quyền truy cập, cập nhật tồn kho và xử lý yêu cầu lặp. | 18/11/2026 | 18/11/2026 | [AWS CDK Developer Guide](https://docs.aws.amazon.com/cdk/v2/guide/home.html)<br>[Workshop FLASHRUSH](../../5-workshop/) |
| 5 | Rà soát cấu hình hạ tầng, mối quan hệ phụ thuộc giữa tài nguyên, quyền truy cập, Region và chi phí dự kiến trước triển khai.<br>Kiểm tra retry, DLQ, log và giám sát; ghi nhận lỗi cùng cách xử lý. | 19/11/2026 | 19/11/2026 | [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)<br>[Workshop FLASHRUSH](../../5-workshop/) |
| 6 | Tổng hợp bản phác thảo IaC; xây dựng quy trình triển khai, kiểm tra và xóa stack. Liệt kê các nội dung cần chuẩn bị cho workshop.<br>Tổng hợp test case, minh chứng và các phần workshop còn thiếu. | 20/11/2026 | 20/11/2026 | [AWS CDK Developer Guide](https://docs.aws.amazon.com/cdk/v2/guide/home.html)<br>[Workshop FLASHRUSH](../../5-workshop/) |

### Kết quả đạt được tuần 9:

* Đã tổng hợp kiến thức IaC, cấu trúc template CloudFormation và stack CDK.
* Đã hoàn thiện bản phác thảo hạ tầng gồm mạng, quyền IAM, môi trường chạy ứng dụng và lưu trữ.
* Đã xây dựng quy trình triển khai, kiểm tra, xóa stack và danh sách chuẩn bị cho workshop.

Với IaC, tôi xem cách khai báo tài nguyên, tham số và đầu ra, rồi ghi lại trình tự tạo, kiểm tra và xóa stack. Bài CloudFormation vẫn là hướng thực hành tiếp theo. Tôi chưa có kết quả xác nhận FLASHRUSH đã được triển khai bằng CloudFormation hoặc CDK.
