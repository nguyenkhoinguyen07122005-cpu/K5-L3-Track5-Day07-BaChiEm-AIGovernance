# Hướng dẫn chi tiết từng bước · Lab 7 · Nhóm 3 người

| Tên gọi | Tên GitHub | Lượt commit |
|---|---|---|
| Nguyên | @nguyenkhoinguyen07122005-cpu | 0 (chuẩn bị), 1, 4, 7 |
| Sang | @ngocsangnguyen | 2, 5, 8 |
| Phương | @daothithuphuong-1801 | 3, 6, 9 |

File này hướng dẫn **cách làm**: mở file nào, đọc gì, điền cột nào, chạy gì, sửa lỗi ra sao, commit thế nào. Nó **không
có đáp án**. Những chỗ cần phán đoán có câu hỏi dẫn đường; cả nhóm thảo luận rồi người gõ ghi lại. Bảng tóm tắt ở
`PHAN-CONG.md`.

---

## Phần A · Quy tắc chung cho mọi lượt

### A1. Sửa CSV đúng cách
- Mở CSV bằng **VS Code** (hoặc Notepad++), **không dùng Excel**: Excel dễ làm hỏng tiếng Việt và dấu phẩy.
- Mỗi ô có dấu phẩy thì bọc trong ngoặc kép: `K3,"Phân loại trường (lớp, cơ bản hay nhạy cảm)",DU_LIEU,"Lý do, có dấu phẩy"`.
- Nhiều giá trị trong một ô thì nối bằng `;`, không có khoảng trắng thừa: `CONG_BANG;TRACH_NHIEM`.
- Xóa **hết** dấu `…` ở ô mình điền. Script coi ô còn `…` là ô trống.
- Không đổi dòng tiêu đề, không đổi thứ tự cột, không sửa gì trong `du-lieu/`.
- Owner luôn là **chức danh nghiệp vụ** (ví dụ "Trưởng phòng …"). Ghi "IT", "Data Engineering", "phòng kỹ thuật" là bị script báo ✗ và bị trừ điểm.

### A2. Đọc kết quả script
- `✗` là lỗi **phải sửa** trước khi commit.
- `!` là cảnh báo **phải đọc**. Hoặc sửa, hoặc trả lời cảnh báo đó trong cột `ly_do` hay trong datasheet.
- `✓` hoặc dòng tổng kết là đạt về hình thức. Đạt hình thức chưa chắc đúng nội dung; giảng viên chấm nội dung.

### A3. Vòng lặp mỗi lượt (PowerShell, trong thư mục fork)

```powershell
$env:PYTHONUTF8 = "1"
```

```powershell
git pull
```

Sửa file → chạy script của lượt → sửa tới khi hết `✗` → rồi:

```powershell
git status
```

```powershell
git add <các file của lượt>
```

```powershell
git commit -m "Luot N: <noi dung>"
```

```powershell
git push
```

Sau khi push, nhắn nhóm: "Đã push lượt N". Người sau **chỉ bắt đầu khi thấy tin này**.

Nếu `git push` báo bị từ chối (rejected), tức là có người push trước: chạy `git pull`, sửa xung đột nếu có, rồi push lại.

### A4. Nếu máy dùng `py` thay vì `python`
Thay `python` bằng `py` trong mọi lệnh.

---

## Phần B · Lượt 0 · Chuẩn bị (Nguyên, khoảng 10 phút, trước buổi)

1. ✓ Đã fork: https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-Day07-BaChiEm-AIGovernance
2. Trong fork: **Settings → Collaborators → Add people**, mời `ngocsangnguyen` và `daothithuphuong-1801`. Hai chị vào email, bấm **Accept invitation**.
3. **Cả ba người** làm trên máy mình:

```powershell
git clone https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-Day07-BaChiEm-AIGovernance.git
```

```powershell
cd K5-L3-Track5-Day07-BaChiEm-AIGovernance
```

```powershell
git config user.name "<ten-github-cua-minh>"
```

```powershell
git config user.email "<email-dang-ky-github-cua-minh>"
```

```powershell
$env:PYTHONUTF8 = "1"; python check_setup.py
```

   Phải thấy `Sẵn sàng`.
4. Nguyên chép `TEAM.md`, `PHAN-CONG.md`, `HUONG-DAN-CHI-TIET.md` (bản đã có tên GitHub) đè vào thư mục fork. Điền thêm **Tên nhóm**, **Lớp**, **Nhóm đọc chéo** ở đầu `TEAM.md`. Commit:

```powershell
git add TEAM.md PHAN-CONG.md HUONG-DAN-CHI-TIET.md
```

```powershell
git commit -m "Luot 0: phan cong nhom (Nguyen)"
```

```powershell
git push
```

5. Cả nhóm mở `docs/lab/huong-dan-hoc-vien-ngay-7.html` bằng trình duyệt và `docs/handouts/18-huong-dan-lab-7.md` để theo dõi cùng.

---

## Phần C · Lượt 1 · Chu trình 1 · Vòng đời AI (Nguyên gõ · Sang đọc · Phương chạy)

**File:** `ngay-07/vong-doi.csv` · **Script:** `python scripts/kiem_vong_doi.py` · **Thời gian:** 18 phút

### Bước 1. Hiểu đề (Sang đọc to)
- 8 kiểm soát K1–K8 lấy từ `du-lieu/kiem-soat.csv` (cột `ngay` cho biết nó từ Ngày 3, 4, 5 hay 6).
- 7 giai đoạn: `DINH_HINH`, `DU_LIEU`, `XAY_DUNG`, `KIEM_DINH`, `TRIEN_KHAI`, `GIAM_SAT`, `THU_HOI`. Ý nghĩa xem bảng đầu handout 18.

### Bước 2. Điền K1–K8
Mỗi dòng điền 2 cột:
- `giai_doan`: **1 hoặc tối đa 2** giai đoạn, nối bằng `;`. Chọn nơi kiểm soát **thực sự tác động**, không phải mọi nơi nó "có liên quan".
- `ly_do`: 1 câu, nói kiểm soát này làm gì ở giai đoạn đó cho DriverFast.

Câu hỏi dẫn đường cho từng kiểm soát:
- K1 catalog, lineage: lúc nào người ta cần biết "cột này từ đâu ra"?
- K2 quy tắc chất lượng: dữ liệu bẩn đi vào mô hình ở bước nào?
- K3 phân loại trường: biết trường nào nhạy cảm thì quyết định được gì?
- K4 ma trận truy cập: ai được đọc tập huấn luyện?
- K5 lưu giữ, tiêu hủy: khi mô hình ngừng dùng thì dữ liệu ra sao?
- K6 cơ sở pháp lý, sự đồng ý theo mục đích: câu hỏi "có được dùng dữ liệu này để huấn luyện không" đặt ra lúc nào?
- K7 DPIA: đánh giá tác động lên người làm trước hay sau khi quyết định dùng AI?
- K8 yêu cầu xóa, phản đối: người phản đối thì phải xử lý dữ liệu nào, mô hình nào?

### Bước 3. Chạy script (Phương)
```powershell
python scripts/kiem_vong_doi.py
```
Script in một bảng 7 giai đoạn và dòng `Giai đoạn chưa có kiểm soát nào của Ngày 3–6: …`. **Ghi lại** các giai đoạn trống đó.

### Bước 4. Điền M1, M2
- Đây là **kiểm soát mới, riêng cho AI**, Ngày 3–6 chưa có. Mỗi cái phải lấp ít nhất một giai đoạn còn trống.
- `kiem_soat`: tên cụ thể. `giai_doan`: giai đoạn trống mà nó lấp. `ly_do`: vì sao kiểm soát dữ liệu cũ không làm được việc này.
- Câu hỏi: dữ liệu "nằm yên" thì không cần kiểm tra điều gì, nhưng mô hình "ra quyết định" thì cần? (Gợi ý từ rubric: kiểm định và giám sát.) Cụ thể đo gì, ngưỡng bao nhiêu?

### Bước 5. Kiểm và commit
- Chạy lại script tới khi thấy `Kiểm soát mới đã lấp: …` và không còn `✗`.
- Phương ghi vài dòng kết quả script vào nháp để lượt 9 dùng cho `lab-7.md`.

```powershell
git add ngay-07/vong-doi.csv
```

```powershell
git commit -m "Luot 1: Chu trinh 1 vong doi AI (Nguyen)"
```

```powershell
git push
```

---

## Phần D · Lượt 2 · Chu trình 2 · Rủi ro AI (Sang gõ · Phương đọc · Nguyên chạy)

**File:** `ngay-07/su-co.csv` · **Script:** `python scripts/kiem_su_co.py` · **Thời gian:** 18 phút

### Bước 1. Đọc 6 sự cố (Phương đọc to)
Mở `du-lieu/su-co.csv`: S1 Amazon, S2 iTutorGroup, S3 Microsoft Tay, S4 Uber Tempe, S5 Air Canada, S6 Clearview AI. Đọc cột `tom_tat` của từng dòng.

### Bước 2. Điền 5 cột cho mỗi sự cố

| Cột | Điền gì | Mã hợp lệ |
|---|---|---|
| `loai_rui_ro` | 1–3 loại **chính** | `CONG_BANG`, `GIAI_THICH`, `BEN_VUNG`, `RIENG_TU`, `AN_NINH`, `AO_GIAC`, `SO_HUU_TRI_TUE`, `TRACH_NHIEM` |
| `giai_doan_goc` | **Một** giai đoạn nơi lỗi bắt đầu | 7 mã giai đoạn |
| `kiem_soat_le_ra` | Kiểm soát lẽ ra chặn được, viết cụ thể (có thể dẫn K1–K8, M1, M2) | chữ tự do |
| `nhom_nist` | Một nhóm NIST | xem bên dưới |
| `muc_luat_vn` | Mức theo Luật 134 nếu hệ thống đó ở Việt Nam | `CAO`, `TRUNG_BINH`, `THAP`, `KHONG_AP_DUNG` |

Chọn `nhom_nist` qua 2 câu hỏi:
1. Hệ thống có **tạo sinh nội dung** (viết chữ, trả lời chat, tạo ảnh) không?
   - Có → một trong 12 nhóm NIST AI 600-1: `CONFABULATION`, `DATA_PRIVACY`, `HARMFUL_BIAS`, `HUMAN_AI_CONFIG`, `INFO_INTEGRITY`, `INFO_SECURITY`, `INTELLECTUAL_PROPERTY`, `DANGEROUS_CONTENT`, `OBSCENE_CONTENT`, `VALUE_CHAIN`, `CBRN`, `ENVIRONMENTAL`.
   - Không (chấm điểm, phân loại, nhận diện, lái xe) → đặc tính AI RMF: `RMF_FAIR`, `RMF_PRIVACY`, `RMF_EXPLAINABLE`, `RMF_VALID_RELIABLE`, `RMF_SAFE`, `RMF_SECURE_RESILIENT`, `RMF_ACCOUNTABLE_TRANSPARENT`.
2. Trong nhóm đó, tên nào khớp nhất với loại rủi ro chính? Mô tả đủ nằm trong `scripts/_chung.py` (biến `NHOM_NIST`).

Chọn `muc_luat_vn`:
- Hệ thống có **học từ dữ liệu** không? Quy tắc viết tay cố định thì là `KHONG_AP_DUNG` theo Luật AI, nhưng vẫn có thể vi phạm luật khác.
- Nếu là AI: lĩnh vực của nó có thuộc một mục trong Danh mục QĐ 33/2026 (giáo dục, dân tộc và tôn giáo, y tế, ngân hàng, tố tụng, giao thông vận tải) **đúng phạm vi** không? Người dùng có thể không nhận ra mình đang nói chuyện với AI không (TRUNG_BINH)?

Câu hỏi dẫn đường:
- Lỗi bắt đầu lúc nào: lúc **chọn dữ liệu**, lúc **thiết kế bài toán**, hay lúc **đưa vào dùng mà không có người giám sát**?
- S2 iTutorGroup không dùng học máy: vì sao vẫn là bài học quản trị AI? (Thảo luận, Nguyên ghi câu trả lời vào nháp cho `lab-7.md`.)
- S5: ai chịu trách nhiệm khi chatbot nói sai?

### Bước 3. Chạy, sửa, commit
```powershell
python scripts/kiem_su_co.py
```
Đạt khi script in 2 dòng `Loại rủi ro gặp nhiều nhất` và `Giai đoạn phát sinh nhiều nhất`, không còn `✗`. Nếu có `!` "trộn nhóm AI 600-1 với AI RMF", hãy xem lại câu hỏi tạo sinh.

```powershell
git add ngay-07/su-co.csv
```

```powershell
git commit -m "Luot 2: Chu trinh 2 rui ro AI (Sang)"
```

```powershell
git push
```

---

## Phần E · Lượt 3 · Chu trình 3 · Y1–Y4 (Phương gõ · Nguyên đọc · Sang chạy)

**File:** `ngay-07/yeu-cau-kiem-duoc.csv` (chỉ dòng Y1–Y4; Y5, Y6 để nguyên cho lượt 5) · **Script:** `python scripts/kiem_yeu_cau_ai.py` · **Thời gian:** 18 phút

### Bước 1. Hiểu đề
Mỗi dòng có sẵn `nguyen_tac` (OECD) và `cau_mo_ho`. Nhiệm vụ là biến câu mơ hồ thành **yêu cầu kiểm được**: ai cũng đo được, và có ngưỡng để biết đạt hay không.

### Bước 2. Điền 6 cột cho mỗi Y1–Y4

| Cột | Viết gì | Script kiểm |
|---|---|---|
| `yeu_cau` | Một câu về **hành vi của hệ thống** | báo `!` nếu chỉ dùng từ mơ hồ: công bằng, hợp lý, ổn định, minh bạch, an toàn, kịp thời… |
| `chi_so` | Đại lượng đo được (tỷ lệ, tỷ số, số ngày, số %) | không trống |
| `nguong` | **Con số kèm đơn vị**: `≥ 0,8`, `≤ 5 điểm phần trăm`, `100%`, `trong 3 ngày làm việc` | báo `✗` nếu không có số |
| `du_lieu` | Đo trên dữ liệu nào (tập kiểm định, nhật ký quyết định, nhật ký khiếu nại…) | không trống |
| `owner` | Chức danh nghiệp vụ | báo `✗` nếu là IT hay Data Engineering |
| `tan_suat` | `MOI_QUYET_DINH`, `MOI_PHIEN_BAN`, `HANG_TUAN`, `HANG_THANG`, `HANG_QUY`, `LIEN_TUC` | đúng mã |

Câu hỏi dẫn đường:
- Y1 (công bằng): so tỷ lệ duyệt của các nhóm bằng phép tính nào? Đọc thêm "four-fifths" ở Phần K.
- Y2 (giải thích): ứng viên bị từ chối nhận được gì, trong bao lâu? Đo bằng tỷ lệ nào?
- Y3 (ổn định): mô hình "ổn định" nghĩa là chỉ số nào không được đổi quá bao nhiêu giữa hai lần đo?
- Y4 (trách nhiệm): ai có quyền xem lại và đảo quyết định? Thời hạn phản hồi khiếu nại là bao lâu?

### Bước 3. Chạy, sửa, commit
```powershell
python scripts/kiem_yeu_cau_ai.py
```
Đạt khi in `4 yêu cầu đã điền, phủ 4/5 nguyên tắc OECD`.

```powershell
git add ngay-07/yeu-cau-kiem-duoc.csv
```

```powershell
git commit -m "Luot 3: Chu trinh 3 yeu cau kiem duoc Y1-Y4 (Phuong)"
```

```powershell
git push
```

---

## Phần F · Lượt 4 · Lab A bước 1–3 · Nguồn gốc và thuộc tính (Nguyên gõ · Sang đọc · Phương chạy)

**File:** `ngay-07/quyet-dinh-nguon.csv`, `ngay-07/quyet-dinh-thuoc-tinh.csv` · **Script:** `python scripts/kiem_datasheet.py --bo-qua-datasheet` · **Thời gian:** 24 phút

### Bước 0. Chạy thử trước khi quyết định (Phương)
```powershell
python scripts/kiem_datasheet.py --bo-qua-datasheet
```
Mở `ket-qua/so-lieu-datasheet.md`. Lúc này số liệu được tính tạm trên cả **2.600 hồ sơ**. Đọc bảng **Nguồn gốc**, đặc biệt cột **"Tương quan điểm test với nhãn"** của từng nguồn.

### Bước 1. Nguồn gốc (8 phút): `quyet-dinh-nguon.csv`
Sang đọc to `du-lieu/nguon-du-lieu.csv`, từng nguồn một: S1A_APP, S1B_APP, S2_MOI_GIOI, S3_DOI_TAC.

| Cột | Điền |
|---|---|
| `quyet_dinh` | `DUNG`, `DUNG_CO_DIEU_KIEN` hoặc `LOAI` |
| `can_cu` | Vì sao, dựa trên 3 câu hỏi bên dưới |
| `loc_bo` | Dòng phải bỏ khỏi nguồn này, dạng `cot=gia_tri`; nhiều điều kiện nối bằng `;`. Tên cột và giá trị phải viết **đúng như trong `du-lieu/ho-so-tai-xe.csv`** |
| `ghi_chu` | Điều kiện khác, việc cần báo Pháp chế. Nếu chọn `DUNG_CO_DIEU_KIEN` thì bắt buộc có `loc_bo` hoặc `ghi_chu` |

Ba câu hỏi cho **mỗi** nguồn:
1. **Sự đồng ý:** cột `dong_y_cai_thien_tuyen_dung` có cho phép dùng **để huấn luyện mô hình** không, hay chỉ cho mục đích ban đầu? Câu chữ chung chung như "cải thiện dịch vụ" có đủ không (Luật 91/2025: đồng ý theo **từng mục đích**)?
2. **Nhãn:** cột `nhan_ket_qua`: ai gán nhãn, theo tiêu chí của ai? Có giống tiêu chí CaseCo đang muốn mô hình học không? Đối chiếu tương quan nhãn với điểm test ở bước 0: gần 0 thì nhãn đó nói lên điều gì?
3. **Hợp pháp:** dữ liệu có đường đi rõ ràng không (mua từ đâu, chuyển giao theo hợp đồng có ghi mục đích gì)?

Và một câu chung: trong nguồn nhóm giữ, có hồ sơ nào **đã phản đối dùng để huấn luyện** không? Xem cột `phan_doi_huan_luyen`.

Chạy lại script. Đạt khi thấy `Tập huấn luyện sau khi lọc: … hồ sơ từ …` và **không còn** `!` về hồ sơ đã phản đối. Ghi lại số hồ sơ còn lại.

### Bước 2. Đọc thành phần (8 phút, chưa viết, chỉ ghi nháp cho lượt 5)
Sau khi chốt nguồn, `ket-qua/so-lieu-datasheet.md` đã tính lại trên tập đã lọc. Cả nhóm trả lời 3 câu, **ghi kèm con số** vào nháp:
- Nhóm nào (giới tính, nhóm tuổi, khu vực…) chiếm **dưới 15%**?
- Nhóm nào có **tỷ số tỷ lệ duyệt** (thấp nhất / cao nhất) **dưới 0,8**? Điểm test trung bình của nhóm đó có thấp hơn không? Nếu điểm test không thấp hơn mà vẫn bị duyệt ít hơn, điều đó nói gì về nhãn?
- Dữ liệu thiếu (ví dụ `nam_kinh_nghiem` trống) có **dồn vào một nhóm** không?

### Bước 3. Biến đại diện và thuộc tính (8 phút): `quyet-dinh-thuoc-tinh.csv`
Đủ 15 dòng (15 cột của dữ liệu). Mỗi dòng có `quyet_dinh` và `ly_do`.

| Mã | Nghĩa | Ràng buộc của script |
|---|---|---|
| `KHOA` | Định danh, giữ để truy vết, không vào mô hình | |
| `NHAN` | Nhãn mô hình học | **đúng 1 cột**, và cột đó phải là `ket_qua` |
| `DAC_TRUNG` | Đầu vào của mô hình | `!` nếu là thuộc tính được bảo vệ hoặc biến đại diện có V ≥ 0,2 |
| `KIEM_DINH` | Không vào mô hình, giữ riêng để đo công bằng | `!` nếu không giữ thuộc tính nhạy cảm nào ở đây |
| `BO` | Không giữ trong tập huấn luyện | |

Câu hỏi dẫn đường:
- `gioi_tinh`, `tuoi`, `hon_nhan` là thuộc tính được bảo vệ (Bộ luật Lao động 2019, khoản 8 Điều 3). Nếu `BO` hết thì Ngày 10 lấy gì để đo mô hình có công bằng không? `KIEM_DINH` khác `BO` ở chỗ nào?
- Mở bảng **Biến đại diện** (Cramér's V) trong file số liệu: cột nào có V ≥ 0,2 với một thuộc tính nhạy cảm? Cột đó làm đặc trưng thì mô hình có "đoán" được giới tính, tuổi không?
- `ho_ten` có thể tiết lộ gì (đọc dòng về `ten_dem` trong file số liệu)? `thiet_bi` (loại điện thoại) có liên quan tới năng lực lái xe không, hay chỉ phản ánh thu nhập, khu vực?
- `nam_kinh_nghiem`: dùng thẳng, bỏ, hay cần xử lý gì vì việc nó **bị trống** cũng là một biến đại diện? Đọc cảnh báo của script về cột này.
- `phan_doi_huan_luyen`, `nguon`, `nam`: cột này giúp gì cho việc truy vết hay lọc dữ liệu, có nên làm đầu vào của mô hình không?
- **Mỗi cảnh báo `!` về biến đại diện phải được trả lời trong `ly_do`** (CHECKPOINTS yêu cầu).

### Bước 4. Kiểm và commit (nhớ commit file số liệu)
```powershell
python scripts/kiem_datasheet.py --bo-qua-datasheet
```
Đạt khi không còn `✗` ở 2 file quyết định. Datasheet còn trống là bình thường, lượt 5 sẽ điền.

```powershell
git add ngay-07/quyet-dinh-nguon.csv ngay-07/quyet-dinh-thuoc-tinh.csv ket-qua/so-lieu-datasheet.md
```

```powershell
git commit -m "Luot 4: Lab A buoc 1-3 nguon goc va thuoc tinh (Nguyen)"
```

```powershell
git push
```

Gửi nhóm phần nháp 3 câu trả lời ở bước 2 (có số) để Sang dùng.

---

## Phần G · Lượt 5 · Lab A bước 2, 4, 5 · Datasheet và kết luận (Sang gõ · Phương đọc · Nguyên chạy)

**File:** `ngay-07/datasheet.md`, `ngay-07/yeu-cau-kiem-duoc.csv` (Y5, Y6) · **Script:** `python scripts/kiem_datasheet.py` và `python scripts/kiem_yeu_cau_ai.py` · **Thời gian:** 28 phút

**Quy tắc vàng:** mọi con số lấy từ `ket-qua/so-lieu-datasheet.md`, **không ước lượng**. Mỗi câu trả lời 1–3 câu.

### Bước 1. Đầu file
- `**Nhóm:**` tên nhóm.
- `**Phiên bản tập dữ liệu:**` nguồn giữ lại, số hồ sơ sau lọc, ngày lập (08/12/2026).

### Bước 2. Mục 2 · Thành phần (làm trước, dùng nháp lượt 4)
- Mỗi dòng là gì, bao nhiêu dòng sau lọc.
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15% (**ghi số**).
- Dữ liệu thiếu dồn vào ai (**ghi số**).
- Cột nào nhận diện được người, cột nào là biến đại diện (**ghi V**).

Script báo `!` nếu mục 2 chưa có con số nào.

### Bước 3. Mục 1, 3–7
| Mục | Câu hỏi để tự trả lời | Lấy thông tin ở đâu |
|---|---|---|
| 1 · Động cơ | Lập tập này để làm gì (5 ngày → 1 ngày)? Ai yêu cầu? Mô hình quyết định gì, cho ai? | README, `du-lieu/tinh-nang.csv` F10 |
| 3 · Thu thập | Từng nguồn thu thế nào, mục đích ban đầu, có đồng ý cho huấn luyện không? Nguồn nào bị loại, vì sao? | `du-lieu/nguon-du-lieu.csv`, `quyet-dinh-nguon.csv` |
| 4 · Nhãn | `ket_qua` do ai gán, theo tiêu chí gì? Nhãn có thể mang thiên lệch nào? Đã lọc dòng nào, bỏ cột nào? | tỷ số tỷ lệ duyệt và điểm test theo nhóm; `quyet-dinh-thuoc-tinh.csv` |
| 5 · Mục đích | Được dùng cho việc gì? **Ít nhất 2 việc không được dùng** | tự suy luận từ sự đồng ý và rủi ro |
| 6 · Phân phối | Ai được truy cập, ở dạng nào (ma trận truy cập Ngày 5)? Có chia sẻ ra ngoài không? | fork Ngày 5 |
| 7 · Bảo trì | Owner (chức danh), bao lâu cập nhật? Ứng viên xin xóa hoặc phản đối thì dữ liệu **và mô hình** xử lý ra sao? | fork Ngày 6 |

Rubric cần datasheet **chỉ ra được nhãn lặp lại thiên lệch**. Hãy dùng số để nói điều đó trong mục 4.

### Bước 4. Kết luận
- Dòng `**Kết luận:**` ghi **đúng một** mã: `DUNG_DUOC`, `DUNG_CO_DIEU_KIEN` hoặc `CHUA_DUNG_DUOC`. Xóa dòng hướng dẫn `> Chọn một…` hoặc để nguyên nhưng xóa `…`.
- `Lý do kết luận`: 2–3 câu, **phải khớp với số liệu**. RULES cho phép kết luận "chưa dùng được" nếu số liệu cho thấy vậy.
- Câu hỏi: với số hồ sơ còn lại, tỷ số tỷ lệ duyệt và V của các biến đại diện, nhóm có dám để mô hình này lọc hồ sơ thật không? Nếu "có, nhưng…" thì "nhưng" là gì, đo bằng số nào?

### Bước 5. Y5, Y6 trong `yeu-cau-kiem-duoc.csv`
- Các **điều kiện** của kết luận viết thành 2 yêu cầu theo đúng format Y1–Y4: chỉ số, **ngưỡng số**, dữ liệu, owner chức danh, tần suất. Chọn `nguyen_tac` phù hợp.
- Kể cả khi kết luận `CHUA_DUNG_DUOC`, Y5, Y6 vẫn là "điều kiện để có thể dùng được".

### Bước 6. Kiểm và commit
```powershell
python scripts/kiem_datasheet.py
```

```powershell
python scripts/kiem_yeu_cau_ai.py
```

```powershell
python -m labkit
```

Đạt khi `kiem_yeu_cau_ai` in `6 yêu cầu đã điền`, datasheet không còn `…`, và labkit không còn `✗` ở vòng đời, sự cố, yêu cầu, datasheet. Ba file Lab B còn `✗` là bình thường.

```powershell
git add ngay-07/datasheet.md ngay-07/yeu-cau-kiem-duoc.csv ket-qua/so-lieu-datasheet.md
```

```powershell
git commit -m "Luot 5: Lab A datasheet, ket luan, Y5-Y6 (Sang)"
```

```powershell
git push
```

---

## Phần H · Lượt 6 · Lab B bước 7 · Khảo sát và shadow AI (Phương gõ · Nguyên đọc · Sang chạy)

**File:** `capstone/khung-ai/danh-muc-ai.csv` (làm **trước**), `ngay-07/khao-sat-phan-loai.csv` · **Script:** `python scripts/kiem_khao_sat.py` · **Thời gian:** 10–15 phút

### Bước 1. Dựng khung danh mục (bắt buộc làm trước)
Script khảo sát kiểm `ma_danh_muc` có tồn tại trong `danh-muc-ai.csv` không, nên phải có các dòng danh mục trước.
- Hiện danh mục chỉ có A01 (ETA, tức F01 trong `du-lieu/tinh-nang.csv`). Thêm **A02–A10 tương ứng F02–F10**, giữ đúng tên tính năng ở cột `he_thong`.
- Cột `la_ai`: `CO` nếu hệ thống **học từ dữ liệu**, `KHONG` nếu là **quy tắc viết tay cố định**. Đọc cột `cach_lam` của từng F. (Đây cũng là câu hỏi "đâu là AI?" lúc mở đầu buổi.)
- Với dòng `la_ai = CO`: điền `muc_dich`, `du_lieu`, `loai_quyet_dinh` (`HO_TRO` hoặc `TU_DONG`), `nguoi_bi_anh_huong`, `muc_tac_dong` (`THAP`, `TRUNG_BINH`, `CAO`), `nguoi_can_thiep`, `owner` (chức danh), `shadow_ai = KHONG`. Hai cột luật để lượt 7 điền (tạm để `…`).
  - `muc_tac_dong = CAO` khi quyết định ảnh hưởng tới **sinh kế, an toàn, quyền lợi của một người cụ thể**.
  - Tác động CAO mà `TU_DONG` thì bắt buộc ghi `nguoi_can_thiep`.
- Với dòng `la_ai = KHONG`: vẫn ghi vào danh mục, các cột khác không bắt buộc.
- Chi tiết cách điền: `capstone/khung-ai/README.md`.

### Bước 2. Phân loại 14 phản hồi khảo sát
Nguyên đọc to `du-lieu/khao-sat-ai.csv`. Với mỗi dòng 1–14, điền ở `khao-sat-phan-loai.csv`:

| `phan_loai` | Khi nào | `ma_danh_muc` |
|---|---|---|
| `CHINH_THUC` | Công cụ này chính là một hệ thống đã có trong danh mục, có thể bị gọi tên khác | mã A.. của hệ thống đó |
| `SHADOW` | Công cụ AI nhân viên tự dùng, chưa ai duyệt, chưa có trong danh mục | mã A.. **mới** nhóm thêm vào danh mục |
| `TRUNG_LAP` | **Cùng phòng ban, cùng công cụ** với một dòng khác, chỉ khác tên gọi | **số dòng gốc** (ví dụ `5`) |
| `TRANH_LUAN` | Chưa chắc có phải hệ thống AI không | để trống; `ly_do` dựa theo định nghĩa hệ thống AI của OECD |

Câu hỏi dẫn đường:
- So cột `cong_cu_ai` và `muc_dich` với `he_thong` trong danh mục: tên khác nhưng có phải cùng một hệ thống?
- Hai dòng cùng công cụ: **cùng phòng ban** hay **khác phòng ban**? Khác phòng ban là hai cách dùng, không phải trùng.
- Một bảng tính có công thức hồi quy có phải "hệ thống AI" theo định nghĩa OECD không?
- Công cụ bên ngoài (bản web miễn phí, bản dùng thử, tiện ích trình duyệt) mà nhân viên dán dữ liệu vào, có ai duyệt chưa? Dữ liệu dán vào có gì nhạy cảm?

### Bước 3. Thêm dòng shadow vào danh mục
- Mỗi dòng `SHADOW` thêm một dòng mới vào `danh-muc-ai.csv`: mã tiếp theo A11, A12, … Gợi ý: đánh số theo thứ tự dòng khảo sát từ nhỏ đến lớn cho dễ đối chiếu.
- Ghi `shadow_ai = CO`, `la_ai = CO`, điền đủ các cột như bước 1. Owner là chức danh trưởng phòng ban đang dùng công cụ đó.
- Rubric: có **4 shadow** cần được nhận ra, khoảng **7 dòng CHINH_THUC**, **2 dòng trùng**. Nếu nhóm đếm ra khác, hãy đọc lại các dòng còn phân vân.

### Bước 4. Kiểm và commit
```powershell
python scripts/kiem_khao_sat.py
```
Đạt khi in số dòng mỗi loại, không còn `✗`. Nếu có `!` "khác phòng ban", hãy xem lại dòng TRUNG_LAP đó.

```powershell
git add ngay-07/khao-sat-phan-loai.csv capstone/khung-ai/danh-muc-ai.csv
```

```powershell
git commit -m "Luot 6: Lab B buoc 7 khao sat va shadow AI (Phuong)"
```

```powershell
git push
```

---

## Phần I · Lượt 7 · Lab B bước 8 · Phân loại theo Luật 134 (Nguyên gõ · Sang đọc · Phương chạy)

**File:** `capstone/khung-ai/danh-muc-ai.csv`, cột `muc_rui_ro_luat` và `ly_do_phan_loai` · **Script:** `python scripts/kiem_danh_muc_ai.py` · **Thời gian:** 10 phút

### Bước 1. Quy trình cho từng hệ thống AI (`la_ai = CO`)
1. **Đối chiếu Danh mục QĐ 33/2026/QĐ-TTg** (6 lĩnh vực: giáo dục, dân tộc và tôn giáo, y tế, ngân hàng, tố tụng, giao thông vận tải). Đọc **phạm vi** từng mục, không chỉ tên lĩnh vực. Handout 18 nói rõ: mục VI.5 chỉ áp cho quản lý nhà nước, dịch vụ công thuộc Bộ Xây dựng; mục VI.6 chỉ áp tại đầu mối giao thông để xử lý vi phạm; Danh mục **không có tuyển dụng**.
   - Thuộc một mục → `CAO`, và `ly_do_phan_loai` **phải ghi số mục** dạng `mục VI.5` (script dùng mẫu chữ "mục" + số La Mã + chấm + số).
2. Không thuộc mục nào → người dùng có thể **không nhận ra mình đang tương tác với AI** hoặc với nội dung do AI tạo không (NĐ 142/2026 Điều 9)? Có → `TRUNG_BINH`.
3. Còn lại → `THAP`.

### Bước 2. Viết `ly_do_phan_loai` (một câu)
Câu phải có: đã đối chiếu mục nào của **QĐ 33/2026**, vì sao thuộc hoặc không thuộc, mức theo **NĐ 142**. Nếu `muc_tac_dong = CAO`, thêm vì sao vẫn cần kiểm soát nội bộ.
- Script báo `✗` nếu hệ thống tác động CAO mà lý do **không có chữ "33/2026" hoặc "QĐ 33"**.
- Rubric yêu cầu riêng 4 hệ thống A05, A08, A10, A11 có lý do dẫn **cả QĐ 33/2026 và NĐ 142/2026**. Hãy tự kiểm tra 4 dòng này đã đối chiếu đủ chưa.

### Bước 3. Câu hỏi dẫn đường
- Một mô hình quyết định sinh kế của tài xế mà không thuộc Danh mục thì theo luật xếp mức nào? Tác động nội bộ ghi ở đâu?
- So 3 ví dụ trên cổng ai.dda.gov.vn trong handout 18 (Aha AI Studio, Carebot, trợ lý TTHC của VNPT) với các hệ thống của CaseCo.
- Hệ thống nào trong danh mục làm "ra nội dung" mà người nhận có thể không biết do AI tạo?

### Bước 4. Kiểm và commit
```powershell
python scripts/kiem_danh_muc_ai.py
```
Đạt khi in `Theo Luật 134 và NĐ 142: CAO …, TRUNG_BINH …, THAP …; … công cụ shadow AI.` và không còn `✗`. Cảnh báo `!` "mức luật … nhưng tác động nội bộ CAO" là **bình thường**: ghi nó vào risk register ở lượt 8.

```powershell
git add capstone/khung-ai/danh-muc-ai.csv
```

```powershell
git commit -m "Luot 7: Lab B buoc 8 phan loai theo Luat 134 (Nguyen)"
```

```powershell
git push
```

---

## Phần J · Lượt 8 · Lab B bước 9 · Risk register (Sang gõ · Phương đọc · Nguyên chạy)

**File:** `ngay-07/risk-register.csv` (có sẵn R01–R08; thêm R09, R10… nếu muốn) · **Script:** `python scripts/kiem_risk_register.py` · **Thời gian:** 18 phút

### Bước 1. Chọn ít nhất 8 rủi ro, phủ đủ 3 loại bắt buộc
- Ít nhất một rủi ro của **A10 DriverFast**, tốt nhất 2–3 (công bằng, nhãn thiên lệch, biến đại diện, quyền phản đối…).
- Ít nhất một rủi ro của **một hệ thống khác có `muc_tac_dong = CAO`**.
- Ít nhất một rủi ro của **một công cụ shadow** (mã A11+).
- Có thể dùng thêm 6 sự cố ở lượt 2 để nghĩ ra rủi ro tương tự cho CaseCo.

### Bước 2. Điền 8 cột

| Cột | Điền | Script kiểm |
|---|---|---|
| `ma_he_thong` | Mã A.. **có trong** `danh-muc-ai.csv` | `✗` nếu không có |
| `rui_ro` | Một câu: điều gì xấu có thể xảy ra, với ai | |
| `nhom_nist` | Như lượt 2: AI tạo sinh dùng nhóm 600-1, AI khác dùng `RMF_…` | `✗` nếu sai mã |
| `kha_nang`, `tac_dong` | **Số nguyên 1–5**; điểm = tích hai số | `✗` nếu không phải số |
| `bang_chung` | **Có con số** hoặc mã dòng dữ liệu. Rủi ro của DriverFast lấy số từ Lab A: tỷ số duyệt theo vùng, V của `ten_dem`, số hồ sơ còn lại… | `!` nếu không có số |
| `kiem_soat` | Cụ thể: **ai làm gì, khi nào, ngưỡng bao nhiêu**. Có thể dẫn Y1–Y6, M1, M2 | `!` nếu điểm ≥ 15 mà kiểm soát quá ngắn |
| `owner` | Chức danh nghiệp vụ | `✗` nếu IT hay Data Engineering |

Câu hỏi dẫn đường:
- Khả năng 5 nghĩa là "gần như chắc chắn xảy ra". Bằng chứng nào cho thấy rủi ro này đã đang xảy ra (ví dụ tỷ số duyệt đã dưới 0,8)?
- Tác động 5 nghĩa là gì với một tài xế, một khách hàng, hay với CaseCo?
- Công cụ shadow nhận dữ liệu gì (xem cột `loai_du_lieu_dan_vao` trong khảo sát)? Dữ liệu đó đi ra ngoài CaseCo thì sao?
- Rủi ro điểm cao nhất của nhóm nằm ở DriverFast hay ở một công cụ shadow không ai duyệt?

### Bước 3. Kiểm và commit
```powershell
python scripts/kiem_risk_register.py
```
Đạt khi in **bản đồ nhiệt 5×5**, danh sách 3 rủi ro điểm cao nhất, và không còn `✗`. Nguyên chụp hoặc chép bản đồ nhiệt vào nháp cho lượt 9.

```powershell
git add ngay-07/risk-register.csv
```

```powershell
git commit -m "Luot 8: Lab B buoc 9 risk register (Sang)"
```

```powershell
git push
```

---

## Phần K · Lượt 9 · Ghi chép, nộp, Charter (Phương gõ · Nguyên đọc · Sang chạy)

**File:** `ngay-07/lab-7.md`, `capstone/van-hanh/charter-v0.md`, `TEAM.md` · **Script:** `python -m labkit`, `python -m labkit --capstone`

### Bước 1. `ngay-07/lab-7.md` (trong buổi, 7 phút)
- Dòng đầu: tên nhóm, 3 thành viên có mặt (tên GitHub).
- 4 câu hỏi, mỗi câu 2–4 câu **có bằng chứng** (tên file, con số, dòng):
  1. Nguồn nào tranh luận lâu nhất ở lượt 4, điều gì làm nhóm chốt?
  2. Số liệu nào trong `ket-qua/so-lieu-datasheet.md` làm nhóm bất ngờ nhất, nó đổi quyết định nào?
  3. Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không? **Bắt buộc dẫn một con số** (gợi ý: V của biến đại diện nào đó với `gioi_tinh`).
  4. Hệ thống nào có mức luật khác xa tác động nội bộ? Mục nào của QĐ 33/2026 phải đọc kỹ phạm vi?
- Mục "Câu hỏi mang sang Ngày 8": xóa `…`, viết câu trả lời hoặc câu hỏi của nhóm.
- **Bắt buộc theo RULES.md:** ghi nguồn mọi gợi ý từ trợ lý AI. Ví dụ: "Nhóm dùng trợ lý AI (Claude) để lập bảng phân công và hướng dẫn quy trình; mọi quyết định và con số do nhóm tự làm và kiểm lại bằng script."

```powershell
python -m labkit
```
Đạt khi in `Sẵn sàng nộp.`

```powershell
git add ngay-07/lab-7.md
```

```powershell
git commit -m "Luot 9a: ghi chep lab-7 (Phuong)"
```

```powershell
git push
```

**Sau đó, mỗi người nộp link fork trên LMS.**

### Bước 2. Charter, mục "Quản trị AI" (ở nhà, hạn 23:59 cùng ngày)
- Nếu nhóm có fork Ngày 6: chép các mục đã điền ở Ngày 2–6 sang `capstone/van-hanh/charter-v0.md` (như dòng đầu file dặn).
- Trong mục `## Quản trị AI`: **xóa dòng "Điền ở Ngày 7."**, rồi viết 6 gạch đầu dòng theo khung có sẵn ngay bên dưới, thay mỗi `<...>` bằng nội dung thật và link file tương ứng:
  số hệ thống AI và hệ thống ưu tiên; kiểm soát cũ dùng lại ở giai đoạn nào; kiểm soát mới (M1, M2); quy tắc bắt buộc datasheet và ai duyệt; thuộc tính nhạy cảm giữ ở KIEM_DINH; Y1–Y4. Không để lại `…` hay `<...>`.
- Đọc thêm `docs/handouts/19-phieu-ra-lop-va-bai-ve-nha.md` để biết bài cá nhân trên LMS.

```powershell
python -m labkit --capstone
```

```powershell
git add capstone/van-hanh/charter-v0.md
```

```powershell
git commit -m "Luot 9b: Charter muc Quan tri AI (Phuong)"
```

```powershell
git push
```

### Bước 3. Mục INDIVIDUAL trong `TEAM.md` (mỗi người tự làm, mỗi người 1 commit)
Mỗi người `git pull`, sửa **phần của mình** dưới `### @ten-github`: một việc cụ thể đã làm, một điều học được. Rồi:

```powershell
git add TEAM.md
```

```powershell
git commit -m "TEAM: muc INDIVIDUAL (<ten>)"
```

```powershell
git push
```

Làm lần lượt Nguyên → Sang → Phương để tránh xung đột.

---

## Phần L · Giải thích khái niệm cần dùng

- **Mô hình khác quy tắc viết tay:** mô hình **học** quy luật từ dữ liệu cũ; quy tắc do người **viết sẵn** (ví dụ "nếu … thì loại"). Cả hai đều có thể phân biệt đối xử (vụ iTutorGroup là quy tắc viết tay).
- **Thiên lệch nhãn (label bias):** nhãn `ket_qua` là quyết định của nhân viên tuyển dụng. Nếu họ từng duyệt ít một nhóm dù điểm test như nhau, mô hình sẽ học đúng thói quen đó và lặp lại nhanh hơn.
- **Quy tắc bốn phần năm (four-fifths):** tỷ số = tỷ lệ duyệt của nhóm thấp nhất ÷ tỷ lệ duyệt của nhóm cao nhất. Dưới 0,8 là dấu hiệu tác động bất lợi cần xem xét. Đây là một ngưỡng kinh nghiệm, không phải bằng chứng pháp lý tự động.
- **Biến đại diện (proxy) và Cramér's V:** một cột trông "trung lập" (khu vực, loại điện thoại, tên đệm) nhưng liên kết mạnh với một thuộc tính nhạy cảm. V = 0 là không liên quan, V = 1 là biết cột này thì đoán được thuộc tính kia; từ 0,2 trở lên đáng chú ý. Script tính V bằng thống kê chi bình phương trên bảng chéo hai cột.
- **Vì sao "bỏ cột nhạy cảm" chưa đủ (fairness through unawareness):** biến đại diện và nhãn vẫn mang thông tin đó, nên mô hình vẫn thiên lệch. Còn nếu bỏ hẳn cột nhạy cảm, nhóm **mất khả năng đo** thiên lệch. Vì vậy mới giữ ở `KIEM_DINH`.
- **Tương quan điểm test với nhãn theo nguồn:** gần 0 nghĩa là nhãn của nguồn đó gần như không phản ánh năng lực đo được. Nhãn kiểu đó dạy mô hình điều gì?
- **Luật 91/2025 (dữ liệu cá nhân):** sự đồng ý phải theo **từng mục đích**. Đồng ý cho "xét tuyển" không tự động là đồng ý cho "huấn luyện mô hình". Người đã phản đối thì không được dùng hồ sơ của họ.
- **Mức luật khác tác động nội bộ:** `muc_rui_ro_luat` theo Luật 134, NĐ 142 và QĐ 33 (pháp lý); `muc_tac_dong` là đánh giá nội bộ của CaseCo. Một hệ thống có thể `THAP` theo luật nhưng tác động CAO, và vẫn phải quản trị chặt.

---

## Phần M · Checklist trước khi nộp

- [ ] `python -m labkit` in `Sẵn sàng nộp.`
- [ ] `python -m labkit --capstone` không còn lỗi Charter (sau khi làm ở nhà)
- [ ] Đã commit `ket-qua/so-lieu-datasheet.md` bản mới nhất
- [ ] Không có owner nào là IT hay Data Engineering
- [ ] `gioi_tinh`, `tuoi`, `hon_nhan` không phải `DAC_TRUNG`
- [ ] Mọi `CAO` theo luật đều ghi số mục của QĐ 33/2026
- [ ] Không sửa gì trong `du-lieu/`
- [ ] `lab-7.md` có ghi nguồn sử dụng trợ lý AI
- [ ] `git log` cho thấy commit xen kẽ của cả 3 người
- [ ] Mỗi người đã nộp link fork trên LMS
