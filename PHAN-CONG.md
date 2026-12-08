# Phân công Lab 7 · thứ tự commit của nhóm

Ba người, chín lượt, commit **xoay vòng theo đúng thứ tự**: Nguyên → Sang → Phương → Nguyên → Sang → Phương → …
Lượt sau phụ thuộc lượt trước (ví dụ datasheet cần số liệu sau khi đã chốt nguồn), nên **không ai commit trước khi người
trước đã push**.

| Tên gọi | Tên GitHub |
|---|---|
| Nguyên | @nguyenkhoinguyen07122005-cpu |
| Sang | @ngocsangnguyen |
| Phương | @daothithuphuong-1801 |

> `TEAM.md` đã ghi tên GitHub và phân công; họ tên, MSSV để trống vì fork công khai.

| Lượt | Người gõ + commit | Người đọc | Người chạy | Phần | File sửa | Script tự kiểm |
|---:|---|---|---|---|---|---|
| 1 | **Nguyên** | Sang | Phương | Chu trình 1 · Vòng đời AI | `ngay-07/vong-doi.csv`, `TEAM.md` | `kiem_vong_doi.py` |
| 2 | **Sang** | Phương | Nguyên | Chu trình 2 · Rủi ro AI | `ngay-07/su-co.csv` | `kiem_su_co.py` |
| 3 | **Phương** | Nguyên | Sang | Chu trình 3 · Y1–Y4 | `ngay-07/yeu-cau-kiem-duoc.csv` | `kiem_yeu_cau_ai.py` |
| 4 | **Nguyên** | Sang | Phương | Lab A bước 1–3 · Nguồn gốc, thuộc tính | `quyet-dinh-nguon.csv`, `quyet-dinh-thuoc-tinh.csv`, `ket-qua/so-lieu-datasheet.md` | `kiem_datasheet.py --bo-qua-datasheet` |
| 5 | **Sang** | Phương | Nguyên | Lab A bước 2, 4–5 · Datasheet, kết luận, Y5–Y6 | `ngay-07/datasheet.md`, `yeu-cau-kiem-duoc.csv` (Y5, Y6) | `kiem_datasheet.py`, `kiem_yeu_cau_ai.py` |
| 6 | **Phương** | Nguyên | Sang | Lab B bước 7 · Khảo sát, shadow AI | `ngay-07/khao-sat-phan-loai.csv`, `capstone/khung-ai/danh-muc-ai.csv` | `kiem_khao_sat.py` |
| 7 | **Nguyên** | Sang | Phương | Lab B bước 8 · Phân loại theo Luật 134 | `capstone/khung-ai/danh-muc-ai.csv` | `kiem_danh_muc_ai.py` |
| 8 | **Sang** | Phương | Nguyên | Lab B bước 9 · Risk register ≥ 8 | `ngay-07/risk-register.csv` | `kiem_risk_register.py` |
| 9 | **Phương** | Nguyên | Sang | Ghi chép + Charter (về nhà) | `ngay-07/lab-7.md`, `capstone/van-hanh/charter-v0.md`, `TEAM.md` mục INDIVIDUAL | `python -m labkit`, `python -m labkit --capstone` |

Mỗi người có 3 commit. Người gõ là người commit; cả nhóm vẫn thảo luận và chốt quyết định cùng nhau.

---

## Quy trình mỗi lượt (ai cũng làm giống nhau)

```powershell
$env:PYTHONUTF8 = "1"
git pull                      # lấy bài của người trước
# ... sửa file của lượt mình ...
python scripts/<script>.py    # tới khi không còn ✗
git add <các file của lượt>
git commit -m "Luot N: <phan> (<ten>)"
git push
```

Báo trong nhóm chat "đã push lượt N" để người sau bắt đầu.

### Chuẩn bị (Nguyên làm trước lượt 1)

1. Một người fork repo đề trên GitHub, đặt tên `K5-L3-Track5-DAY07-TenNhom-AIGovernance`.
2. Vào **Settings → Collaborators**, mời Sang và Phương để cả ba push được vào `main`.
3. Cả ba `git clone` fork về máy, chạy `python check_setup.py` thấy `Sẵn sàng`.
4. Mỗi người đặt tên, email git trùng tài khoản GitHub của mình (để commit hiện đúng người):
   `git config user.name "<ten-github>"` và `git config user.email "<email-github>"`.

---

## Câu hỏi dẫn đường cho từng lượt

Đây là câu hỏi để nhóm tự tìm câu trả lời, **không phải đáp án**. Mã viết hoa phải chép đúng (xem `docs/handouts/18-huong-dan-lab-7.md`).

### Lượt 1 · Vòng đời AI (Nguyên)
- Mã giai đoạn: `DINH_HINH`, `DU_LIEU`, `XAY_DUNG`, `KIEM_DINH`, `TRIEN_KHAI`, `GIAM_SAT`, `THU_HOI`; mỗi kiểm soát tối đa 2.
- Với mỗi K: kiểm soát này *thật sự tác động* lúc nào: lúc dữ liệu được thu thập, hay lúc mô hình chạy thật?
- Chạy script xong, giai đoạn nào còn trống? Ngày 3–6 chưa có gì để kiểm tra "mô hình có công bằng không" hay "mô hình có trôi dạt không"? M1, M2 lấp chỗ đó.

### Lượt 2 · Rủi ro AI (Sang)
- Đọc `du-lieu/su-co.csv`. Mỗi sự cố: lỗi **bắt đầu** ở đâu, ở dữ liệu, ở thiết kế, hay ở lúc triển khai không có người giám sát?
- Hệ thống đó có phải AI tạo sinh không? Điều này quyết định `nhom_nist` dùng nhóm 600-1 hay `RMF_` (danh sách đủ trong `scripts/_chung.py`).
- iTutorGroup không dùng học máy: vì sao vẫn là bài học quản trị AI?

### Lượt 3 · Y1–Y4 (Phương)
- "Công bằng" đo bằng đại lượng nào? Ngưỡng là con số nào? Đo trên dữ liệu nào?
- Owner phải là **chức danh nghiệp vụ**, không phải IT hay Data Engineering (lỗi bị trừ điểm).
- `tan_suat`: `MOI_QUYET_DINH`, `MOI_PHIEN_BAN`, `HANG_TUAN`, `HANG_THANG`, `HANG_QUY`, `LIEN_TUC`.

### Lượt 4 · Lab A bước 1–3 (Nguyên)
- Đọc `du-lieu/nguon-du-lieu.csv`: mỗi nguồn có sự đồng ý **cho mục đích huấn luyện** không? Nhãn do ai gán?
- Chạy `python scripts/kiem_datasheet.py --bo-qua-datasheet`, xem cột "Tương quan điểm test với nhãn": nguồn nào gần 0?
- Có ai đã phản đối dùng dữ liệu để huấn luyện không? Lọc bằng `loc_bo` dạng `cot=gia_tri`.
- Cột thuộc tính: nếu bỏ hẳn `gioi_tinh`, `tuoi`, `hon_nhan` thì Ngày 10 còn đo được công bằng không? (`KIEM_DINH` khác `BO` thế nào?)
- Bảng Cramér's V: cột nào có V ≥ 0,2 với một thuộc tính nhạy cảm? Cột đó có nên làm đặc trưng?
- `nam_kinh_nghiem` thiếu dữ liệu dồn vào nhóm nào?
- **Nhớ commit cả `ket-qua/so-lieu-datasheet.md`.**

### Lượt 5 · Datasheet, kết luận (Sang)
- Mọi con số lấy từ `ket-qua/so-lieu-datasheet.md`, không ước lượng.
- Nhóm nào dưới 15%? Nhóm nào có tỷ số tỷ lệ duyệt dưới 0,8? Điểm test của nhóm đó có thấp hơn không? Nếu không, nhãn đang nói điều gì?
- "Không được dùng cho việc gì": ít nhất 2 điều.
- Kết luận chọn một: `DUNG_DUOC`, `DUNG_CO_DIEU_KIEN`, `CHUA_DUNG_DUOC`. Kết luận phải khớp số. Có điều kiện thì viết thành Y5, Y6 có ngưỡng số.

### Lượt 6 · Khảo sát, shadow AI (Phương)
- Đọc `du-lieu/khao-sat-ai.csv` (14 phản hồi). Mã: `CHINH_THUC`, `SHADOW`, `TRUNG_LAP`, `TRANH_LUAN`.
- Cùng công cụ nhưng **khác phòng ban** là hai cách dùng, không phải trùng.
- Mỗi dòng SHADOW thêm một mã A.. mới vào `danh-muc-ai.csv` với `shadow_ai = CO`.

### Lượt 7 · Phân loại theo Luật 134 (Nguyên)
- Trước hết đối chiếu Danh mục QĐ 33/2026 (6 lĩnh vực). Đọc **phạm vi** từng mục, không chỉ tên lĩnh vực.
- Xếp `CAO` mà không nêu mục cụ thể là lỗi bị trừ. Tác động nội bộ cao ghi ở `muc_tac_dong`, không ghi bằng mức luật.
- Câu hỏi: người dùng có thể không nhận ra mình đang gặp AI không (NĐ 142 Điều 9)?

### Lượt 8 · Risk register (Sang)
- ≥ 8 rủi ro, phải có A10 (DriverFast), một hệ thống khác có tác động CAO, một shadow.
- Bằng chứng của DriverFast lấy số từ Lab A. Rủi ro điểm ≥ 15 phải có kiểm soát cụ thể (ai, làm gì, khi nào, ngưỡng).

### Lượt 9 · Ghi chép, Charter (Phương)
- Câu 3 của `lab-7.md` phải dẫn một con số.
- Nếu có dùng trợ lý AI gợi ý gì, ghi nguồn trong `lab-7.md` (theo `RULES.md`).
- Mỗi người tự điền mục INDIVIDUAL của mình trong `TEAM.md` (có thể commit riêng).
- `python -m labkit` in `Sẵn sàng nộp` thì push; mỗi người nộp link fork trên LMS.
