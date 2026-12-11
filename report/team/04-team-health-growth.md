# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Dùng [phiếu nháp](../working/04-diem-ca-nhan.md) nếu cần.

## Hiện trạng

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | --- | --- | --- |
| **Chất lượng AI** | 3.5 | 2–5 | Chưa đo trên dữ liệu thật (pilot chỉ dùng 20 bài test), accuracy 85% so với rubric |
| **Tiến độ** | 3.0 | 1–5 | Chờ thẩm định Giảng viên cho rubric final; FE chưa tích hợp Auth SSO |
| **Tinh thần team** | 3.5 | 2–5 | Thành viên đánh giá khác nhau về việc nêu vấn đề: 2 người sẵn sàng nói, 2 người lo ảnh hưởng tiến độ |
| **Tốc độ ra sản phẩm** | 3.5 | 2–5 | Đưa bản sửa vào môi trường thử còn chậm (CI/CD chưa auto) |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** **Tiến độ (chênh 4 điểm)** — nhóm chênh lệch về kỳ vọng release timeline: PM muốn release tuần 3, FE muốn 2 tuần sau vì Auth chưa sẵn sàng. Chỉ cần 1 sprint reconcile và 1 ngày pair programming để sync.

---

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| **Đồng bộ timeline & KPI** | Dùng OKR 30 ngày: rubric final + Auth SSO + Deploy staging. Daily standup 15 phút, Review sprint cuối tuần. | Trưởng nhóm (Trân Đỗ) | Rubric được Giảng viên ký, Auth SSO chạy trên staging, Agent deploy staging |
| **Automate Eval & Test** | Xây dựng Eval framework tự động: chấm 20 test case mỗi commit, fail build nếu accuracy <90%. | Kỹ sư AI (Minh Khôi) | CI pipeline chạy Eval tự động, báo cáo accuracy mỗi PR |
| **Tham vấn người dùng liên tục** | Mỗi tuần 1 buổi UX interview 5 sinh viên, 1 buổi Giảng viên review output. | UX Researcher (Bảo Ngọc) | 4 buổi interview/tuần, Rubric được cập nhật 2 lần theo feedback |

---

- **Một năng lực cần nâng cho một vai trò:** **Product Manager (Trân Đỗ) trên trục Business**, hướng tới L2 qua việc thiết kế và áp dụng phép đo tỷ lệ dùng thật (usage rate) + tỷ lệ submit đúng mục. Học cách viết North Star Metric, KPI dashboard, A/B test framework.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Kỹ sư Hạ tầng (Infra/DevOps)** — cần người sở hữu CI/CD, observability, security audit để scale từ 50 → 500 sinh viên. Tự tuyển full-time vì kiến thức infra hiện tại hạn chế, cần chuyên sâu.