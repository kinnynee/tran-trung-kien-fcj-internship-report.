---
title: "Blog 1 - IAM Policy Simulator"
date: 2026-11-09
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS IAM: Điều gì xảy ra khi một thao tác vừa được Allow vừa bị Deny?

**Bài đăng gốc:** [Xem bài viết và sơ đồ trên Facebook](https://www.facebook.com/photo/?fbid=2341619799938675&set=gm.2319024858862473&idorvanity=660548818043427).

## Mục tiêu

Bài viết mô phỏng cách IAM đánh giá quyền truy cập bằng IAM Policy Simulator ở Custom mode. Tình huống giả định sử dụng bucket `fcaj-iam-demo` và một object trong thư mục `uploads/`. Đây là bài mô phỏng, không phải bằng chứng đã truy cập một bucket S3 thật.

## Các ca kiểm thử

| Ca | Tình huống | Kết quả mong đợi |
| --- | --- | --- |
| 1 | Đọc object đúng phạm vi được cấp quyền | Allowed |
| 2 | Ghi object khi policy chưa cấp quyền ghi | Implicit Deny |
| 3 | Xóa object trong trường hợp có lệnh cấm rõ ràng | Explicit Deny |
| 4 | Đọc object ngoài phạm vi resource được cho phép | Implicit Deny |
| 5 | Bổ sung Allow nhưng vẫn còn Deny áp dụng | Explicit Deny |

## Bài học

Quyền hiệu lực phải được xem xét đồng thời theo `Action`, `Resource` và `Effect`. Việc thêm một statement `Allow` không thể vượt qua một `Explicit Deny`. Vì vậy, khi một thao tác bị từ chối, cần kiểm tra cả quyền chưa được cấp và các statement cấm tương ứng.

Policy Simulator giúp kiểm tra logic của policy trong phạm vi dữ liệu đã nhập. Kết quả mô phỏng có thể khác môi trường AWS thực tế nếu còn các lớp quyền khác như bucket policy, permissions boundary hoặc SCP. Trong hồ sơ hiện tại, các ảnh đã có cho policy ban đầu và ca 1–4; minh chứng cho ca 5 cần được bổ sung.

Nguồn tham khảo: [IAM policy testing with the IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html).
