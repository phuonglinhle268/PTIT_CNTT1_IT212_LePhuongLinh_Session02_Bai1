# Bài 1: Phân tích & Lựa chọn 

## Đáp án lựa chọn

**Phương án C**

## Phân tích

Phương án C là lựa chọn tối ưu nhất vì sử dụng đúng công cụ cho từng loại công việc, 
từ đó giảm thiểu việc chuyển đổi ngữ cảnh (Context Switching) và nâng cao năng suất lập trình.

* Đối với **viết tài liệu API**, 
Web Chat có khả năng xử lý ngôn ngữ tự nhiên tốt, hỗ trợ xây dựng nội dung Markdown rõ ràng, 
dễ đọc và dễ chỉnh sửa.
* Đối với **tái cấu trúc lớp Book**, 
Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) có khả năng phân tích 
toàn bộ mã nguồn và hiểu mối quan hệ giữa các tệp như `Book.java`, `BookService.java`,
`BookController.java` và `BookRepository.java`. 
* Nhờ đó, AI có thể cập nhật đồng bộ nhiều tệp liên quan mà không bỏ sót phụ thuộc.
* Đối với **sửa lỗi cú pháp nhỏ**, 
Trợ lý lập trình tiêu chuẩn (Inline Completion) hoạt động trực tiếp trong IDE, 
giúp sửa lỗi nhanh mà không cần rời khỏi môi trường làm việc.

Cách phân bổ này tận dụng được ưu điểm của từng công cụ, 
giảm thời gian sao chép dữ liệu giữa nhiều môi trường và hạn chế mất tập trung do chuyển đổi ngữ cảnh liên tục.

## Nhược điểm của các phương án còn lại

### Phương án A

Phương án A chưa tối ưu vì lập trình viên phải liên tục sao chép mã nguồn
từ IDE sang Web Chat rồi dán ngược trở lại. 
Việc này làm tăng Context Switching, mất thời gian và dễ xảy ra sai sót khi làm việc với nhiều tệp phụ thuộc lẫn nhau. 
Ngoài ra, Web Chat khó duy trì đầy đủ ngữ cảnh của toàn bộ dự án lớn.

### Phương án B

Phương án B cũng chưa tối ưu vì Trợ lý lập trình tiêu chuẩn (Inline Code Assistant) 
chủ yếu hỗ trợ hoàn thành mã tại vị trí đang chỉnh sửa, không mạnh trong việc tạo tài liệu dài hoặc phân tích, 
tái cấu trúc đồng bộ trên nhiều tệp của toàn bộ dự án. 
Do đó, sử dụng một công cụ duy nhất cho cả ba tác vụ 
sẽ không khai thác được thế mạnh chuyên biệt của từng loại AI Assistant.
