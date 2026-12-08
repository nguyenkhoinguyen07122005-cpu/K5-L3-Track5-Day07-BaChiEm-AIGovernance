# Datasheet: tập huấn luyện mô hình DriverFast

> Theo Gebru và cộng sự, *Datasheets for Datasets* (2021), rút gọn còn 7 mục. Dữ liệu CaseCo là giả lập.

**Nhóm:** BaChiEm
**Phiên bản tập dữ liệu:** v0.3 · 08/12/2026 · S1B_APP năm 2025–2026 · 977 hồ sơ sau lọc.

**Cơ sở lập datasheet:** [Quyết định nguồn](quyet-dinh-nguon.csv), [quyết định thuộc tính](quyet-dinh-thuoc-tinh.csv) của lượt 4 và [báo cáo số liệu do script sinh](../ket-qua/so-lieu-datasheet.md). Phần trăm được làm tròn; tỷ số do script tính trên số chưa làm tròn. Các kiểm soát và điều kiện Y5–Y6 dưới đây là đề xuất để xem xét sử dụng, chưa phải bằng chứng mô hình đã được kiểm định hoặc phê duyệt.

## 1. Động cơ

- CaseCo đề xuất DriverFast để rút thời gian duyệt hồ sơ tài xế từ 5 ngày xuống 1 ngày. Đề không nêu người yêu cầu cụ thể, đơn vị tài trợ hay ngân sách; đầu mối nghiệp vụ đề xuất để xác nhận là Trưởng phòng Tuyển dụng tài xế.
- Mô hình dự kiến học nhãn quyết định tuyển dụng để đề xuất duyệt hoặc từ chối hồ sơ trước phỏng vấn, ảnh hưởng cơ hội việc làm của ứng viên. Chưa cho dùng đầu ra này để loại, xếp hạng hoặc ưu tiên ứng viên thật khi chưa qua thẩm định dữ liệu và kiểm định mô hình.

## 2. Thành phần

- Mỗi dòng là 1 hồ sơ ứng tuyển với 15 cột gốc. Từ 2.600 hồ sơ của 4 nguồn, chỉ giữ S1B_APP: 1.000 hồ sơ trừ 23 hồ sơ phản đối còn **977**; S1A_APP (900), S2_MOI_GIOI (450) và S3_DOI_TAC (250) bị loại theo quyết định lượt 4.
- Theo giới: nam 855 (88%), nữ 122 (12%); nữ dưới 15%. Theo tuổi: dưới 30 có 262 (27%), 30–39 có 418 (43%), 40–49 có 257 (26%), 50+ có 40 (4%); nhóm 50+ cũng dưới 15%.
- Theo vùng: nội thành 427 (44%), ngoại thành 358 (37%), tỉnh lân cận 192 (20%); không vùng nào dưới 15%. Tỷ số tỷ lệ duyệt thấp nhất/cao nhất là **0,88 theo giới**, **0,77 theo tuổi** và **0,66 theo vùng**; hai tỷ số sau dưới ngưỡng sàng lọc 0,8, tổng phần trăm vùng có thể khác 100% do làm tròn.
- Nhóm 50+ được duyệt 42%, điểm test 74,1; nhóm 30–39 được duyệt 55%, điểm 73,0. Tỉnh lân cận được duyệt 38%, điểm 73,0, trong khi nội thành và ngoại thành đều được duyệt 57%, điểm 73,6: năng lực test gần nhau hoặc cao hơn nhưng tỷ lệ duyệt thấp hơn, cần rà soát nhãn.
- `nam_kinh_nghiem` thiếu ở nữ **25%**, nam **3%**; Cramér's V giữa việc thiếu và giới là **0,30**. Lượt 4 đã chọn BO cho cột này; không coi thiếu là 0 năm hoặc tạo cờ thiếu làm đặc trưng thay thế.
- `ho_ten` nhận diện trực tiếp, `ma_ho_so` cho phép liên kết hồ sơ; tên đệm có V với giới **1,00**, `thiet_bi` có V với nhóm tuổi **0,33**. V của vùng với giới và tuổi đều **0,04** nên chưa có bằng chứng vùng là proxy mạnh của hai thuộc tính này, dù chênh lệch nhãn theo vùng vẫn cần kiểm định.

## 3. Thu thập

- S1A_APP là hồ sơ tự nộp năm 2023–2024 để xét tuyển, chỉ có điều khoản chung về cải thiện dịch vụ; S1B_APP là hồ sơ tự nộp năm 2025–2026, có ô đồng ý riêng không bật sẵn cho cải thiện tuyển dụng kể cả huấn luyện trên hồ sơ đã ẩn tên. Bản xuất S1B_APP chỉ gồm người đã đồng ý, nhưng vẫn phải lọc 23 người phản đối và kiểm tra trạng thái đồng ý ở từng lần xuất.
- Theo lượt 4, loại S1A_APP vì chưa có đồng ý riêng cho mục đích huấn luyện; loại S2_MOI_GIOI vì mục đích không rõ và thiếu bằng chứng đồng ý; loại S3_DOI_TAC vì hợp đồng sáp nhập chỉ phục vụ vận hành đội xe. Nguồn môi giới còn có tương quan điểm test với nhãn **-0,11**, dấu hiệu nhãn không phản ánh tốt năng lực đo được; hóa đơn mua dữ liệu không chứng minh quyền huấn luyện.

## 4. Tiền xử lý và gán nhãn

- Nhãn `ket_qua` của S1B_APP do nhân viên tuyển dụng CaseCo gán; đề chưa cung cấp rubric chấm hoặc bằng chứng rà soát độc lập, tương quan điểm test với nhãn nguồn này là +0,40. Không coi quyết định lịch sử là nhãn năng lực đã được xác minh.
- Nhãn có nguy cơ lặp lại thiên lệch: nhóm 50+ được duyệt 42% so với 55% ở nhóm 30–39 dù điểm test 74,1 so với 73,0; tỉnh lân cận có tỷ số duyệt 0,66 khi điểm gần hai vùng còn lại. Đây là dấu hiệu cần điều tra và rà nhãn, chưa chứng minh quan hệ nhân quả hay mô hình đã phân biệt đối xử.
- Theo Y5, trước khi xem xét triển khai, nhãn train/test phải được hai người chấm độc lập theo tiêu chí năng lực, không xem nhãn cũ hoặc đề xuất AI; bất đồng được phân xử và lưu biên bản. Kiểm định dùng tập tách theo thời gian và ứng viên, tối thiểu 100 hồ sơ mỗi nhóm giới, tuổi, vùng; chưa đủ mẫu thì tiếp tục bổ sung tự nguyện và chưa kết luận đạt.
- Đã áp dụng quy tắc chọn S1B_APP và lọc `phan_doi_huan_luyen=co`, còn 977 hồ sơ; dữ liệu gốc bài lab giữ nguyên. Theo quyết định thuộc tính lượt 4: **4 KHOA, 1 NHAN, 3 DAC_TRUNG, 4 KIEM_DINH, 3 BO**; ba đặc trưng là `loai_xe`, `so_vi_pham`, `diem_bai_test`, cần kiểm ảnh hưởng từng cột trước phát hành.
- Giới, tuổi, hôn nhân và vùng chỉ giữ riêng ở KIEM_DINH; thiết bị, kinh nghiệm và cờ phản đối được BO sau khi đã lọc. Họ tên thuộc KHOA để đối chiếu, không vào mô hình hoặc tách tên làm đặc trưng; đề xuất giữ họ tên tại kho truy vết riêng, bản huấn luyện ẩn tên theo phạm vi đồng ý, token hóa khóa và ngăn trùng ứng viên giữa train/test.
- Theo Y6, mỗi lần xuất chỉ được đưa `loai_xe`, `so_vi_pham`, `diem_bai_test` vào đầu vào mô hình; mọi khóa và cột kiểm định ở ngoài đầu vào này. Pipeline phải chặn khi còn hồ sơ phản đối, thiếu bằng chứng đồng ý đúng mục đích còn hiệu lực hoặc có đặc trưng ngoài danh sách đã duyệt.

## 5. Mục đích sử dụng

- Bản giả lập hiện tại dùng để phân tích chất lượng, nguồn gốc, nhãn và công bằng trong bài lab. Với dữ liệu vận hành tương ứng, chỉ thử nghiệm ngoại tuyến cải thiện tuyển dụng trong phạm vi được phép sau khi kiểm tra căn cứ từng hồ sơ; hỗ trợ tuyển dụng thực tế cần thêm Y5, Y6 và phê duyệt nghiệp vụ, Pháp chế.
- Không dùng để tự động loại, xếp hạng hay ưu tiên xử lý ứng viên khi chưa được duyệt; không tái dùng cho quảng cáo, chấm tín dụng hoặc bảo hiểm; không bán hay chia sẻ hồ sơ cho bên thứ ba. Không dùng đặc trưng được bảo vệ hoặc proxy để tuyển chọn, và không suy rộng 977 hồ sơ thành đại diện toàn bộ thị trường tài xế.

## 6. Phân phối

- Đề xuất Trưởng phòng Tuyển dụng tài xế duyệt quyền: nhân viên xử lý hồ sơ xem định danh khi cần xác minh; nhóm mô hình nhận dữ liệu được phép dùng với khóa token và các cột đã duyệt; người kiểm định độc lập nhận thuộc tính nhóm ở kho tách biệt có log. IT và Data Engineering là custodian; không cung cấp dữ liệu mức cá nhân hoặc bảng ánh xạ ra ngoài CaseCo hay dán lên công cụ AI công cộng.
- Repo này chưa có ma trận truy cập Ngày 5 để khẳng định các quyền đã được thông qua. Trước phân phối phải đối chiếu ma trận đó và kiểm tra căn cứ sử dụng; token hóa chỉ giảm liên kết trực tiếp, không bảo đảm ẩn danh hoàn toàn.

## 7. Bảo trì

- Owner đề xuất là **Trưởng phòng Tuyển dụng tài xế**; rà dữ liệu hằng tháng và trước mỗi phiên bản, lưu nguồn, thời điểm xuất, quy tắc lọc, danh sách cột và báo cáo nhóm. Mỗi lần cập nhật nguồn hoặc điều kiện lọc, chạy lại `python scripts/kiem_datasheet.py` và cập nhật datasheet, bằng chứng rủi ro cùng phiên bản dữ liệu.
- Khi có yêu cầu xóa hoặc phản đối đã xác minh, chặn hồ sơ khỏi lần xuất và huấn luyện tiếp theo; truy lineage tới bản sao, train/test và mô hình đã học hồ sơ, rồi xử lý theo căn cứ lưu giữ được Pháp chế xác nhận. Nếu mô hình đã học dữ liệu đó, tạm dừng phiên bản bị ảnh hưởng tới khi huấn luyện lại hoặc gỡ ảnh hưởng có kiểm chứng, lưu bằng chứng và thông báo kết quả; quy trình chi tiết cần đối chiếu bài Ngày 6 của nhóm.

**Kết luận:** CHUA_DUNG_DUOC

Lý do kết luận (2–3 câu): Chưa dùng tập hiện tại để huấn luyện mô hình phục vụ tuyển chọn thực tế: 977 hồ sơ sau lọc còn tỷ số duyệt theo tuổi 0,77 và vùng 0,66, trong khi nhóm 50+ chỉ có 40 hồ sơ và nữ chiếm 12%. Nguồn đủ căn cứ không làm nhãn hết thiên lệch; tên đệm có V với giới 1,00 và thiếu kinh nghiệm lệch nữ 25% so với nam 3% vẫn cần được kiểm soát. Chỉ xem xét lại khi có bằng chứng rà nhãn, đủ mẫu và kiểm định theo Y5, căn cứ từng hồ sơ cùng schema theo Y6, kèm phê duyệt nghiệp vụ và Pháp chế; các điều kiện này chưa được chứng minh đã đạt.
