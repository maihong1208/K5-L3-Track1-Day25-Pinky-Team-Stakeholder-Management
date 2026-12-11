# Bài 1 · Sơ đồ stakeholder và chiến lược

> Nộp 1 ảnh hoặc 1 trang. Cá nhân liệt kê ít nhất 6 stakeholder, sau đó nhóm thống nhất.

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | Giữ hài lòng: **Trưởng khoa CNTT**, **Phòng Đào tạo** | Quản lý chặt: **Giảng viên hướng dẫn**, **Sinh viên lớp 2022** |
| **Ảnh hưởng thấp** | Theo dõi: **Cộng đồng sinh viên**, **Đơn vị công nghệ thông tin** | Thông tin đầy đủ: **Khoa Học máy & Kỹ thuật phần mềm**, **Gia đình sinh viên** |

## Đánh giá và chiến lược

Ghi ít nhất 6 người; xác định Top 2 Champion và Top 2 người thận trọng hoặc Blocker khi có, và hành động cụ thể cho những người quan trọng. Ghi rõ nhãn Champion hoặc thận trọng / Blocker; người không nằm trong bảng có thể ghi ngắn thái độ và được/mất cạnh tên trong ma trận.

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| **Giảng viên hướng dẫn** | Quản lý chặt · Champion 1 | Được: Giảm thời gian chấm bài, tập trung dạy học; Mất: Mất quyền kiểm soát toàn bộ quy trình chấm | Agent có thể bỏ sót yêu cầu cụ thể của môn học, không khớp với tiêu chí chấm của giảng viên | Mời giảng viên định nghĩa 5 tiêu chí chấm bắt buộc (rubric) và chấm bộ test đầu tuần | **Tuần 1** (trước khi mở pilot) |
| **Sinh viên lớp 2022** | Quản lý chặt · Champion 2 | Được: Học nhanh hơn, nhận phản hồi tức thì; Mất: Nghiện AI, không tự suy nghĩ sâu | Agent trả lời sai, cheat, hoặc phụ thuộc quá mức mà không học được | Cùng sinh viên thiết lập "Allowed use cases" (ví dụ: chỉ dùng để giải thích, không dùng để viết bài hoàn chỉnh) | **Tuần 2** (khi pilot bắt đầu) |
| **Trưởng khoa CNTT** | Giữ hài lòng · Thận trọng 1 | Được: Nâng cấp uy tín khoa, số liệu học tập tốt; Mất: Trách nhiệm pháp lý nếu agent sai về quy chuẩn đào tạo | Agent có thể vi phạm quy trình đào tạo, gây tranh cãi về công bằng | Gửi sơ đồ quy trình agent, báo cáo thử nghiệm, xin phê duyệt "sandbox" trước khi mở rộng | **Tuần 1** (trước pilot) |
| **Phòng Đào tạo** | Giữ hài lòng · Thận trọng 2 | Được: Thu thập dữ liệu học tập tự động; Mất: Thêm chi phí giám sát, thay đổi quy trình | Agent không đáp ứng chuẩn accreditation, gây rủi ro chất lượng | Lập KPI theo dõi: tỷ lệ submit đúng mục, thời gian chấm trung bình, tỷ lệ tuân thủ quy tắc | **Tuần 3** (sau pilot 2 tuần) |
| **Đơn vị công nghệ thông tin** | Theo dõi · Trung lập | Được: Hệ thống tích hợp sẵn, ít sửa đổi infra; Mất: Việc vận hành thêm nếu agent lỗi | Agent gâyOverload server, bảo mật dữ liệu sinh viên | Gửi infra diagram, IAM policy, khóa review bảo mật trước deploy | **Tuần 4** (trước deploy production) |
| **Gia đình sinh viên** | Thông tin đầy đủ · Trung lập | Được: Con học tốt hơn; Mất: Không biết con đang dùng AI như thế nào | Gia đình lo con phụ thuộc AI, không tự chủ | Báo cáo tháng cho phụ huynh: "Sinh viên dùng agent 2-3 lần/tuần, chủ yếu để giải thích bài tập" | **Mỗi tháng 1 lần** |

---

### Chiến lược tóm tắt

| Nhóm | Chiến lược chính | Hành động cụ thể |
| --- | --- | --- |
| **Quản lý chặt** | Cùng định nghĩa ranh giới, gắn KPI | Workshop rubric, Allowed use cases, test suite |
| **Giữ hài lòng** | Báo cáo minh bạch, xin phê duyệt sandbox | Bản ghi quy trình, báo cáo thử nghiệm, KPI hàng tháng |
| **Theo dõi** | Tự động cập nhật trạng thái | Dashboard infra health, alert khi overload |
| **Thông tin đầy đủ** | Tin tức ngắn, tần suất thấp | Báo cáo tháng, FAQ cho phụ huynh |