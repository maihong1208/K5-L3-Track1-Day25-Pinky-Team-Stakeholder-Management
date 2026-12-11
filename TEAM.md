# Thông tin nhóm

- **Tên nhóm** · Pinky
- **Trưởng nhóm** · Chu Mai Hồng ([maihong1208](https://github.com/maihong1208))
- **Dự án** · StudyBuddy AI — agent hỗ trợ sinh viên ôn tập, giải thích bài có trích dẫn giáo trình gốc và phản hồi bài tự luyện theo rubric của giảng viên.
- **Giai đoạn hiện tại** · Phát triển MVP (đã kiểm thử nội bộ 20 bài mẫu đạt 85% khớp tiêu chí nháp) và chuẩn bị mở pilot có kiểm soát trong 4 tuần với 50 sinh viên.
- **Repo chung** · [Pinky Team Stakeholder Management](https://github.com/maihong1208/K5-L3-Track1-Day25-Pinky-Team-Stakeholder-Management)

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
| ---: | --- | --- | --- | --- |
| 1 | Chu Mai Hồng | 2A202603377 | Trưởng nhóm | Product Management, Stakeholder Management, Pitch/RACI |
| 2 | Võ Thị Phương Nhung | 2A202603918 | Kỹ sư AI/ML | Agent design, Prompt engineering, LLM evaluation |
| 3 | Phạm Việt Hưng | 2A202603370 | Full-stack Engineer | Frontend chat UI, Backend API, Integration |

## Sử dụng AI

Khai báo theo [quy tắc dùng AI](RULES.md#sử-dụng-ai).

| Công cụ | Dùng vào việc gì | Nhóm đã kiểm tra thế nào |
| --- | --- | --- |
| Claude (Sonnet) | Gợi ý cấu trúc pitch kết luận trước, ma trận stakeholder, RACI và khung thiết kế AI team | Đối chiếu lại với lý thuyết Team Topologies, quy tắc RACI (đúng 1 A, ≥1 R, việc nội bộ thuộc team) và viết lại theo bối cảnh 3 thành viên thực tế của dự án StudyBuddy AI |
| ChatGPT (GPT-4o) | Phác thảo sơ đồ Mermaid và gợi ý khung chỉ số đánh giá (eval/KPI) | Kiểm tra cú pháp Mermaid, tách rõ số liệu test nội bộ (20 bài mẫu) với giả định/kế hoạch đo trong pilot 50 sinh viên |
| Cursor | Hỗ trợ viết prompt template và bộ kiểm thử rubric cho agent | Chạy đối chiếu thủ công trên 20 bài mẫu của môn học trước khi đưa vào báo cáo |
| Codex / Gemini | Rà soát định dạng Markdown, kiểm tra tính nhất quán giữa `TEAM.md` và 4 bài báo cáo | Đối chiếu họ tên, MSSV, vai trò phân công, điểm Team Health của 3 thành viên và kiểm tra toàn bộ liên kết trong repo |

## INDIVIDUAL · Đóng góp cá nhân

### ChuMaiHong-2A202603377

- **Đóng góp** · Điều phối nhóm, xác định và phân loại ma trận stakeholder, viết pitch kết luận trước cho Giảng viên hướng dẫn, xây dựng bảng RACI và tổng hợp rà soát Bài 1–4.
- **Sản phẩm liên quan** · [Bài 1 · Ma trận stakeholder](report/team/01-stakeholder.md), [Bài 2 · Pitch và RACI](report/team/02-pitch-raci.md), [Phiếu pitch cá nhân](report/working/02-pitch-ca-nhan.md) và `TEAM.md`.
- **Điều đã học** · Phân biệt Champion với nhóm Thận trọng/Blocker dựa trên cả trục ảnh hưởng và thái độ; viết pitch đưa đề xuất lên đầu; dùng RACI để tách rõ người chuẩn bị hồ sơ/kỹ thuật trong team (R) với người có thẩm quyền phê duyệt cuối (A).

### VoThiPhuongNhung-2A202603918

- **Đóng góp** · Thiết kế kiến trúc đội ngũ AI giai đoạn pilot, vẽ sơ đồ Mermaid vai trò hiện có và còn thiếu, lập thứ tự bổ sung 3 vị trí ưu tiên và tổng hợp điểm Team Health & kế hoạch 30 ngày.
- **Sản phẩm liên quan** · [Bài 3 · Thiết kế AI team](report/team/03-ai-team.md), [Bài 4 · Team Health & Growth Plan](report/team/04-team-health-growth.md) và [Phiếu điểm Team Health](report/working/04-diem-ca-nhan.md).
- **Điều đã học** · Vận dụng mô hình Stream-aligned của Team Topologies cho đội nhỏ giai đoạn pilot và xếp thứ tự bổ sung nhân sự gắn trực tiếp với điểm nghẽn triển khai thực tế.

### PhamVietHung-2A202603370

- **Đóng góp** · Phân tích luồng trải nghiệm giao diện chat và tích hợp Auth/LMS, đóng góp phương án kỹ thuật "Rubric Checklist" cho phần trả lời phản biện của giảng viên, rà soát trách nhiệm kỹ thuật trong RACI và tham gia chấm Team Health.
- **Sản phẩm liên quan** · [Bài 2 · Phản biện & RACI](report/team/02-pitch-raci.md), [Bài 3 · Sơ đồ và vai trò Full-stack Engineer](report/team/03-ai-team.md#sơ-đồ-và-vai-trò) và [Phiếu điểm Team Health](report/working/04-diem-ca-nhan.md).
- **Điều đã học** · Thiết kế giao diện chat có trích dẫn nguồn học liệu giúp giảm rủi ro sinh viên phụ thuộc thụ động vào AI, đồng thời hiểu tầm quan trọng của việc đồng bộ timeline kỹ thuật (Auth/CI-CD) với kỳ vọng sản phẩm.
