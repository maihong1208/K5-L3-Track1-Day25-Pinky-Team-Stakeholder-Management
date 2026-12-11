# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.

- **Giai đoạn dự án:** **Pilot / Thử nghiệm** (MVP, 50 sinh viên, 3 lớp học lý thuyết)
- **Kiến trúc:** **Tập trung** (team AI chung) — **lý do:** Team nhỏ (3 người), cần thống nhất cách đánh giá, prompt, infra để kiểm soát chất lượng agent trong giai đoạn pilot. Nhúng sẽ tạo sự phân tán, khó theo dõi KPI đồng nhất.
- **Loại team theo Team Topologies:** **Stream-aligned** — **mục tiêu team sở hữu:** Sở hữu quy trình từ "nguồn dữ liệu sinh viên → agent response → phản hồi giảng viên → cải thiện agent" (end-to-end pipeline), đảm bảo agent hoạt động an toàn, chất lượng đúng tiêu chí chấm.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    subgraph Team AI (3 người)
        PM["PM (Trưởng nhóm)"]
        AI["Kỹ sư AI/ML"]
        FE["Full-stack Engineer"]
    end

    subgraph Stakeholder
        Lecturer["Giảng viên hướng dẫn (3 người)"]
        Student["Sinh viên (50 người)"]
        Dept["Trưởng khoa / Phòng Đào tạo"]
        IT["IT Infra"]
    end

    PM -->|Định nghĩa rubric, KPI, UX testing| Lecturer
    AI -->|Prompt, Eval, Fine-tune| Lecturer
    FE -->|Chat UI, API, Integration, UX feedback| Student
    Lecturer -->|Chấm test, Feedback| AI
    Student -->|Feedback, Usage| FE
    Dept -->|Approval, KPI| PM
    IT -->|Infra, Security| AI
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| **Product Manager** | Có | Có | Định nghĩa roadmap, KPI, stakeholder alignment, UX testing, ưu tiên feature |
| **Kỹ sư AI/ML** | Có | Cần thêm 1 người Senior | Prompt engineering, Eval framework, Fine-tune model, Monitoring |
| **Full-stack Engineer** | Có | Có | Chat UI, API gateway, Auth, Integration LMS, UX feedback collection |
| **Kỹ sư Hạ tầng (Infra/DevOps)** | Thiếu | Cần 1 người | Deploy CI/CD, Scaling, Observability, Security |
| **Kỹ sư QA / Test Engineer** | Thiếu | Cần 1 người | Automated test suite, Rubric validation, Edge case testing |
| **Product Designer** | Thiếu | Cần 1 người (6 tháng) | UI/UX nâng cao, Design system, Accessibility |
| **Data Engineer** | Thiếu | Cần 1 người (6 tháng) | Data pipeline, Logging, Analytics, A/B test framework |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| --- | --- | --- | --- |
| **1** | Kỹ sư Hạ tầng (Infra/DevOps) | **Tự tuyển** | Pilot sắp mở rộng 500 sinh viên, cần CI/CD auto-deploy, monitoring, security audit. Thuê ngoài tốn thời gian onboarding, phải tự triển khai infra sẵn sàng. |
| **2** | Kỹ sư QA / Test Engineer | **Hợp tác (bán thời gian)** | Cần test suite rubric tự động, nhưng workload không đủ 100% trong 3 tháng đầu. Hợp tác với partner testing sau giờ hành chính tối ưu chi phí. |
| **3** | Product Designer | **Thuê ngoài (contract 3 tháng)** | Cần redesign UI sau pilot, team hiện tại tập trung user testing. Thuê ngoài contract ngắn hạn để lấy chuyên môn thiết kế cao, không cần full-time ngay. |