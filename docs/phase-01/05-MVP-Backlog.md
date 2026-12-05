# 05 — MVP Scope & Product Backlog
v0.2 | Phạm vi PO đã duyệt; thứ tự phát triển đề xuất

## MVP v1.0
- Ba mục tiêu giảm cân, tăng cân, tăng cơ; target/thời hạn linh hoạt; gợi ý hợp lý và nhập thủ công.
- Health Plan 9 phần chi tiết toàn thời hạn; review toàn bộ hoặc từng phần; không ghi lịch trước xác nhận.
- Web và Mobile; tài khoản, hồ sơ, Calendar nội bộ, Google Calendar, Daily Timeline, Weekly Calendar, CRUD task.
- Thực đơn cụ thể có ảnh/công thức, đổi món/tính gram, ăn ngoài, log, ngân sách, shopping tùy ngày.
- Pantry đầy đủ: tồn theo lô, nhập/xuất, hạn dùng, điều chỉnh và phân bổ (chi tiết đề xuất).
- Workout, dụng cụ/chi phí, ảnh/hiệp/lần, tiến độ; Habit Tracker, số đo, notifications và Weekly Check-in.
- Dữ liệu và media đã kiểm tra, bảo mật, validator, nghiệm thu.

## Epic
| Epic | Phạm vi BR | Điều kiện hoàn thành | Phụ thuộc |
|---|---|---|---|
| EP-01 Foundation | 001,002,024,029 | Hồ sơ, mục tiêu, quyền, nền tảng Web/Mobile | — |
| EP-02 Calendar | 005–008,021,027 | CRUD, timeline, lưới, Google Calendar, xung đột | EP-01 |
| EP-03 Content & Nutrition | 003,009,012,025 | Danh mục, ảnh, tính toán kiểm chứng | EP-01 |
| EP-04 Meal & Pantry | 010–014,022 | Ăn ngoài, tồn kho, mua/dùng/hủy, chi phí riêng | EP-02,03 |
| EP-05 Workout | 015–017,021 | Hướng dẫn, log, dời/bỏ qua | EP-02,03 |
| EP-06 AI Health Plan | 004,008,020,023 | Toàn thời hạn, validator, duyệt phần hoặc toàn bộ | EP-01–05; habit cơ bản |
| EP-07 Progress & Notifications | 018,019,026,027 | Habit, số đo, check-in, thông báo | EP-01,02; hoàn thiện sau EP-06 |
| EP-08 Release | 023–025,029 | E2E trên Web/Mobile, đồng bộ, bảo mật, backup | EP-01–07 |
| EP-09 Improvements | 028 | Sau nghiệm thu MVP | EP-08 |

## Release gate
Ba mục tiêu hoạt động; mọi ngày thuộc thời hạn có kế hoạch chi tiết; thay đổi tương lai giữ log và không sinh trùng; duyệt từng phần đúng phụ thuộc; Pantry không âm hoặc đếm trùng; tách thực chi và giá trị tiêu thụ; Google Calendar xử lý lỗi/quyền/xung đột; Web/Mobile nhất quán; notification có kiểm soát; weekly check-in có preview; kiểm thử dữ liệu, an toàn, quyền truy cập và media.

Sau MVP đề xuất: nhận diện ảnh, wearable, gợi ý địa điểm, coaching nâng cao, gamification. Không dời các tính năng PO đã duyệt ra khỏi MVP. Chưa ước lượng deadline vì chưa biết nguồn lực.
