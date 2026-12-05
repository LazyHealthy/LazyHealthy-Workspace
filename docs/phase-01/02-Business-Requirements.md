# 02 — Business Requirements (BRD)
v0.2 | 05/12/2026

M = Must in MVP; L = Later. Scope approved per D-09/10/12/13/15/17/23/24/25. Detailed acceptance below is proposed pending SRS; all original IDs retained.

| ID | Requirement | Priority | Acceptance |
|---|---|---|---|
| BR-001 | Hồ sơ sức khỏe, công việc, lịch, sở thích, ngân sách, dụng cụ, giới hạn | M | Thiếu dữ liệu trọng yếu thì hỏi, không bịa |
| BR-002 | Giảm cân, tăng cân, tăng cơ; mục tiêu và thời hạn linh hoạt | M | Hệ thống đề xuất target/thời hạn hợp lý, cho sửa hoặc nhập mới; kiểm tra an toàn trước áp dụng |
| BR-003 | Chỉ số dinh dưỡng cá nhân | M | Đơn vị, nguồn, giả định, nhãn ước tính; theo từng mục tiêu |
| BR-004 | Health Plan đủ 9 phần, chi tiết toàn thời hạn | M | Mọi ngày trong phạm vi có lịch, bữa, tập hoặc nghỉ; draft không ghi lịch |
| BR-005 | Lịch tuần trục giờ, ngày/thứ, mốc 1/3/4/5h hoặc theo hoạt động | M | Đổi lưới không đổi giờ thật |
| BR-006 | CRUD task cá nhân | M | Giờ hợp lệ, trạng thái, cảnh báo trùng |
| BR-007 | Daily Timeline | M | Mở chi tiết bữa và buổi tập; chung nguồn với lịch tuần |
| BR-008 | Duyệt toàn bộ hoặc từng phần trước ghi lịch | M | Preview phụ thuộc, kiểm tra trùng, chống áp dụng lặp |
| BR-009 | Thực đơn chi tiết từng ngày, xem theo tuần, ảnh, công thức, gram, calo/macros | M | Đơn vị sống/chín, ảnh đúng hoặc fallback |
| BR-010 | Ngân sách ngày/tuần/tháng và bữa; tách giá trị tiêu thụ và thực chi | M | Không đếm hai lần nguyên liệu mua trước |
| BR-011 | Shopping list theo ngày mua và phạm vi phục vụ tùy chỉnh | M | Gộp nhu cầu, trừ tồn khả dụng, không trừ trùng |
| BR-012 | Thay món/nguyên liệu, tính lại gram, dinh dưỡng, chi phí | M | Preview tác động và xác nhận |
| BR-013 | Ăn ngoài biết trước/phát sinh | M | Nhập món, khẩu phần, chi phí hoặc chưa biết |
| BR-014 | Tách kế hoạch, ghi nhận thực tế, dự báo | M | Giữ baseline và tránh đếm trùng |
| BR-015 | Chương trình tập theo dụng cụ, chi phí, thời gian | M | Có phương án không dụng cụ nếu phù hợp |
| BR-016 | Ảnh, tên, mô tả, sets/reps hoặc thời gian, nghỉ | M | Đúng đơn vị và hướng dẫn |
| BR-017 | Lộ trình tập theo giai đoạn | M | Điều chỉnh dựa trên khả năng/phục hồi |
| BR-018 | Gợi ý sinh hoạt theo công việc | M | Cho chọn đưa vào task/habit |
| BR-019 | Habit Tracker, cân nặng, vòng eo, tiến độ | M | Lịch sử, biểu đồ, phân biệt nghỉ/chưa log |
| BR-020 | Review Plan | M | Tổng kết toàn thời hạn, cho từ chối, sửa, duyệt từng phần |
| BR-021 | Tăng ca, trùng lịch, bỏ lỡ, tạm dừng | M | Không tự ghi đè hay bắt tập bù |
| BR-022 | Pantry đầy đủ | M | Quản lý lô, số lượng, hạn dùng, nhập/xuất, hao hụt, phân bổ, lịch sử; shopping tính tồn khả dụng |
| BR-023 | Validator AI, xử lý lỗi và an toàn | M | Không áp dụng plan sai; giữ dữ liệu cũ |
| BR-024 | Tài khoản, riêng tư và quyền truy cập | M | Cách ly dữ liệu, chỉnh/xóa/xuất |
| BR-025 | Danh mục thực phẩm, món, bài tập, media | M | Nguồn, quyền, xác minh, sửa sai |
| BR-026 | Weekly Check-in | M | Đánh giá phản hồi, đề xuất sửa tương lai, chờ duyệt |
| BR-027 | Notifications và Google Calendar | M | Quyền rõ ràng, không trùng sự kiện, xử lý lỗi/retry, lịch nội bộ không mất |
| BR-028 | Ảnh nhận diện, wearable, gợi ý địa điểm | L | Đánh giá sau MVP |
| BR-029 | Web và Mobile | M | Cùng tài khoản, dữ liệu và chức năng MVP nhất quán |

## Health Plan 9 phần
1. Hồ sơ cá nhân.
2. Mục tiêu, thời hạn, các cột mốc; gợi ý và tùy chỉnh.
3. Nhu cầu dinh dưỡng, protein/carb/fat và giả định.
4. Lịch toàn thời hạn, xem ngày/tuần: làm việc, ăn, sơ chế, tập, nghỉ.
5. Thực đơn và ngân sách: phân bổ tiền, món chi tiết từng ngày, ảnh/công thức, shopping theo ngày, thay món/gram.
6. Tập luyện: dụng cụ/chi phí, thời lượng, từng bài/hiệp/lần/ảnh, tiến độ.
7. Nguyên tắc sinh hoạt theo công việc.
8. Habit Tracker, cân nặng/vòng eo và tiến độ.
9. Tổng kết, preview, chấp nhận toàn bộ hoặc một phần.

## Ràng buộc chất lượng
Usability Web/Mobile, accessibility, ảnh alt text; tính nhất quán, versioning, chống trùng; privacy, tối thiểu dữ liệu gửi AI, không log công khai; safety không chẩn đoán/nhịn ăn/bù tập, validator trước áp dụng; độ tin cậy khi AI/sync thất bại; dữ liệu chưa biết không biến thành 0. SLA, stack, API, ERD, ngưỡng sức khỏe và nguồn dữ liệu chưa chốt.
