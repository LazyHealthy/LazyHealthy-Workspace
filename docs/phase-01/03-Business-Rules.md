# 03 — Business Rules
v0.2 | Quy tắc triển khai đề xuất; scope theo Decision Log đã duyệt.

| ID | Quy tắc | Trace |
|---|---|---|
| RULE-001 | Hỏi dữ liệu thiếu; không suy đoán bệnh/dị ứng/chỉ số cơ thể | BR-001–004 |
| RULE-002 | Kiểm tra mục tiêu, thời hạn, giới hạn sức khỏe; nếu rủi ro cần chuyên gia, không tạo lịch nguy hiểm | BR-002,023 |
| RULE-003 | Backend tính từ dữ liệu kiểm tra; AI đề xuất; chặn vi phạm dị ứng và giới hạn vận động | BR-003,023,025 |
| RULE-004 | Plan versioned, Draft/Active/Paused/Completed/Archived; preview không ghi lịch | BR-004,008 |
| RULE-005 | Duyệt toàn bộ hoặc từng phần; hiện phụ thuộc, chống ghi trùng, kiểm tra lại lịch mới nhất | BR-008,020 |
| RULE-006 | Chi tiết toàn thời hạn, có thể sinh theo batch nội bộ nhưng chỉ báo hoàn thành khi đủ ngày; không tự sửa Active Plan | BR-004,020,026 |
| RULE-007 | AI lỗi/thiếu/trùng: chặn, giữ nháp và lịch cũ | BR-023 |
| RULE-008 | Lưới 1/3/4/5h/mốc hoạt động không đổi start/end | BR-005 |
| RULE-009 | Timeline và weekly dùng chung sự kiện; múi giờ; qua nửa đêm không nhân bản | BR-005–007 |
| RULE-010 | Start trước end; liền kề không trùng; không tự dời task khóa | BR-006,021 |
| RULE-011 | Tăng ca: đề xuất dời, rút ngắn hoặc bỏ; chờ duyệt | BR-021 |
| RULE-012 | Planned/Completed/Skipped/Cancelled; giữ log; sửa lặp chọn phạm vi | BR-006,014 |
| RULE-013 | Pause giữ lịch sử và task cá nhân; không dồn buổi bỏ lỡ | BR-021 |
| RULE-014 | Đơn vị và trạng thái sống/chín rõ; chuyển đổi theo nguồn dữ liệu | BR-009,012 |
| RULE-015 | Recipe gốc không đổi khi chỉnh khẩu phần cá nhân | BR-009,012 |
| RULE-016 | Thay nguyên liệu tính lại toàn bộ macro/calo/giá, không chỉ một macro | BR-012 |
| RULE-017 | Món cụ thể, công thức và ảnh đúng; thiếu ảnh dùng fallback | BR-009,025 |
| RULE-018 | Ăn ngoài cho nhập khẩu phần, giá, dữ liệu chưa biết hoặc ước tính | BR-013 |
| RULE-019 | Actual tổng hợp log; forecast = actual + phần dự kiến chưa thực hiện; không cộng trùng | BR-014 |
| RULE-020 | Không bắt bỏ bữa, nhịn ăn hay tập quá sức để bù | BR-023 |
| RULE-021 | Ngân sách theo kỳ thực tế; không chia cho 0 khi hết kỳ | BR-010 |
| RULE-022 | Giá dự kiến khác giao dịch đã thanh toán; tiền tệ và làm tròn rõ | BR-010 |
| RULE-023 | Chi phí dụng cụ tập tách ngân sách ăn | BR-015 |
| RULE-024 | Thực chi ghi giao dịch mua; giá trị bữa theo lượng tiêu thụ; không ghi lại tiền đã mua | BR-010,022 |
| RULE-025 | Shopping theo khoảng phục vụ, gộp nguyên liệu cùng đơn vị | BR-011 |
| RULE-026 | Trừ tồn khả dụng chưa phân bổ; không dùng lại cùng lượng cho hai đợt | BR-011,022 |
| RULE-027 | Ghi mua một phần, lượng và giá thực, giữ lịch sử | BR-022 |
| RULE-028 | Đổi bữa giữ giao dịch; phần dư vào pantry nếu còn an toàn; task đã làm giữ log | BR-012,013,022 |
| RULE-029 | Bài tập có mức độ, ảnh, dụng cụ, reps/thời gian; gồm khởi động/nghỉ/thả lỏng | BR-015,016 |
| RULE-030 | Không vượt thời gian/dụng cụ khả dụng; đề xuất thay thế | BR-015,021 |
| RULE-031 | Tiến độ theo khả năng/phục hồi; không bắt bù, dừng khi đau bất thường | BR-017,021 |
| RULE-032 | Habit: hoàn thành, chưa hoàn thành, chưa ghi nhận, không áp dụng | BR-019 |
| RULE-033 | Log số đo ngày/đơn vị; mục tiêu là tham chiếu; không suy từ một lần cân | BR-019,026 |
| RULE-034 | Chủ dữ liệu mới xem/sửa; quản trị danh mục không mặc nhiên đọc hồ sơ | BR-024 |
| RULE-035 | Tối thiểu dữ liệu gửi AI, không secret/dữ liệu thật trong repo; xóa/xuất | BR-024 |
| RULE-036 | Nguồn, phiên bản, quyền media; nhãn chưa xác minh | BR-025 |
| RULE-037 | Cho nhận gợi ý mục tiêu/thời hạn hoặc tự nhập; không bỏ validator nếu nhập khác | BR-002 |
| RULE-038 | Pantry ghi lô, hạn dùng, nhập/dùng/hủy/điều chỉnh; tồn không âm; không dùng lô hết hạn hoặc không an toàn | BR-022 |
| RULE-039 | Google Calendar cần quyền rõ; ID mapping chống trùng, xử lý conflict/retry/revoke; không mất lịch nội bộ khi lỗi | BR-027 |
| RULE-040 | Web/Mobile chia sẻ dữ liệu theo tài khoản; cập nhật đồng thời kiểm tra phiên bản | BR-029 |
| RULE-041 | Thông báo có quyền, tùy chỉnh và chống gửi lặp; check-in hàng tuần chỉ đề xuất, không tự áp dụng | BR-026,027 |
| RULE-042 | Khi duyệt một phần, chỉ ghi hoạt động được chọn và phụ thuộc đã xác nhận; không âm thầm áp dụng phần khác | BR-008,020 |

Ngưỡng sức khỏe, dung sai, quy tắc lô và sync chi tiết phải đặc tả ở Phase 2. RULE-037–042 là bổ sung đề xuất để thực thi scope mới.
