# 04 — Business Workflows
v0.2 | Luồng đề xuất

## WF-01 — Tạo và áp dụng plan (BR-001–008,020,023)
Hồ sơ → chọn giảm cân/tăng cân/tăng cơ → hệ thống gợi ý target và thời hạn → người dùng chấp nhận hoặc nhập khác → validator (thiếu/rủi ro: yêu cầu bổ sung hoặc sửa, không áp dụng) → lịch, ngân sách, ràng buộc → tạo đủ 9 phần chi tiết mọi ngày trong thời hạn → kiểm tra đầy đủ → preview → duyệt toàn bộ/từng phần, hiển thị phụ thuộc → kiểm tra trùng lần cuối → lưu version, áp dụng một lần → Calendar nội bộ và đồng bộ nếu được cấp quyền. Từ chối hoặc lỗi: giữ draft/lịch cũ.

## WF-02 — Task (BR-005–008,021)
Chọn ngày/giờ → CRUD → kiểm tra trùng và giờ → xác nhận → timeline/weekly. Không tự ghi đè task khóa; đổi lưới không đổi thời gian. Sửa lịch lặp chọn lần này/tương lai; giữ log.

## WF-03 — Đổi món hoặc ăn ngoài (BR-009–014,022)
Chọn món/khẩu phần/chi phí → tính lại và kiểm tra → preview dinh dưỡng, chi phí, shopping, pantry, task nấu → xác nhận → sửa tương lai. Đã mua thì giữ giao dịch, ghi dư; chưa mua giảm nhu cầu; giữ task đã làm. Không biết calo thì nhãn chưa biết/ước tính.

## WF-04 — Log Meal (BR-013,014,026)
Chọn bữa hoặc món phát sinh → nhập món/khẩu phần/giá → review ước tính → lưu log → cập nhật actual/forecast, không đếm trùng. Giữ baseline; không ép bù.

## WF-05 — Shopping & Pantry (BR-010–012,022)
Chọn ngày mua/phạm vi → gộp nhu cầu → trừ tồn chưa phân bổ đủ điều kiện → preview → xác nhận → ghi mua một phần/toàn bộ, lô, lượng, giá, hạn dùng → phân bổ → sơ chế/nấu nếu chọn → ghi tiêu thụ. Đổi món thì giải phóng phân bổ, giữ thực chi. Kiểm kê/hao hụt/hủy lô có lịch sử; không dùng hàng không an toàn.

## WF-06 — Workout (BR-015–017,021)
Mở buổi → ảnh/hướng dẫn, hiệp/lần/nghỉ → log → hoàn thành/dừng. Tăng ca: dời, rút ngắn hoặc bỏ qua; không tự dồn. Đau/chấn thương: dừng và tư vấn phù hợp; resume qua review.

## WF-07 — Progress & check-in (BR-018,019,026,027)
Habit, số đo → biểu đồ → Weekly Check-in, phản hồi mệt/đói/ngủ/lịch/chi phí → AI đề xuất → preview → xác nhận thay đổi tương lai hoặc giữ nguyên. Nhắc nhở có tùy chỉnh, không phạt ngày nghỉ.

## WF-08 — Đổi mục tiêu/pause (BR-002,020,021,023)
Nêu tác động → xác nhận → giữ lịch sử, hủy/thay task sức khỏe tương lai, giữ task cá nhân → draft mới toàn thời hạn còn lại → review. Hết hạn tổng kết; không tự gia hạn.

## WF-09 — Google Calendar (BR-027)
Kết nối và cấp quyền → chọn phạm vi/lịch → đọc lịch bận theo quyền → kiểm tra conflict → xác nhận ghi event → mapping ID → theo dõi sync. Khi lỗi, báo trạng thái và retry chống trùng; revoke thì dừng sync nhưng giữ nội bộ. Hướng đồng bộ và xóa cần chốt SRS.

## WF-10 — Web/Mobile (BR-029)
Đăng nhập cùng tài khoản → xem/sửa dữ liệu chung → kiểm tra phiên bản và quyền → cập nhật; nếu sửa đồng thời thì báo conflict và review. Offline/native stack chưa chốt.
