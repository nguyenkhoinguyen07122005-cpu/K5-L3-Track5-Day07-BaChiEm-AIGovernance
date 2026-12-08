# TEAM · Track 5 · Day 07

- **Tên nhóm** BaChiEm
- **Lớp** L3
- **Nhóm đọc chéo datasheet của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @nguyenkhoinguyen07122005-cpu |Nguyễn Khôi Nguyên |2A202603453 | Lượt 1 (Chu trình 1, vòng đời AI) · Lượt 4 (Lab A bước 1–3: nguồn gốc, thuộc tính) · Lượt 7 (Lab B bước 8: phân loại theo Luật 134) |
| 2 | @ngocsangnguyen |Nguyễn Ngọc Sang |2A202603444 | Lượt 2 (Chu trình 2, rủi ro AI) · Lượt 5 (Lab A bước 2, 4–5: datasheet, kết luận, Y5–Y6) · Lượt 8 (Lab B bước 9: risk register) |
| 3 | @daothithuphuong-1801 |Đào Thị Thu Phương |2A202603457 | Lượt 3 (Chu trình 3, Y1–Y4) · Lượt 6 (Lab B bước 7: khảo sát, shadow AI) · Lượt 9 (ghi chép lab-7.md, mục Quản trị AI của Charter) |

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · vòng đời AI | @nguyenkhoinguyen07122005-cpu | @ngocsangnguyen | @daothithuphuong-1801 |
| Chu trình 2 · rủi ro AI | @ngocsangnguyen | @daothithuphuong-1801 | @nguyenkhoinguyen07122005-cpu |
| Chu trình 3 · yêu cầu kiểm được | @daothithuphuong-1801 | @nguyenkhoinguyen07122005-cpu | @ngocsangnguyen |
| Lab 7 | @nguyenkhoinguyen07122005-cpu (lượt 4, 7) · @ngocsangnguyen (lượt 5, 8) · @daothithuphuong-1801 (lượt 6, 9) | @ngocsangnguyen (lượt 4, 7) · @daothithuphuong-1801 (lượt 5, 8) · @nguyenkhoinguyen07122005-cpu (lượt 6, 9) | @daothithuphuong-1801 (lượt 4, 7) · @nguyenkhoinguyen07122005-cpu (lượt 5, 8) · @ngocsangnguyen (lượt 6, 9) |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @nguyenkhoinguyen07122005-cpu

- Việc đã làm: Lập fork, bảng phân công và hướng dẫn cho nhóm. Gõ và commit 3 lượt: lượt 1 vòng đời AI (đặt K1–K8, thêm M1 kiểm định công bằng theo quy tắc bốn phần năm và M2 quyền con người đảo đề xuất); lượt 4 chọn nguồn (giữ S1B_APP, lọc 23 hồ sơ đã phản đối, còn 977 hồ sơ) và quyết định 15 cột (giữ giới tính, tuổi, hôn nhân, khu vực ở KIEM_DINH; bỏ thiet_bi và nam_kinh_nghiem vì là biến đại diện); lượt 7 phân loại 10 hệ thống AI theo Luật 134, NĐ 142 và QĐ 33/2026.
- Điều học được: Mình nhận ra rằng quản trị dữ liệu tốt chưa đồng nghĩa với quản trị AI tốt: cần kiểm định và giám sát mô hình, kiểm tra cả những biến đại diện có thể gây thiên lệch, đồng thời không được nhầm lẫn giữa mức rủi ro theo luật và tác động thực tế của AI lên con người.

### @ngocsangnguyen

- Việc đã làm: Phân tích 6 sự cố ở lượt 2, xác định loại rủi ro, giai đoạn phát sinh và kiểm soát cần có. Ở lượt 5, viết datasheet dựa trên 977 hồ sơ sau lọc, kết luận CHUA_DUNG_DUOC và xây dựng Y5–Y6 có chỉ số, ngưỡng, owner, tần suất kiểm tra. Ở lượt 8, lập 11 rủi ro trên 8 hệ thống, bao gồm DriverFast và cả 4 công cụ shadow; đối chiếu bằng chứng, người chịu trách nhiệm và kiểm soát với danh mục hệ thống. Số liệu và hình thức được đối chiếu bằng các script của bài lab.
- Điều học được: Mình nhận ra rằng bỏ giới tính khỏi đầu vào chưa đủ để mô hình hết thiên lệch: tên đệm có Cramér's V với giới là 1,00, còn tỷ số duyệt theo tuổi và khu vực chỉ đạt 0,77 và 0,66. Vì vậy cần kiểm tra cả nhãn lịch sử và biến đại diện, giữ thuộc tính nhạy cảm riêng để kiểm định, đồng thời chuyển nguyên tắc công bằng và quyền riêng tư thành yêu cầu đo được có người chịu trách nhiệm.

### @daothithuphuong-1801

- Việc đã làm: Phụ trách và commit 3 lượt, Lượt 3: chuyển 4 nguyên tắc mơ hồ thành Y1–Y4 có chỉ số, ngưỡng, owner và nhịp kiểm, ví dụ tỷ số duyệt giữa các nhóm ≥ 0,8 và 100% đề xuất từ chối phải có người xem xét. Lượt 6: lập danh mục A01–A14 gồm 10 hệ thống AI và 4 quy tắc viết tay; phân loại 14 phản hồi khảo sát thành 7 chính thức, 4 shadow AI, 2 trùng lặp và 1 còn tranh luận. Lượt 9: tổng hợp kết quả của nhóm vào `lab-7.md` và viết mục Quản trị AI của Charter.
- Điều học được: Mình nhận ra rằng một nguyên tắc như "công bằng" chỉ kiểm được khi nói rõ đo cái gì, bao nhiêu là đạt và ai chịu trách nhiệm. Phần khảo sát cho mình thấy rủi ro AI không chỉ nằm ở hệ thống lớn: một tiện ích lập trình chưa ai duyệt có thể làm lộ chuỗi kết nối cơ sở dữ liệu và có điểm rủi ro cao nhất trong sổ rủi ro (20). Mình cũng hiểu rằng quy tắc viết tay như loại hồ sơ trên 60 tuổi không phải AI nhưng vẫn có thể phân biệt đối xử, nên vẫn cần ghi vào danh mục và rà soát.
