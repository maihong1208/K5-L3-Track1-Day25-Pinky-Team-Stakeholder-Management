# Bài 3 · Thiết kế AI team

### Kiến trúc tổ chức và Team Topologies

- **Giai đoạn dự án:** **Phát triển MVP & mở Pilot có kiểm soát** (thử nghiệm 4 tuần với 50 sinh viên lớp K2022 trên 2–3 lớp học phần lý thuyết).
- **Kiến trúc đội ngũ:** **Tập trung (Centralized AI Team)**
  - *Nhu cầu phối hợp:* Đội ngũ hiện có 3 thành viên (PM, Kỹ sư AI/ML, Full-stack) phải liên tục tinh chỉnh prompt, giao diện trích dẫn nguồn và bộ kiểm thử rubric theo phản hồi từng tuần nên cần ngồi chung một nhóm để chốt thay đổi nhanh.
  - *Lợi ích của mô hình:* Thống nhất một chuẩn đánh giá độ khớp rubric (≥90%), dùng chung pipeline học liệu và kiểm soát tập trung quy trình ẩn danh dữ liệu sinh viên trước khi tích hợp hạ tầng trường.
  - *Hạn chế cần quản lý:* Mô hình tập trung dễ trở thành nút thắt cổ chai khi mở rộng sang nhiều môn học khác nhau và dễ thiếu chiều sâu đặc thù từng bộ môn; nhóm quản lý bằng lịch làm việc hằng tuần với 3 giảng viên hướng dẫn và xây dựng công cụ tự cấu hình Rubric Checklist.
- **Loại team theo Team Topologies:** **Stream-aligned team**
  - *Lý do phù hợp:* Ở quy mô MVP/pilot, một nhóm đa chức năng đi xuyên suốt dòng giá trị học tập giúp rút ngắn tối đa thời gian từ lúc nhận phản hồi giảng viên/sinh viên đến lúc cập nhật bản sửa, chưa cần tách đội Platform riêng tốn chi phí phối hợp.
  - *Mục tiêu team sở hữu:* **Đầu ra** là trải nghiệm hỏi đáp ôn tập có trích dẫn giáo trình gốc và phản hồi bài tự luyện đạt ≥90% khớp rubric; **Phạm vi trách nhiệm** bao trọn luồng end-to-end từ tiếp nhận học liệu chuẩn của giảng viên → xử lý RAG/prompt & giao diện chat → đo lường chất lượng hằng tuần → vận hành an toàn và tạm dừng khi có sự cố.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    subgraph Current["Đội ngũ hiện có (3 người)"]
        PM["PM · Chu Mai Hồng (Có)"]
        AI["Kỹ sư AI/ML · Võ Thị Phương Nhung (Có)"]
        FE["Full-stack Engineer · Phạm Việt Hưng (Có)"]
    end

    subgraph GapNow["Đang thiếu hiện tại (Cần cho Pilot)"]
        Infra["Kỹ sư Hạ tầng / DevOps (Thiếu - Ưu tiên 1)"]
        QA["Kỹ sư QA / AI Eval (Thiếu - Ưu tiên 2)"]
    end

    subgraph Gap6M["Cần bổ sung trong 6 tháng"]
        UX["Product Designer (Cần sau 6 tháng - Ưu tiên 3)"]
        DE["Data Engineer (Cần sau 6 tháng)"]
    end

    subgraph Users["Stakeholder phối hợp trực tiếp"]
        GV["Giảng viên hướng dẫn (Nguồn học liệu & Rubric)"]
        SV["Sinh viên pilot K2022 (50 người dùng)"]
        IT["Trung tâm CNTT & Bảo mật"]
    end

    PM -->|"Thống nhất rubric & KPI"| GV
    GV -->|"Nghiệm thu 20 ca test & phản hồi"| AI
    AI -->|"RAG, Prompt & Eval"| FE
    FE -->|"Chat UI & Trích dẫn nguồn"| SV
    Infra -.->|"CI/CD, SSO & Bảo mật"| IT
    Infra -.->|"Tự động hóa deploy"| FE
    QA -.->|"Kiểm thử edge cases rubric"| AI
    UX -.->|"Chuẩn hóa UI/UX mở rộng"| FE
    DE -.->|"Data pipeline & Analytics"| AI
```

| Vai trò | Hiện tại (Có / Thiếu) | Sau 6 tháng (Nhu cầu) | Trách nhiệm chính trong dự án |
| --- | --- | --- | --- |
| **Product Manager (Trưởng nhóm)** | **Có** (Chu Mai Hồng) | Duy trì 1 người | Điều phối roadmap, làm việc với giảng viên/khoa, định nghĩa KPI pilot và quản lý rủi ro RACI |
| **Kỹ sư AI/ML** | **Có** (Võ Thị Phương Nhung) | Cần thêm 1 người hỗ trợ RAG nâng cao | Thiết kế prompt/RAG trích dẫn học liệu, xây dựng bộ kiểm thử rubric tự động, theo dõi chất lượng model |
| **Full-stack Engineer** | **Có** (Phạm Việt Hưng) | Duy trì 1 người | Phát triển Chat UI, giao diện Rubric Checklist, API backend, kết nối Auth/LMS và thu thập log phản hồi |
| **Kỹ sư Hạ tầng (Infra/DevOps)** | **Thiếu** | Cần 1 người chuyên trách | Thiết lập CI/CD tự động, tích hợp Auth SSO, giám sát tải hệ thống và đáp ứng yêu cầu bảo mật của IT trường |
| **Kỹ sư QA / AI Eval** | **Thiếu** | Cần 1 người (tăng quy mô bộ test đa môn) | Xây dựng test suite kiểm tra edge cases theo rubric, kiểm chứng chống lách luật ("làm bài hộ") |
| **Product Designer (UI/UX)** | Chưa cấp bách (FE kiêm nhiệm MVP) | **Cần bổ sung 1 người** | Thiết kế lại luồng trải nghiệm học tập, chuẩn hóa Design System và khả năng tiếp cận khi mở rộng toàn khoa |
| **Data Engineer** | Chưa cấp bách | **Cần bổ sung 1 người** | Xây dựng pipeline lưu trữ log học tập ẩn danh, dashboard phân tích hành vi tự học và A/B testing |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí & Thời điểm cần | Hình thức bổ sung | Lý do xếp ở thứ tự này |
| :---: | --- | --- | --- |
| **1** | **Kỹ sư Hạ tầng (Infra/DevOps)**<br>*(Cần ngay hiện tại / trong 30 ngày)* | **Tự tuyển** | Điểm nghẽn trực tiếp hiện nay là deploy còn thủ công, chưa hoàn tất Auth SSO và phải vượt qua vòng review bảo mật của Trung tâm CNTT trước khi mở rộng từ 50 lên 500 sinh viên. Cần tự tuyển để nắm kiến trúc bảo mật và vận hành lâu dài trước tiên. |
| **2** | **Kỹ sư QA / AI Eval**<br>*(Cần trong giai đoạn Pilot 1–3 tháng)* | **Hợp tác** *(bán thời gian cùng trợ giảng/cộng tác viên chuyên môn)* | Sau khi có pipeline CI/CD tự động từ vị trí số 1, nhóm cần mở rộng nhanh bộ kiểm thử từ 20 bài mẫu lên nhiều dạng bài góc cạnh. Khối lượng tập trung theo đợt mở môn nên hợp tác bán thời gian giúp sát chuyên môn môn học và tối ưu ngân sách. |
| **3** | **Product Designer (UI/UX)**<br>*(Cần trong 6 tháng tới khi mở rộng)* | **Thuê ngoài** *(hợp đồng ngắn hạn 2–3 tháng)* | Giao diện chat MVP hiện tại đã đủ dùng cho 50 sinh viên pilot; việc tối ưu UI/UX diện rộng chỉ thực sự mang lại giá trị sau khi chất lượng phản hồi AI và hạ tầng bảo mật (vị trí 1 & 2) đã được chứng minh. Thuê ngoài theo gói giúp có chuyên môn thiết kế cao mà không tăng định biên cố định. |
