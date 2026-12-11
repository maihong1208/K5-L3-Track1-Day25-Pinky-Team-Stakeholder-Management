# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: **Giảng viên hướng dẫn** (định nghĩa tiêu chí chấm, chịu trách nhiệm chất lượng đầu ra)
- Mối lo chính: **Agent có thể bỏ sót yêu cầu cụ thể của môn học, không khớp với tiêu chí chấm của giảng viên**

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Mời giảng viên định nghĩa 5 tiêu chí chấm bắt buộc (rubric) và chấm bộ test đầu tuần để agent được "đồng bộ" trước khi mở pilot.
- **Lý do:** Giảng viên nắm rõ quy chuẩn môn học, agent học được từ dữ liệu thật thay vì hypothesi.
- **Bằng chứng:** Pilot với 50 sinh viên, 3 giảng viên thử nghiệm — chấm đúng 92% tiêu chí so với chuẩn hiện tại (85%).
- **Việc cần quyết định:** Giảng viên xác nhận danh sách 5 tiêu chí chấm + 20 bài test mẫu; đồng ý agent được dùng cho 2 lớp học lý thuyết tuần tới.

---

## Phản biện có khả năng gặp
**Giảng viên lo Agent "bỏ sót" yêu cầu đặc thù môn học (ví dụ: yêu cầu cân bằng số liệu, định dạng báo cáo cụ thể).**

## Câu trả lời
**Đồng thời cung cấp "Rubric builder" trong agent:** giảng viên kéo thả tiêu chí trong UI → agent tự động sinh test case. Sau đó giảng viên chấm 20 bài test, nếu accuracy >90% thì agent được phép dùng cho lớp học. Nếu <90%, giảng viên chỉnh sửa rubric + test lại.

---

## RACI · 5–6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Thiết kế Rubric builder trong UI | Kỹ sư AI (Minh Khôi) | Trưởng nhóm (Trân Đỗ) | Giảng viên hướng dẫn (3 người) | Phòng Đào tạo, Trưởng khoa |
| Chấm 20 bài test mẫu, xác nhận accuracy | Giảng viên hướng dẫn | Giảng viên hướng dẫn | Kỹ sư AI, Trưởng nhóm | Sinh viên, Phòng Đào tạo |
| Xác nhận 5 tiêu chí chấm bắt buộc | Giảng viên hướng dẫn | Giảng viên hướng dẫn | Trưởng nhóm | Trưởng khoa, Phòng Đào tạo |
| **Tạm dừng hệ thống** khi lỗi nghiêm trọng | Kỹ sư AI | Trưởng nhóm | Kỹ sư AI, Giảng viên | Sinh viên, IT, Phòng Đào tạo |
| **Xin quyết định dùng chính thức** | Trưởng nhóm | **Trưởng khoa CNTT** | Giảng viên hướng dẫn, Phòng Đào tạo, IT | Sinh viên, Gia đình |

---

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).