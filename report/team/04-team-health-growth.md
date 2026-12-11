# Bài 4 · Team Health & Growth Plan

## Hiện trạng

*Thang điểm 1–5 (chi tiết phiếu chấm cá nhân tại [04-diem-ca-nhan.md](../working/04-diem-ca-nhan.md)). Thứ tự điểm: Chu Mai Hồng (PM), Võ Thị Phương Nhung (AI/ML), Phạm Việt Hưng (Full-stack).*

| Khía cạnh | Điểm từng người | Trung bình | Thấp – cao | Ghi chú & quan sát thực tế |
| --- | :---: | :---: | :---: | --- |
| **Chất lượng AI** | 4, 3, 4 | **3.7** | **3–4** *(lệch 1)* | Kiểm thử nội bộ 20 bài mẫu đạt 85% khớp tiêu chí nháp và có trích dẫn giáo trình, nhưng Kỹ sư AI chấm thận trọng (3) vì chưa đo trên câu hỏi thực tế của 50 sinh viên. |
| **Tiến độ** | 4, 3, 1 | **2.7** | **1–4** *(lệch 3)* | Giao diện demo MVP đã chạy được, nhưng còn chờ giảng viên chốt 5 tiêu chí rubric cuối và Full-stack chưa hoàn tất tích hợp Auth SSO / hồ sơ bảo mật với IT. |
| **Tinh thần team** | 4, 4, 3 | **3.7** | **3–4** *(lệch 1)* | 2 thành viên thoải mái trao đổi hằng ngày, nhưng 1 thành viên kỹ thuật còn e ngại báo sớm khối lượng phát sinh ở tầng hạ tầng vì sợ ảnh hưởng lịch mở pilot. |
| **Tốc độ ra sản phẩm** | 3, 3, 2 | **2.7** | **2–3** *(lệch 1)* | Chưa có pipeline CI/CD và kiểm thử rubric tự động nên mỗi lần chỉnh sửa prompt hoặc giao diện phải deploy và rà lại thủ công trên staging. |

- **Chỗ lệch điểm lớn nhất & điều nhóm rút ra:** **Tiến độ (khoảng `1–4`, chênh 3 điểm)** — PM đánh giá lạc quan (4) dựa trên phần giao diện chat đã demo được, trong khi Full-stack Engineer chấm thấp (1) do đang gánh các đầu việc ngầm bắt buộc trước ngày mở lớp (ẩn danh dữ liệu sinh viên, nối Auth SSO và chuẩn bị review bảo mật IT) nhưng chưa đưa vào bảng theo dõi chung. Nhóm rút ra cần gộp cả điều kiện sư phạm (rubric) lẫn điều kiện kỹ thuật – bảo mật vào chung một checklist mở pilot và duy trì nhịp báo trở ngại sớm mà không quy trách nhiệm.

## Kế hoạch 30 ngày

| Ưu tiên cần cải thiện | Việc thực hiện cụ thể trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành (sau 30 ngày) |
| --- | --- | --- | --- |
| **1. Đồng bộ mốc mở pilot & nêu trở ngại sớm** *(xử lý độ lệch Tiến độ & Tinh thần)* | Lập checklist *"Ready for Pilot"* gồm cả rubric giảng viên và hạng mục Auth SSO/ẩn danh dữ liệu; tổ chức rà trở ngại (blocker check-in) 15 phút mỗi Thứ Hai & Thứ Năm. | **Chu Mai Hồng** (PM) phối hợp **Phạm Việt Hưng** (Full-stack) | 3 giảng viên ký duyệt 5 tiêu chí rubric; luồng SSO & ẩn danh dữ liệu qua vòng review của IT trên staging; 100% trở ngại nêu ra có người xử lý trong 48 giờ. |
| **2. Tự động hóa kiểm thử rubric & deploy staging** *(cải thiện Tốc độ ra sản phẩm)* | Thiết lập GitHub Actions tự động chạy bộ 20 bài kiểm thử chuẩn khi sửa prompt/code (cảnh báo nếu khớp <90%) và script tự động đẩy bản build lên staging. | **Võ Thị Phương Nhung** (Kỹ sư AI/ML) & **Phạm Việt Hưng** (Full-stack) | Pipeline CI tự động xuất báo cáo độ khớp rubric trên mỗi Pull Request; thời gian đưa một bản sửa từ commit lên môi trường staging giảm xuống dưới 15 phút. |
| **3. Đo lường chất lượng từ dữ liệu dùng thật** *(kiểm chứng Chất lượng AI)* | Gắn nút phản hồi nhanh dưới mỗi câu trả lời của agent; phỏng vấn ngắn 5 sinh viên/tuần và mời giảng viên chấm mẫu ngẫu nhiên 20 lượt hỏi thật/tuần để tinh chỉnh prompt. | **Chu Mai Hồng** (PM) | Thực hiện đủ **4 buổi phỏng vấn/tháng** (20 lượt sinh viên); có báo cáo chỉ số hằng tuần và tỷ lệ phản hồi đạt chuẩn rubric duy trì **≥90%** ở tuần thứ 4. |

### Phát triển năng lực và bổ sung nguồn lực

- **Năng lực cần nâng cho một vai trò (Competency Framework):** **Product Manager (Chu Mai Hồng)** trên trục **Business**, nâng từ mức hiện tại **L1 (AI Literate)** lên mục tiêu **L2 (AI Practitioner)** thông qua hoạt động cụ thể trong 30 ngày: thiết kế và vận hành phép đo tỷ lệ phản hồi đạt chuẩn rubric mà giảng viên không phải đính chính, theo dõi tỷ lệ sử dụng hợp lệ của 50 sinh viên và lập báo cáo chứng minh hiệu quả thử nghiệm trình Trưởng khoa.
- **Vị trí cần tuyển hoặc hỗ trợ:** **Kỹ sư Hạ tầng & Bảo mật (Infra / DevOps Engineer)** *(Tự tuyển — khớp ưu tiên số 1 tại Bài 3)* nhằm tiếp nhận mảng CI/CD, giám sát tải và chuẩn hóa bảo mật SSO/IAM đang gây quá tải cho Full-stack Engineer, giúp đội sẵn sàng mở rộng an toàn từ 50 lên 500 sinh viên sau giai đoạn pilot.
