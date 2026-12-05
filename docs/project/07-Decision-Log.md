# 07 — Decision Log
v0.2 | 05/12/2026

Approved = PO xác nhận; Recorded = yêu cầu đã nêu; Proposed = chưa duyệt; Open = cần đặc tả. Giữ lịch sử v0.1 bằng cột thay đổi.

| ID | Quyết định hiện hành | Trạng thái | Lịch sử / lý do |
|---|---|---|---|
| D-01 | Lịch + sức khỏe + AI cá nhân hóa | Recorded | Mô tả ban đầu |
| D-02 | Health Plan 9 phần | Recorded | Giảm cân là ví dụ, mở rộng theo D-09 |
| D-03 | Weekly Calendar 1/3/4/5h hoặc theo hoạt động; Daily Timeline | Recorded | Yêu cầu ban đầu |
| D-04 | Ảnh món, công thức; ảnh bài tập, tên, mô tả, hiệp/lần | Recorded | Yêu cầu UI |
| D-05 | Ngân sách, ngày đi chợ tùy chỉnh, tính lại gram | Recorded | Yêu cầu PO |
| D-06 | Xác nhận trước khi ghi lịch | Recorded | Yêu cầu PO |
| D-07 | Hỗ trợ ăn ngoài đột xuất | Recorded | Tình huống PO nêu |
| D-08 | Repo tài liệu LazyHealthy-Workspace | Recorded | Repo đã tạo |
| D-09 | MVP giảm cân, tăng cân, tăng cơ | Approved | PO review 1; thay đề xuất chỉ giảm cân. Người trưởng thành/tiếng Việt vẫn là giả định |
| D-10 | Tạo chi tiết toàn bộ thời hạn mục tiêu | Approved | PO review 2; thay đề xuất 7 ngày cuốn chiếu |
| D-11 | Tách kế hoạch, thực tế và dự báo | Proposed | Giữ lịch sử, tránh đếm trùng |
| D-12 | Tách chi phí bữa ăn và thực chi | Approved | PO review 5 |
| D-13 | Google Calendar ngay trong MVP | Approved | PO review 6; thay đề xuất tích hợp sau |
| D-14 | AI đề xuất, backend kiểm tra/tính toán, xác nhận trước khi sửa | Proposed | An toàn và nhất quán |
| D-15 | Pantry đầy đủ trong MVP | Approved | PO review 4; thay tồn kho tối giản |
| D-16 | Ngưỡng an toàn và nguồn dữ liệu | Open | Cần xác minh trước triển khai |
| D-17 | Chấp nhận toàn bộ hoặc từng phần | Approved | PO review 3 |
| D-18 | Cách hiển thị trục thời gian theo hoạt động | Open | Cần prototype |
| D-19 | Stack, auth, hosting, AI provider | Open | Phase architecture |
| D-20 | Nguồn nội dung, giấy phép ảnh, giá | Open | Cần nghiên cứu |
| D-21 | Nhân sự, sprint, deadline | Open | Chưa cam kết |
| D-22 | Repo private, PR review | Proposed | Repo thực tế public; không đổi visibility tự ý |
| D-23 | Notifications và Weekly Check-in trong MVP | Approved | PO review 8 |
| D-24 | Web và Mobile ngay trong MVP | Approved | PO review 7; công nghệ mobile chưa chốt |
| D-25 | Mục tiêu và thời hạn linh hoạt: hệ thống đề xuất mức hợp lý, người dùng có thể nhập khác | Approved | Ý kiến bổ sung PO; nhập khác không đồng nghĩa bỏ kiểm tra an toàn |

## Chi tiết còn mở
- Mục tiêu đơn hay kết hợp, chỉ số tăng cơ, giới hạn thời hạn kỹ thuật và ngưỡng an toàn: Phase 2.
- Full plan bao phủ từng ngày trong toàn thời hạn; tạo theo batch nội bộ, versioning và cập nhật tương lai là đề xuất kỹ thuật, không rút phạm vi xuống 7 ngày.
- Google Calendar: hướng đồng bộ, quyền OAuth, xử lý xung đột/xóa/lỗi, loại lịch cần chọn.
- Pantry: lô, hạn dùng, đơn vị, tồn khả dụng, mua/dùng/hủy/điều chỉnh; quy tắc chi tiết chưa duyệt.
- Web/Mobile: nền tảng OS, framework, offline; notifications: kênh, giờ yên lặng, quyền.
- Phân công người phụ trách các mục mở và xác nhận an toàn/dữ liệu trước coding.

PO đã duyệt tám lựa chọn và bổ sung D-25 ngày 05/12/2026. Không coi các đề xuất triển khai là đã phê duyệt.
