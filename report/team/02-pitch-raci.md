# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- **Stakeholder chính:** **Giảng viên hướng dẫn** (3 giảng viên phụ trách các lớp học phần lý thuyết tham gia thử nghiệm — người cung cấp học liệu/rubric và trực tiếp chịu trách nhiệm chất lượng giảng dạy trên lớp).
- **Mối lo cốt lõi:** Lo ngại StudyBuddy AI phản hồi bỏ sót yêu cầu đặc thù của môn học hoặc lệch tiêu chí chấm (rubric), dẫn đến việc sinh viên ôn tập sai trọng tâm và giảng viên phải tốn thêm thời gian đính chính, ảnh hưởng trực tiếp đến chất lượng đầu ra của học phần.

## Pitch của nhóm · tối đa nửa trang

> **Đề xuất:** Nhóm đề xuất triển khai thử nghiệm có kiểm soát StudyBuddy AI trong **4 tuần** cho **50 sinh viên lớp K2022** ở chế độ *"gợi ý ôn tập & đối chiếu bài tự luyện có trích dẫn giáo trình"*, sau khi cùng Giảng viên hướng dẫn khóa cứng **5 tiêu chí bắt buộc (rubric)** trước ngày mở lớp.
>
> **Lý do:** (1) Giảng viên nắm rõ các lỗi sai đặc thù của môn học nên việc đồng thiết kế rubric ngay từ đầu giúp agent bám sát chuẩn sư phạm thay vì suy đoán chung chung; (2) Mọi câu trả lời của agent đều gắn liên kết trực tiếp về trang slide/giáo trình gốc và chặn chế độ làm bài hộ, giúp giảm tải câu hỏi lặp lại mà không làm sinh viên ỷ lại.
>
> **Bằng chứng & kế hoạch đo:** Trên bộ **20 bài tự luyện mẫu** đo nội bộ ở giai đoạn MVP (nguồn: ngân hàng bài ôn tập cũ của môn học), agent hiện đạt **85% mức khớp tiêu chí nháp** và 100% phản hồi trích dẫn đúng mục tài liệu. Trong 4 tuần pilot, nhóm sẽ đo hằng tuần trên dữ liệu dùng thật: (a) tỷ lệ phản hồi đạt chuẩn khi giảng viên chấm kiểm tra ngẫu nhiên 20 lượt hỏi/tuần (mục tiêu **≥90%**), và (b) mức giảm số câu hỏi cơ bản lặp lại gửi về giảng viên/trợ giảng.
>
> **Việc cần quyết định:** Xin **Giảng viên hướng dẫn** phê duyệt danh sách 5 tiêu chí rubric bắt buộc, xác nhận kết quả nghiệm thu bộ 20 bài kiểm thử chuẩn (chỉ mở lớp khi đạt ≥90%) và đồng ý cho phép mở pilot trên 2 lớp học phần lý thuyết **trước Thứ Sáu Tuần 1**.

### Phản biện và phản hồi

- **Phản biện có khả năng gặp:** *"Nếu sinh viên hỏi các bài tập có yêu cầu đặc thù của môn (như quy ước trình bày báo cáo riêng hoặc ràng buộc cân bằng số liệu) mà agent bỏ sót tiêu chí quan trọng khiến cả lớp làm sai theo thì xử lý thế nào?"*
- **Câu trả lời của nhóm:** Nhóm cung cấp giao diện **Rubric Checklist** để giảng viên cấu hình các mục bắt buộc phải kiểm tra cho từng chủ đề trước khi mở bài. Trước giờ mở pilot, giảng viên trực tiếp chấm nghiệm thu bộ **20 ca kiểm thử góc cạnh (edge cases)** — nếu độ khớp dưới 90%, nhóm tinh chỉnh lại prompt/tài liệu tham chiếu và kiểm thử lại cho tới khi đạt. Trong suốt pilot, nếu phát hiện lỗi sai kiến thức cốt lõi ở bất kỳ tiêu chí bắt buộc nào, nhóm cam kết tạm dừng agent của học phần đó trong vòng **30 phút** để rà soát và cập nhật bộ test.

## RACI · 5–6 dòng

*Quy ước:* **R** = Người thực hiện · **A** = Người chịu trách nhiệm cuối (mỗi dòng đúng 1 A, AI không là A) · **C** = Tham vấn trước khi chốt · **I** = Thông báo sau khi có kết quả. *(Nhóm đã tách bạch việc nội bộ do team chịu trách nhiệm A với các quyết định thuộc thẩm quyền phê duyệt của stakeholder và cần xác nhận với họ).*

| STT | Công việc / Quyết định | R (Thực hiện) | A (Chịu trách nhiệm cuối) | C (Tham vấn trước) | I (Thông báo sau) |
| ---: | --- | --- | --- | --- | --- |
| 1 | Xây dựng giao diện Rubric Checklist & hiển thị trích dẫn học liệu | Full-stack Engineer (Phạm Việt Hưng) | Trưởng nhóm / PM (Chu Mai Hồng) | Kỹ sư AI/ML (Võ Thị Phương Nhung), Giảng viên hướng dẫn | Nhóm sinh viên pilot K2022 |
| 2 | Thiết lập bộ 20 bài kiểm thử chuẩn và đo độ khớp rubric | Kỹ sư AI/ML (Võ Thị Phương Nhung) | Trưởng nhóm / PM (Chu Mai Hồng) | Giảng viên hướng dẫn | Full-stack Engineer (Phạm Việt Hưng) |
| 3 | Theo dõi chỉ số pilot hằng tuần và tổng hợp báo cáo đánh giá | Kỹ sư AI/ML (Võ Thị Phương Nhung), Full-stack Engineer (Phạm Việt Hưng) | Trưởng nhóm / PM (Chu Mai Hồng) | Giảng viên hướng dẫn | Trưởng khoa CNTT, Phòng Đào tạo |
| 4 | Nghiệm thu 5 tiêu chí rubric bắt buộc & duyệt mở pilot tại lớp học phần | Trưởng nhóm / PM (Chu Mai Hồng) *(chuẩn bị hồ sơ & bản test)* | **Giảng viên hướng dẫn** *(thẩm quyền lớp phụ trách)* | Kỹ sư AI/ML (Võ Thị Phương Nhung) | Trưởng khoa CNTT, Nhóm sinh viên pilot K2022 |
| 5 | **Tạm dừng hệ thống** khi phát hiện lỗi sai kiến thức/bảo mật nghiêm trọng | Kỹ sư AI/ML (Võ Thị Phương Nhung), Full-stack Engineer (Phạm Việt Hưng) | **Trưởng nhóm / PM (Chu Mai Hồng)** | Giảng viên hướng dẫn | Trưởng khoa CNTT, Trung tâm CNTT (IT), Nhóm sinh viên pilot |
| 6 | **Xin quyết định dùng chính thức** sau giai đoạn thử nghiệm | Trưởng nhóm / PM (Chu Mai Hồng) *(lập hồ sơ tổng kết pilot)* | **Trưởng khoa CNTT** *(thẩm quyền phê duyệt cấp Khoa)* | Giảng viên hướng dẫn, Phòng Đào tạo, Trung tâm CNTT & Bảo mật | Kỹ sư AI/ML, Full-stack Engineer, Sinh viên toàn khoa |

---

*Hoạt động cá nhân trong buổi:* Pitch 3 câu cho các stakeholder khác xem tại [phiếu nháp pitch cá nhân](../working/02-pitch-ca-nhan.md).
