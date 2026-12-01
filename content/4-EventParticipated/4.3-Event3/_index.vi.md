---
title: "Event 3"
date: 2026-10-08
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch sự kiện "AWS for Software & Financial Services Companies Day 2026"

Ngày 08/10/2026, tôi tham dự sự kiện **AWS for Software & Financial Services Companies Day** tại Sheraton Saigon Grand Opera Hotel, TP. Hồ Chí Minh. Chương trình do Amazon Web Services (AWS) tổ chức với chủ đề **"AI Across Your Entire Engineering Lifecycle"**, tập trung vào việc ứng dụng AI trong quá trình phát triển, triển khai và vận hành phần mềm.

Tôi đang học AWS trong thời gian thực tập, đồng thời tìm hiểu cách đưa AI vào ứng dụng thực tế. Vì vậy, những chủ đề về AI Agent, dữ liệu, kiểm thử và triển khai trên Cloud khá gần với hướng học của tôi. Sau sự kiện, AWS gửi lại bộ slide trình bày; đây cũng là tài liệu tôi dùng để xem lại các phần kỹ thuật và ghi chép cho bài thu hoạch này.

### Thông tin sự kiện

- **Tên chương trình:** AWS for Software & Financial Services Companies Day 2026.
- **Thời gian:** 09:00–18:00, thứ Năm, ngày 08/10/2026 (GMT+7).
- **Địa điểm:** Sheraton Saigon Grand Opera Hotel, 88 Đồng Khởi, TP. Hồ Chí Minh.
- **Đơn vị tổ chức:** Amazon Web Services (AWS).
- **Đối tượng tham gia:** Kỹ sư phần mềm, đội ngũ công nghệ trong lĩnh vực dịch vụ tài chính và những người quan tâm đến Cloud, AI, DevOps.
- **Ngôn ngữ chương trình:** Tiếng Việt.
- **Chủ đề chính:** AI-native development, Agentic AI, xây dựng dữ liệu cho AI Agent, Cloud migration, modernizing applications và thực hành với Kiro, Amazon Bedrock AgentCore.

### Mục đích của sự kiện

Chương trình giới thiệu cách các nhóm kỹ thuật đưa AI vào vòng đời phát triển phần mềm. Một AI Agent chạy được trong môi trường thử nghiệm vẫn cần thêm nhiều phần việc trước khi phục vụ người dùng: lựa chọn nguồn dữ liệu, giới hạn quyền truy cập, kiểm soát chi phí, theo dõi lỗi và đánh giá chất lượng câu trả lời.

AWS dành các phiên buổi sáng cho những vấn đề này và giới thiệu các công cụ có thể sử dụng khi triển khai. Buổi chiều có hai hướng thực hành: xây dựng ứng dụng với **Kiro** theo quy trình Spec-Driven Development hoặc phát triển, triển khai AI Agent bằng **Amazon Bedrock AgentCore**.

Tôi muốn hiểu rõ hơn cách chuyển từ việc dùng AI hỗ trợ viết một đoạn code sang xây dựng một hệ thống có thể kiểm thử, bảo trì và tiếp tục mở rộng. Những yêu cầu đó cũng liên quan trực tiếp đến cách tôi đang làm bài tập và dự án trong thời gian thực tập.

### Diễn giả và nội dung trình bày

Các diễn giả xuất hiện trong bộ slide của chương trình gồm:

- **Hung Gia:** Manager, Solutions Architecture, AWS; phần chào mừng và cùng tham gia phiên Customer Spotlight.
- **Dzung Ha:** Solutions Architect; trình bày chủ đề *From Demo to Deployment: Solving Agentic AI's Toughest Challenges*.
- **Binh Tran:** Senior Solutions Architect, AWS; trình bày chủ đề *Building High-Quality Data Products for AI Agents*.
- **Taiki Dang:** Solutions Architect; trình bày chủ đề *Migration at Scale with Agentic AI: AWS Transform and Beyond*.
- **Bui Hoang Viet:** DevOps Engineer tại Kyanon; khách mời của phiên *Customer Spotlight*.
- **Thi Nguyen:** Tên người trình bày được ghi ở cuối phần slide Workshop B về Amazon Bedrock AgentCore.

#### Lịch trình tổng quan

| Khung thời gian | Hoạt động |
| --- | --- |
| Buổi sáng | Chào mừng, các phiên kỹ thuật về AI Agent, dữ liệu AI-ready và AWS Transform |
| 10:50–11:15 | Morning Break |
| 12:15–13:15 | Nghỉ trưa |
| Buổi chiều | Hai workshop thực hành với Kiro hoặc Amazon Bedrock AgentCore |
| 15:15–15:35 | Afternoon Break |
| Cuối chương trình | Customer Spotlight cùng đại diện Kyanon, tổng kết và giao lưu |

Lịch trình trên kết hợp thông tin của trang sự kiện với các mốc giờ xuất hiện trong slide. Tài liệu không ghi giờ bắt đầu riêng cho tất cả bài trình bày, nên tôi không chia nhỏ thành những khoảng thời gian chưa được xác nhận.

### Các nội dung nổi bật

#### 1. Từ bản demo AI Agent đến hệ thống có thể triển khai

*Phiên trình bày: From Demo to Deployment: Solving Agentic AI's Toughest Challenges — Dzung Ha.*

Phần này bắt đầu từ một vấn đề khá thực tế: nhiều dự án AI cho kết quả tốt ở giai đoạn thử nghiệm nhưng gặp khó khăn khi đưa vào môi trường production. Khi chỉ kiểm thử với vài câu hỏi mẫu, tôi thường chú ý đến việc mô hình có trả lời đúng hay không. Trong môi trường có nhiều người dùng, hệ thống còn phải xử lý lỗi, giới hạn chi phí và đảm bảo mỗi người chỉ truy cập được dữ liệu của mình.

Diễn giả trình bày bốn nhóm yêu cầu khi phát triển AI Agent:

- **Operational Excellence:** Theo dõi hoạt động của hệ thống, tối ưu chi phí, độ trễ, khả năng mở rộng và cách quản trị các agent.
- **Data & Context:** Đảm bảo dữ liệu có chất lượng, truy xuất được đúng thông tin và cung cấp đủ ngữ cảnh cho mô hình.
- **Reliability:** Kiểm tra tính ổn định của kết quả, đánh giá chất lượng và có phương án xử lý khi agent làm sai.
- **Trust:** Xác thực danh tính, kiểm soát quyền truy cập, bảo vệ thông tin riêng tư và đặt giới hạn cho các hành động của agent.

Tôi chú ý đến nội dung **Observability**, vì nếu không theo dõi được các lần gọi mô hình và công cụ thì rất khó xác định nguyên nhân khi agent cho ra kết quả không đúng. Log và trace giúp người phát triển biết lỗi xuất hiện ở bước nào, dữ liệu nào đã được lấy vào, hoặc thời gian xử lý bị kéo dài ở đâu.

Bộ slide cũng nêu việc phải cân bằng giữa chi phí, tốc độ và độ chính xác. Không phải tác vụ nào cũng cần mô hình lớn. Với những phép tính, kiểm tra dữ liệu đầu vào hoặc quy tắc đã xác định rõ, chương trình khuyến nghị dùng code thông thường và để agent điều phối các hàm xử lý khi phù hợp. Cách này khiến tôi nhìn rõ hơn ranh giới giữa phần cần AI suy luận và phần nên viết bằng logic xác định.

#### 2. Chất lượng dữ liệu và RAG trong ứng dụng AI

*Phiên trình bày: Building High-Quality Data Products for AI Agents — Binh Tran.*

Một AI Agent có thể thực hiện nhiều bước công việc, nhưng kết quả sẽ thiếu tin cậy nếu dữ liệu ban đầu sai hoặc không đủ ngữ cảnh. Phiên này tập trung vào khái niệm **AI-ready data**: dữ liệu cần chính xác, có ý nghĩa nghiệp vụ, được kiểm tra và có thể truy vết nguồn gốc trước khi agent sử dụng.

Tài liệu trình bày một số thành phần quan trọng:

- **Data Contracts & Quality:** Quy định cấu trúc, ý nghĩa và điều kiện hợp lệ của dữ liệu; phát hiện sai lệch từ nơi dữ liệu được tạo ra.
- **Traceability & Governance:** Có khả năng kiểm tra nguồn gốc, quy trình sử dụng dữ liệu và lý do dẫn đến một kết quả.
- **Context Layer:** Bổ sung metadata, thuật ngữ nghiệp vụ và cách hiểu thống nhất cho các nguồn dữ liệu.
- **Data Access & Actions:** Thiết kế cách agent đọc, truy xuất hoặc cập nhật dữ liệu qua các công cụ được phép sử dụng.

Ở phần về **Retrieval-Augmented Generation (RAG)**, tôi ghi lại bốn yếu tố ảnh hưởng tới chất lượng truy xuất: cách chia tài liệu thành các đoạn (*chunking*), chất lượng embedding, thứ tự xếp hạng kết quả (*relevance ranking*) và việc cập nhật dữ liệu (*freshness*).

Ví dụ, nếu tạo chatbot hỏi đáp từ tài liệu nội bộ, tôi cần nghĩ đến câu hỏi: Tài liệu đã cập nhật chưa? Một đoạn được tìm thấy có thực sự trả lời đúng câu hỏi không? Người đang hỏi có quyền xem nội dung đó không? Đây là những việc cần kiểm tra trước cả khi đánh giá câu trả lời do mô hình tạo ra.

Phiên này cũng giới thiệu phân biệt tìm kiếm theo ngữ nghĩa và những trường hợp cần dựa thêm vào ngữ cảnh nghiệp vụ. Tôi hiểu rằng hai văn bản có nội dung gần nhau chưa chắc đã có cùng ý nghĩa đối với một câu hỏi cụ thể. Hệ thống RAG cần đủ metadata và các quy tắc truy xuất để tránh lấy nhầm thông tin.

#### 3. Bộ nhớ của AI Agent và cơ chế kiểm soát hành động

*Các nội dung thuộc phiên về Agentic AI và dữ liệu cho AI Agent.*

Một nội dung tôi ghi chú thêm là **short-term memory** và **long-term memory**. Bộ nhớ ngắn hạn lưu ngữ cảnh đang trao đổi, còn bộ nhớ dài hạn giúp lưu những thông tin cần dùng ở các phiên làm việc khác. Slide giới thiệu **Amazon Bedrock AgentCore Memory** như một dịch vụ quản lý bộ nhớ, có cơ chế tách biệt thông tin giữa các người dùng.

Việc nhớ được lịch sử chỉ có ích khi thông tin lưu trữ phù hợp và được bảo vệ. Nếu sử dụng AI Agent cho hệ thống có tài khoản người dùng, tôi cần quan tâm đến việc xác định dữ liệu nào được lưu, thời gian lưu và cách tách dữ liệu của từng người.

Phần bảo mật nhấn mạnh nguyên tắc giới hạn quyền theo danh tính và phạm vi công việc. Agent không nên có quyền truy cập toàn bộ dữ liệu chỉ vì nó cần thực hiện một tác vụ nhỏ. AWS trình bày ví dụ dùng **Amazon Bedrock Guardrails** để từ chối yêu cầu ngoài phạm vi cho phép. Tài liệu về dữ liệu cũng giới thiệu **deny-by-default** và việc kiểm tra quyền trước khi gọi công cụ hoặc truy cập tài nguyên.

Tôi thấy đây là vấn đề dễ bị bỏ qua khi mới làm quen với AI. Trong ứng dụng thật, hành động cập nhật dữ liệu hay gọi API có thể gây tác động lớn hơn nhiều so với một câu trả lời sai, vì vậy cần thiết kế quyền hạn, bước xác nhận và nhật ký thao tác từ sớm.

#### 4. Đánh giá và kiểm thử AI Agent sau khi triển khai

*Các nội dung thuộc phiên From Demo to Deployment.*

Bộ slide giới thiệu **Amazon Bedrock AgentCore Evaluations** với khả năng đánh giá tương tác của agent theo những tiêu chí khác nhau. Theo tài liệu trình bày tại sự kiện, công cụ hỗ trợ các bộ đánh giá tích hợp, đánh giá theo yêu cầu hoặc trên dữ liệu vận hành, đồng thời có thể kết hợp thông tin từ Amazon CloudWatch.

Tôi ghi lại một số cách kiểm thử có thể áp dụng cho sản phẩm có AI:

- Xác định các câu hỏi mẫu và kết quả mong đợi trước khi thay đổi prompt hoặc model.
- Chạy lại bộ kiểm thử sau khi cập nhật agent để phát hiện trường hợp hoạt động kém hơn phiên bản trước.
- Theo dõi lỗi theo từng bước xử lý, không chỉ xem câu trả lời cuối cùng.
- Đánh giá độ trễ, chi phí và hành vi bất thường khi số lượng yêu cầu tăng lên.
- Chuẩn bị phương án quay về phiên bản trước nếu chất lượng giảm đáng kể.

Điểm tôi muốn vận dụng là tạo bộ test case nhỏ ngay từ lúc phát triển. Ví dụ với một chatbot trả lời tài liệu, ngoài câu hỏi có sẵn đáp án, tôi cần thêm trường hợp tài liệu không có thông tin, câu hỏi nhập thiếu ý hoặc người dùng yêu cầu dữ liệu ngoài phạm vi quyền truy cập.

#### 5. AWS Transform và quá trình chuyển hệ thống lên Cloud

*Phiên trình bày: Migration at Scale with Agentic AI: AWS Transform and Beyond — Taiki Dang.*

Phần này giới thiệu cách ứng dụng AI Agent vào công việc **Cloud migration** và **application modernization**. Khi di chuyển một hệ thống, kỹ sư thường phải khảo sát máy chủ, đánh giá cấu hình, kiểm tra phụ thuộc, lên kế hoạch và xác nhận từng bước. Với hệ thống lớn, khối lượng công việc lặp lại có thể khá nhiều.

Theo slide, **AWS Transform** hỗ trợ các bước khảo sát, đánh giá và triển khai migration. Diễn giả trình bày ba cách tổ chức công việc:

| Cách tiếp cận | Mô tả trong bài trình bày |
| --- | --- |
| **Assist** | Dùng AI hỗ trợ phân tích và điều phối, kết hợp công cụ migration hiện có như Cloud Migration Factory và runbook |
| **Automate** | Sử dụng AWS Transform để tự động hóa nhiều bước từ đánh giá đến migration, với các điểm phê duyệt của con người |
| **Orchestrate** | Kết hợp AWS Transform, Kiro, Amazon Bedrock AgentCore và các tích hợp để điều phối thêm công việc giữa nhiều hệ thống, nhiều nhóm |

Tài liệu cũng giới thiệu **Model Context Protocol (MCP)** để kết nối công cụ, cho phép kỹ sư tương tác với các tác vụ migration từ môi trường phát triển như Kiro. Khi đến bước quan trọng, quy trình vẫn cần người phụ trách xem lại và xác nhận. Điều này giúp giữ được quyền kiểm soát với những thay đổi có thể ảnh hưởng đến hệ thống đang hoạt động.

Trong các ví dụ tại Việt Nam, slide nhắc đến FPT Retail trong hoạt động hiện đại hóa runtime và MoMo trong việc migration workload sang Amazon EKS. Tôi xem đây là các trường hợp do AWS chia sẻ tại sự kiện để hiểu cách doanh nghiệp tổ chức công việc. Kết quả của từng dự án phụ thuộc vào hạ tầng, phạm vi và yêu cầu riêng nên không thể áp dụng nguyên các con số đó cho hệ thống khác.

#### 6. Workshop A: Xây dựng ứng dụng bằng Kiro

*Chủ đề: Build with Kiro: From Spec to Working Application.*

Một trong hai workshop buổi chiều hướng dẫn phát triển ứng dụng bằng **Kiro**, môi trường lập trình có tích hợp AI của AWS. Phương pháp được sử dụng là **Spec-Driven Development**, tức mô tả yêu cầu rõ ràng trước khi triển khai thành code.

Theo tài liệu hướng dẫn, quy trình có các bước cơ bản:

1. Mô tả chức năng hoặc vấn đề mà ứng dụng cần giải quyết.
2. Đọc và chỉnh lại bản yêu cầu (*requirements*) do Kiro đề xuất.
3. Xem thiết kế (*design*) và kế hoạch công việc (*tasks*).
4. Cho công cụ hỗ trợ tạo code theo các bước đã xác định.
5. Chạy thử, kiểm tra các trường hợp sử dụng và sửa lỗi.

Điều tôi quan tâm nhất là việc viết **requirements** trước khi lập trình. Khi sử dụng công cụ AI, nếu đưa ra yêu cầu quá chung thì phần mã được sinh ra có thể chạy nhưng không đúng mục tiêu, thiếu kiểm tra dữ liệu hoặc khó bảo trì. Việc chia rõ yêu cầu và nhiệm vụ cũng giúp tôi kiểm tra từng phần thay vì đọc cả một lượng code lớn sau khi AI hoàn thành.

Slide workshop giới thiệu lựa chọn thực hành trên trình duyệt thông qua Kiro Express và AWS Workshop Studio. Tôi ghi lại tài nguyên để có thể tự làm lại sau sự kiện: [Kiro Express](https://catalog.workshops.aws/kiro-express).

#### 7. Workshop B: Xây dựng và triển khai AI Agent với Amazon Bedrock AgentCore

*Chủ đề: Build & Deploy AI Agents on Amazon Bedrock AgentCore using Vibe Coding with Kiro.*

Workshop còn lại dành cho người muốn đi sâu hơn vào vòng đời của AI Agent. Theo mô tả trong slide, người tham gia sử dụng Kiro để xây dựng một agent, sau đó đưa agent lên Amazon Bedrock AgentCore và từng bước bổ sung những phần cần thiết cho môi trường Cloud.

Từ nội dung của workshop này, tôi muốn tìm hiểu thêm một số khái niệm:

- **AgentCore Runtime:** Môi trường chạy AI Agent.
- **AgentCore Identity:** Cơ chế quản lý danh tính và quyền truy cập của agent.
- **AgentCore Gateway:** Cách cung cấp các công cụ để agent có thể gọi khi thực hiện tác vụ.
- **Deployment và monitoring:** Theo dõi hoạt động của agent sau khi triển khai.

Hai workshop diễn ra theo lựa chọn của người tham gia. Trong bài thu hoạch này, tôi ghi lại cả hai nội dung vì chúng có trong tài liệu sau sự kiện; phần ghi chép không có nghĩa tôi đã trực tiếp hoàn thành cả hai bài thực hành.

#### 8. Customer Spotlight: Kinh nghiệm vận hành AI trong doanh nghiệp

*Phiên khách mời: Hung Gia (AWS) và Bui Hoang Viet (Kyanon).* 

Buổi Customer Spotlight đưa thêm góc nhìn về việc ứng dụng AI trong công việc kỹ thuật. Theo phần chia sẻ công khai sau sự kiện của diễn giả, nội dung liên quan đến bài toán **"Beyond Single-YAML: Taming the Blast Radius of LLM Remediation in Kubernetes"**.

Khi sử dụng LLM để gợi ý sửa một cấu hình Kubernetes, việc sửa đúng một file YAML chưa đảm bảo toàn bộ hệ thống vẫn hoạt động. Một thay đổi nhỏ có thể ảnh hưởng đến workload hoặc thành phần phụ thuộc khác. Vì vậy, người phát triển cần xem thêm ngữ cảnh của cluster và tác động có thể xảy ra trước khi áp dụng đề xuất.

Tôi thấy ví dụ này khá gần với cách sử dụng AI để hỗ trợ lập trình hiện nay. AI có thể đưa ra cách sửa nhìn hợp lý ở phạm vi một file, nhưng người dùng vẫn cần xem xét cấu trúc dự án, môi trường chạy và kết quả kiểm thử. Việc xác nhận thay đổi trước khi triển khai là bước quan trọng đối với những hệ thống đang phục vụ người dùng thật.

### Những kiến thức tôi học được

#### Nhìn ứng dụng AI như một hệ thống phần mềm hoàn chỉnh

Trước đây, khi xem ví dụ về AI Agent, tôi thường tập trung vào prompt và kết quả hiển thị. Sau khi xem lại các phiên trình bày, tôi ghi chú thêm các yêu cầu khác: agent phải có nguồn dữ liệu phù hợp, quyền truy cập được giới hạn, log để điều tra lỗi và bộ kiểm thử để đánh giá các lần thay đổi.

Nếu làm một sản phẩm AI nhỏ, tôi muốn bắt đầu với ít chức năng nhưng có thể kiểm tra được. Ví dụ, trước khi thêm nhiều công cụ cho agent, tôi có thể xác định rõ một tác vụ, viết các trường hợp thử nghiệm và xem những lỗi nào thường xuất hiện.

#### Chất lượng dữ liệu quyết định nhiều đến chất lượng câu trả lời

Phần về RAG khiến tôi chú ý hơn đến công việc chuẩn bị tài liệu. Có kết nối với mô hình ngôn ngữ chưa đủ; hệ thống còn phải tìm đúng nguồn, chọn được đoạn có liên quan và xử lý khi không có thông tin phù hợp. Tôi cũng cần hiểu thêm về metadata và phân quyền vì trong doanh nghiệp, không phải tài liệu nào cũng dành cho tất cả người dùng.

#### Biết khi nào nên dùng AI và khi nào dùng code thông thường

Một tác vụ tính toán hoặc kiểm tra theo quy tắc rõ ràng thường có thể được giải quyết bằng code xác định. Tôi sẽ ưu tiên giải pháp đó nếu nó dễ kiểm thử và ít tốn tài nguyên hơn. AI Agent phù hợp hơn ở những bước cần xử lý yêu cầu linh hoạt, chọn công cụ hoặc phối hợp nhiều thao tác theo ngữ cảnh.

#### Viết yêu cầu rõ trước khi nhờ AI tạo mã nguồn

Phần giới thiệu Kiro giúp tôi hệ thống lại cách làm việc với công cụ hỗ trợ lập trình. Tôi muốn thử viết requirements, design và chia tasks cho một chức năng nhỏ trước khi bắt đầu code. Sau đó, tôi sẽ đọc lại mã nguồn được tạo, tự chạy thử và ghi lại những chỗ phải chỉnh sửa.

#### Chú ý đến ảnh hưởng của thay đổi khi vận hành hệ thống

Ví dụ Kubernetes và Cloud migration cho thấy thay đổi cấu hình có thể tác động đến nhiều thành phần. Tôi cần tập thói quen xem lại các phụ thuộc, chuẩn bị cách kiểm tra sau triển khai và có phương án khôi phục nếu xảy ra lỗi. Đây là những kiến thức hữu ích khi tìm hiểu thêm về Cloud, DevOps hoặc triển khai phần mềm.

### Ứng dụng vào quá trình thực tập và học tập

#### Xây dựng một ví dụ AI Agent với phạm vi nhỏ

Tôi có thể bắt đầu bằng ứng dụng hỏi đáp tài liệu hoặc hỗ trợ tra cứu kiến thức AWS. Phiên bản ban đầu chỉ cần một số tài liệu được chọn trước, bộ câu hỏi kiểm thử và cơ chế trả lời khi thiếu dữ liệu. Sau đó, tôi mới thử bổ sung khả năng truy xuất tốt hơn hoặc gọi công cụ theo yêu cầu.

#### Áp dụng Spec-Driven Development khi làm dự án

Trước khi lập trình một màn hình hoặc API, tôi dự định ghi rõ mục tiêu chức năng, dữ liệu đầu vào, kết quả đầu ra và các trường hợp lỗi. Nếu sử dụng Kiro hay công cụ AI khác, những yêu cầu đó sẽ giúp tôi kiểm tra xem code được tạo có đúng với mong muốn hay không.

#### Tập theo dõi lỗi và chất lượng hệ thống

Với dự án thực hành, tôi muốn bổ sung log cho các bước xử lý quan trọng và tạo một danh sách test case có thể chạy lại sau mỗi lần sửa code. Khi làm ứng dụng dùng AI, tôi sẽ bổ sung cả trường hợp mô hình từ chối trả lời, không tìm được dữ liệu hoặc gặp lỗi khi gọi dịch vụ.

#### Tiếp tục học các dịch vụ AWS liên quan

Các chủ đề tại event giúp tôi chọn hướng tìm hiểu tiếp: Amazon Bedrock, AgentCore, IAM, CloudWatch, AWS Lambda và Amazon EKS ở mức phù hợp với kiến thức hiện tại. Tôi sẽ ưu tiên học cách các thành phần phối hợp với nhau trong một ứng dụng nhỏ trước khi thử kiến trúc phức tạp hơn.

### Trải nghiệm khi tham gia sự kiện

Điều khiến tôi chú ý ở sự kiện lần này là phần lớn nội dung đều xoay quanh việc đưa giải pháp vào sử dụng thật. Với người đang học lập trình và AWS, tôi đã quen với việc chạy một chương trình thành công trên máy hoặc demo được một chức năng. Những phiên trình bày giúp tôi nhận ra còn nhiều câu hỏi cần giải quyết: nếu người dùng gửi yêu cầu ngoài dự kiến thì sao, làm thế nào để tìm nguyên nhân lỗi, và nên đánh giá chất lượng đầu ra bằng cách nào.

Tôi đặc biệt quan tâm đến phần **From Demo to Deployment** và chủ đề **Kiro**. Phần đầu giúp tôi ghi lại các tiêu chí cần xem xét khi phát triển AI Agent. Phần về Kiro lại gần với công việc hằng ngày hơn, bởi tôi thường phải đọc yêu cầu, triển khai chức năng, sửa lỗi và kiểm tra kết quả. Tôi muốn thử áp dụng cách chia requirements, design và tasks vào một dự án nhỏ để xem quy trình này có giúp mình dễ quản lý công việc hơn không.

Phần giới thiệu về dữ liệu AI-ready cũng khiến tôi dành thêm thời gian tìm hiểu RAG. Trước đây tôi dễ nghĩ rằng khi câu trả lời sai thì cần đổi prompt hoặc mô hình. Qua nội dung của chương trình, tôi chú ý hơn đến tài liệu đầu vào và chất lượng truy xuất. Nếu hệ thống lấy nhầm đoạn tài liệu hoặc dữ liệu đã cũ, chỉnh prompt thôi chưa giải quyết được nguyên nhân.

Sự kiện còn giúp tôi biết thêm những công việc mà đội ngũ kỹ thuật doanh nghiệp cần xử lý ngoài phần viết mã, đặc biệt là migration, kiểm soát quyền truy cập và quản lý rủi ro khi triển khai. Tôi muốn tiếp tục tìm hiểu các chủ đề này trong quá trình học AWS để có cái nhìn đầy đủ hơn về vòng đời của một ứng dụng.

### Bài học rút ra

Sau sự kiện, tôi ghi lại một số nguyên tắc muốn duy trì khi làm dự án:

- Xác định yêu cầu và viết test case trước khi đánh giá một chức năng là hoàn thành.
- Kiểm tra nguồn dữ liệu, ngữ cảnh và quyền truy cập nếu ứng dụng sử dụng AI.
- Sử dụng code xác định cho những tác vụ có quy tắc rõ ràng; chỉ bổ sung AI khi có nhu cầu phù hợp.
- Ghi log và theo dõi lỗi để có thể tìm nguyên nhân khi kết quả không như mong đợi.
- Khi thay đổi cấu hình hoặc triển khai phiên bản mới, cần đánh giá ảnh hưởng đến các thành phần liên quan.

Tôi dự định bắt đầu với một ứng dụng nhỏ có sử dụng AWS và từng bước bổ sung các yêu cầu về kiểm thử, giám sát và bảo mật. Cách thực hành này phù hợp hơn với trình độ hiện tại của tôi và giúp kiểm tra được những kiến thức đã học.

### Một số hình ảnh tại sự kiện

![Ảnh chụp cùng những người tham dự tại AWS for Software & Financial Services Companies Day 2026](/images/4-EventParticipated/4.3-Event3/aws-software-financial-services-day-2026.png)

### Tài liệu tham khảo

- [Trang sự kiện AWS for Software & Financial Services Companies Day trên Luma](https://luma.com/pl0ubq8b).
- [Bộ slide trình bày được AWS chia sẻ sau sự kiện](https://drive.google.com/file/d/1hSUXbc7oM8ifcoWfVR3ZRnO2D3Ecq1-2/view).
- [AWS Workshop Studio: Kiro Express](https://catalog.workshops.aws/kiro-express).
