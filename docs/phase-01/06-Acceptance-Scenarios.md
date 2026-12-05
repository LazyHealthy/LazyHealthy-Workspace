# 06 — Acceptance Scenarios
v0.2 | Test thiết kế, chưa chạy. Số liệu là fixture giả lập.

| ID | Given / When | Then | Trace |
|---|---|---|---|
| AC-01 | Thiếu dữ liệu cần thiết, tạo plan | Hỏi, không bịa | BR-001–004 |
| AC-02 | Món vi phạm dị ứng, preview | Chặn | BR-023 |
| AC-03 | Draft chưa duyệt/từ chối | Lịch không đổi | BR-004,008 |
| AC-04 | Apply hai lần | Không trùng event | BR-008 |
| AC-05 | Task 17:45–18:20, đổi lưới | Giờ giữ nguyên | BR-005 |
| AC-06 | Làm 08–17, thêm 16:45–17:15 | Cảnh báo trùng | BR-006 |
| AC-07 | Hai task liền kề | Không trùng | BR-006 |
| AC-08 | Plan 1800 kcal/80k, thay trưa +150 kcal/+20k và tối +200 kcal/+20k | Forecast 2150 kcal/120k, chưa ghi thực chi | BR-010,013 |
| AC-09 | Trưa kế hoạch 600, log 750, phần khác chưa log | Actual 750, forecast 1950 nếu plan 1800 | BR-014 |
| AC-10 | Mua gà 200g/20k, ăn ngoài 45k | Thực chi 65k, giữ tồn | BR-010,022 |
| AC-11 | Gà 200g chưa mua cho bữa đổi ăn ngoài | Nhu cầu bữa về 0 | BR-011–013 |
| AC-12 | Nhu cầu 350g, tồn khả dụng 100g | Mua 250g, không trừ trùng | BR-011,022 |
| AC-13 | Đi chợ T4/CN, phạm vi không chồng | Nhu cầu phân bổ đúng | BR-011 |
| AC-14 | Món ngoài không rõ calo | Cho lưu chưa biết, không coi 0 | BR-013,014 |
| AC-15 | Sửa gram recipe cá nhân | Không đổi recipe gốc/người khác | BR-012 |
| AC-16 | Tăng ca, bỏ tập | Giữ log, không ép bù | BR-021 |
| AC-17 | Plank và push-up | Giây/reps đúng | BR-016 |
| AC-18 | Ngày nghỉ | Không áp dụng | BR-019 |
| AC-19 | AI lỗi giữa cập nhật | Không lưu nửa chừng | BR-023 |
| AC-20 | B truy cập hồ sơ A | Từ chối | BR-024 |
| AC-21 | Ảnh sai hoặc thiếu quyền | Placeholder | BR-025 |
| AC-22 | Tháng 31 ngày, qua 10, budget 2.5 triệu, chi 950k | Còn 1.55 triệu/21 ≈ 73809đ/ngày nếu làm tròn xuống | BR-010 |
| AC-23 | Pause active plan | Giữ log/task cá nhân | BR-021 |
| AC-24 | Task mới trùng draft đã preview | Kiểm tra lại trước apply | BR-008 |
| AC-25 | Sơ chế đã xong, đổi ăn ngoài | Giữ log/giao dịch, xử lý dư | BR-022 |
| AC-26 | Hết kỳ budget | Không chia 0 hay đề xuất nhịn | BR-010 |
| AC-27 | Lần lượt chọn giảm cân, tăng cân, tăng cơ | Plan phù hợp từng mục tiêu, không tái dùng deficit mặc định | BR-002–004 |
| AC-28 | PO yêu cầu user tự nhập target/thời hạn thay gợi ý | Cho nhập và kiểm tra; nếu không phù hợp thì không apply | BR-002 |
| AC-29 | Kế hoạch 6 tháng | Có chi tiết mỗi ngày từ start tới end, kể cả nghỉ; không chỉ 7 ngày | BR-004 |
| AC-30 | Chỉ duyệt workout | Chỉ thêm workout/phụ thuộc đã duyệt; phần ăn vẫn draft | BR-008 |
| AC-31 | Hai lô tồn, một lô hết hạn, một lô đã phân bổ một phần | Không tính lô hết hạn hay lượng đã giữ chỗ vào tồn khả dụng | BR-022 |
| AC-32 | Ghi mua, dùng, hủy, kiểm kê | Lịch sử và tồn đúng, không âm, thực chi không đếm lại | BR-022 |
| AC-33 | Google Calendar retry sau lỗi | Không sinh event trùng; giữ lịch nội bộ | BR-027 |
| AC-34 | Thu hồi quyền Google Calendar | Dừng sync, thông báo trạng thái, giữ lịch nội bộ | BR-027 |
| AC-35 | Web thay task, Mobile đọc lại | Cùng dữ liệu; conflict khi sửa đồng thời | BR-029 |
| AC-36 | Tắt notification | Không gửi loại đã tắt; không gửi trùng | BR-027 |
| AC-37 | Weekly Check-in có đề xuất đổi plan | Preview, chưa duyệt không thay đổi lịch; giữ log | BR-026 |

Chi tiết test data, error, API và ngưỡng an toàn cần Phase 2.
