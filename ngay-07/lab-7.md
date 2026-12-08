# Lab 7: ghi chép của nhóm

**Nhóm:** BaChiEm   **Thành viên có mặt:** @nguyenkhoinguyen07122005-cpu, @ngocsangnguyen, @daothithuphuong-1801

## Ba câu hỏi
1. Nguồn dữ liệu nào nhóm tranh luận lâu nhất trước khi quyết định? Điều gì làm nhóm chốt?

   S1A_APP là nguồn khó quyết định nhất: có 900 hồ sơ và tương quan điểm test với nhãn cao nhất trong bốn nguồn (+0,42). Nhóm vẫn chốt `LOAI` vì điều khoản "cải thiện dịch vụ" không nêu mục đích huấn luyện mô hình (`quyet-dinh-nguon.csv`). S1B_APP có tương quan gần bằng (+0,40) nhưng có ô đồng ý riêng, nên được giữ sau khi lọc 23 người phản đối, còn 977 hồ sơ.

2. Số liệu nào trong ket-qua/so-lieu-datasheet.md làm nhóm bất ngờ nhất, và nó thay đổi quyết định nào?

   Tỷ số tỷ lệ duyệt theo khu vực chỉ là 0,66: tỉnh lân cận được duyệt 38%, hai vùng còn lại 57%, dù điểm test gần như nhau (73,0 và 73,6). Vì vậy `khu_vuc` được để ở `KIEM_DINH`, không làm đặc trưng. Cùng với tỷ số 0,77 theo tuổi, số này dẫn tới kết luận `CHUA_DUNG_DUOC` trong `datasheet.md`.

3. Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không? Dẫn một con số để trả lời.

   Không. Tên đệm có Cramér's V với giới tính là **1,00**, nên còn `ho_ten` trong đầu vào là mô hình đoán được giới. Việc trống `nam_kinh_nghiem` cũng mang thông tin về giới (nữ 25%, nam 3%, V = 0,30). Nhãn cũng lệch: nữ được duyệt 48% so với nam 54%, dù điểm test cao hơn (75,4 so với 73,2). Vì vậy `gioi_tinh` được giữ riêng ở `KIEM_DINH` để còn đo được chênh lệch.

4. Hệ thống nào có mức theo luật (NĐ 142) khác xa tác động nội bộ? Mục nào của Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được?

   A05, A08, A10 và A11 đều là `THAP` theo luật nhưng tác động nội bộ `CAO` (`danh-muc-ai.csv`). Mục phải đọc kỹ là VI.5 khi xếp SafeScore (A08): tên lĩnh vực là giao thông vận tải, nhưng phạm vi chỉ gồm quản lý nhà nước và dịch vụ công thuộc Bộ Xây dựng, không gồm việc doanh nghiệp tư nhân chấm điểm tài xế để xét thưởng. Các hệ thống này vẫn có kiểm soát trong `risk-register.csv` (R01–R06, R08).

## Câu hỏi nhóm mang sang Ngày 8
- DriverFast không thuộc Danh mục QĐ 33/2026 nên theo luật là THAP, dù tác động lên ứng viên là CAO. Nếu muốn đề xuất bổ sung tuyển dụng vào Danh mục (NĐ 142 Điều 7 khoản 2, Điều 8 khoản 1), cần bằng chứng gì? Nhân viên tuyển dụng có giám sát thực chất (Điều 8 khoản 2 điểm b) không?
- Khảo sát dòng 6 cho thấy phòng Tuyển dụng tài xế đang dùng DriverFast hằng ngày, trong khi datasheet kết luận tập huấn luyện `CHUA_DUNG_DUOC`. Cần tạm dừng ngay hay được dùng tiếp với điều kiện nào, và những ứng viên đã bị lọc có được xét lại không?

## Nguồn sử dụng trợ lý AI
- Trợ lý AI (Claude) lập bảng phân công và hướng dẫn quy trình cho nhóm.
- Số liệu lấy từ `ket-qua/so-lieu-datasheet.md` và các file của nhóm; hình thức được kiểm bằng script.
