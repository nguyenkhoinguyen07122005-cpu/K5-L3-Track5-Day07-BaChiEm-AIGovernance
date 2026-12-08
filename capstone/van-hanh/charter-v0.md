# Charter quản trị dữ liệu CaseCo · v0 · Nhóm BaChiEm

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–6 từ fork Ngày 6, kể cả phần sửa theo phản hồi Checkpoint 1. Ngày 7 điền mục "Quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

- **Danh mục và ưu tiên:** [danh mục](../khung-ai/danh-muc-ai.csv) có 10 hệ thống AI (4 là shadow AI) và 4 quy tắc viết tay; 4 hệ thống AI có tác động cao là A05, A08, A10, A11. Ưu tiên quản trị DriverFast (A10) vì ảnh hưởng cơ hội việc làm của ứng viên và có 4 trong 11 rủi ro của [sổ rủi ro](../../ngay-07/risk-register.csv), đều từ 15 điểm trở lên. Riêng trợ lý lập trình shadow (A11) có điểm rủi ro cao nhất (20) nên dừng dùng ngay và đổi mọi chuỗi kết nối đã lộ trong 24 giờ.
- **Kiểm soát dữ liệu Ngày 3–6 được dùng lại** ([vòng đời AI](../../ngay-07/vong-doi.csv)): định hình có K6 (cơ sở pháp lý, đồng ý) và K7 (DPIA); dữ liệu có K1 (catalog, lineage), K2 (chất lượng), K3 (phân loại trường), K4 (truy cập), K6 và K8 (yêu cầu của chủ thể); xây dựng có K1 và K3; giám sát có K8; thu hồi có K5 (lưu giữ, tiêu hủy). Không kiểm soát cũ nào phủ giai đoạn kiểm định và triển khai.
- **Kiểm soát mới riêng cho AI:** M1 kiểm định độ chính xác và công bằng theo quy tắc bốn phần năm, ở giai đoạn kiểm định và giám sát; M2 bảo đảm con người có quyền xem xét, đảo đề xuất của AI và ứng viên được thông báo, khiếu nại, ở giai đoạn triển khai và giám sát.
- **Bắt buộc có datasheet:** không tập dữ liệu nào được dùng để huấn luyện khi chưa có datasheet đủ 7 mục, được Trưởng phòng Tuyển dụng tài xế (với DriverFast; hệ thống khác là owner trong danh mục) và Trưởng phòng Pháp chế duyệt. [Datasheet của DriverFast](../../ngay-07/datasheet.md) hiện kết luận `CHUA_DUNG_DUOC`; chỉ xem xét lại khi đạt Y5 và Y6.
- **Thuộc tính giữ riêng để kiểm định:** `gioi_tinh`, `tuoi`, `hon_nhan` và `khu_vuc` ở `KIEM_DINH`, không vào mô hình ([quyết định thuộc tính](../../ngay-07/quyet-dinh-thuoc-tinh.csv)). Mô hình chỉ nhận `loai_xe`, `so_vi_pham`, `diem_bai_test`.
- **Bốn yêu cầu kiểm được theo nguyên tắc AI của OECD** ([chi tiết](../../ngay-07/yeu-cau-kiem-duoc.csv)):

| Mã | Chỉ số | Ngưỡng | Owner | Nhịp kiểm |
|---|---|---|---|---|
| Y1 | Tỷ số tỷ lệ được đề xuất duyệt của từng nhóm so với nhóm cao nhất | ≥ 0,8 ở mọi nhóm giới tính, tuổi, khu vực | Trưởng phòng Tuyển dụng | Mỗi phiên bản |
| Y2 | Tỷ lệ ứng viên bị từ chối nhận đủ lý do, thông tin có AI tham gia và cách khiếu nại | 100% trong 3 ngày làm việc | Trưởng phòng Tuyển dụng | Hằng tháng |
| Y3 | Mức giảm của tỷ lệ khớp với kết quả chấm lại độc lập so với lúc kiểm định | ≤ 5 điểm phần trăm | Giám đốc Vận hành | Hằng tháng |
| Y4 | Tỷ lệ đề xuất từ chối có người xem xét; tỷ lệ khiếu nại được trả lời đúng hạn | 100%; trong 5 ngày làm việc | Trưởng phòng Tuyển dụng | Hằng tháng |
