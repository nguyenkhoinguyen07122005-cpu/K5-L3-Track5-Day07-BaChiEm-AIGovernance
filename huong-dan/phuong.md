# Hướng dẫn cho chị Phương (@daothithuphuong-1801)

Chị có **3 lượt commit**: lượt 3, lượt 6 và lượt 9 (lượt cuối, nộp bài). Chỉ bắt đầu một lượt khi người trước đã nhắn "đã push lượt N".

| Lượt | Bắt đầu sau khi | Việc | File |
|---:|---|---|---|
| 3 | Sang push lượt 2 | Chu trình 3 · Y1–Y4 | `ngay-07/yeu-cau-kiem-duoc.csv` |
| 6 | Sang push lượt 5 | Lab B · Danh mục AI, khảo sát, shadow AI | `capstone/khung-ai/danh-muc-ai.csv`, `ngay-07/khao-sat-phan-loai.csv` |
| 9 | Sang push lượt 8 | Ghi chép `lab-7.md`, nộp; Charter (ở nhà) | `ngay-07/lab-7.md`, `capstone/van-hanh/charter-v0.md` |

Ở các lượt khác, chị làm **Người đọc** hoặc **Người chạy** (xem bảng vai trong `TEAM.md`). Ở lượt 1 và lượt 4 chị là Người chạy:
chạy script và **ghi lại kết quả vào nháp**, vì lượt 9 chị cần chúng cho `lab-7.md`.

> File này hướng dẫn **cách làm** và các câu hỏi dẫn đường. Câu trả lời (chọn mã nào, viết lý do gì) là **phán đoán của nhóm**;
> cả nhóm bàn rồi chị ghi. Câu hỏi chi tiết cho từng lượt nằm trong `HUONG-DAN-CHI-TIET.md` (đã ghi rõ phần nào).

---

## 1. Cài đặt (làm một lần, khoảng 15 phút)

### 1.1. Cài phần mềm
1. **Git:** tải ở https://git-scm.com/download/win, cài với mặc định (Next liên tục).
2. **Python 3.9 trở lên:** tải ở https://www.python.org/downloads/. Ở màn hình đầu tiên **tick ô "Add python.exe to PATH"**.
3. **VS Code** (để sửa CSV, không dùng Excel): https://code.visualstudio.com/.

Mở **PowerShell** (bấm Start, gõ PowerShell) và kiểm tra:

```powershell
git --version
```

```powershell
python --version
```

Nếu lệnh `python` báo không tìm thấy, thử `py --version`; khi đó trong mọi lệnh bên dưới chị thay `python` bằng `py`.

### 1.2. Nhận lời mời vào repo
Mở email GitHub, bấm **Accept invitation**. Hoặc vào:
https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-Day07-BaChiEm-AIGovernance/invitations

### 1.3. Tải repo về máy

```powershell
cd $HOME\Documents
```

```powershell
git clone https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-Day07-BaChiEm-AIGovernance.git
```

```powershell
cd K5-L3-Track5-Day07-BaChiEm-AIGovernance
```

### 1.4. Khai báo tên để commit đứng tên chị
Email phải là **email đăng ký tài khoản GitHub** của chị (xem ở GitHub → Settings → Emails).

```powershell
git config user.name "daothithuphuong-1801"
```

```powershell
git config user.email "<email-github-cua-chi>"
```

### 1.5. Kiểm tra máy chạy được bài

```powershell
$env:PYTHONUTF8 = "1"; python check_setup.py
```

Phải thấy chữ **Sẵn sàng** ở cuối.

> Lần **push đầu tiên**, Windows sẽ bật cửa sổ đăng nhập GitHub. Chọn **Sign in with your browser** và đăng nhập tài khoản `daothithuphuong-1801`.

---

## 2. Năm thao tác lặp lại ở mỗi lượt

Mỗi lần mở PowerShell mới để làm bài:

```powershell
cd $HOME\Documents\K5-L3-Track5-Day07-BaChiEm-AIGovernance; $env:PYTHONUTF8 = "1"
```

1. **Lấy bài mới nhất** của người trước:

```powershell
git pull
```

2. **Mở file** bằng VS Code (ví dụ lượt 3):

```powershell
code ngay-07/yeu-cau-kiem-duoc.csv
```

3. **Sửa file**, lưu (Ctrl+S), **chạy script** của lượt; sửa tới khi **không còn dấu ✗**.
4. **Commit** (chỉ thêm đúng file của lượt mình):

```powershell
git add <file-cua-luot>
```

```powershell
git commit -m "Luot N: <noi dung> (Phuong)"
```

5. **Push** rồi **nhắn nhóm** "đã push lượt N":

```powershell
git push
```

Nếu `git push` báo `rejected`: chạy `git pull` rồi `git push` lại.

**Quy tắc khi sửa CSV:** xóa hết dấu `…` ở ô mình điền; ô có dấu phẩy thì bọc trong `"…"`; nhiều giá trị nối bằng `;`;
mã viết hoa chép đúng; owner là **chức danh** (ví dụ "Trưởng phòng …"), không phải IT hay Data Engineering; không sửa gì trong `du-lieu/`.

---

## 3. Lượt 3 · Chu trình 3 · Y1–Y4 (khoảng 18 phút)

Đọc kỹ **Phần E** trong `HUONG-DAN-CHI-TIET.md`.

- [ ] `git pull`, rồi `code ngay-07/yeu-cau-kiem-duoc.csv`
- [ ] **Chỉ điền Y1–Y4** (Y5, Y6 để nguyên cho Sang ở lượt 5). Mỗi dòng điền 6 cột:
  - [ ] `yeu_cau`: một câu về **hành vi của hệ thống**, tránh từ mơ hồ (công bằng, ổn định, minh bạch, kịp thời…)
  - [ ] `chi_so`: đại lượng đo được (tỷ lệ, tỷ số, số ngày…)
  - [ ] `nguong`: **con số kèm đơn vị**, ví dụ dạng `≥ 0,8`, `100%`, `trong 5 ngày làm việc`
  - [ ] `du_lieu`: đo trên dữ liệu nào
  - [ ] `owner`: chức danh nghiệp vụ
  - [ ] `tan_suat`: `MOI_QUYET_DINH`, `MOI_PHIEN_BAN`, `HANG_TUAN`, `HANG_THANG`, `HANG_QUY` hoặc `LIEN_TUC`
- [ ] Chạy kiểm tra:

```powershell
python scripts/kiem_yeu_cau_ai.py
```

  Đạt khi in **"4 yêu cầu đã điền, phủ 4/5 nguyên tắc OECD"**, không còn ✗.
- [ ] Commit và push:

```powershell
git add ngay-07/yeu-cau-kiem-duoc.csv
```

```powershell
git commit -m "Luot 3: Chu trinh 3 yeu cau kiem duoc Y1-Y4 (Phuong)"
```

```powershell
git push
```

- [ ] Nhắn nhóm: **"đã push lượt 3"** (Nguyên làm lượt 4).

---

## 4. Lượt 6 · Danh mục AI, khảo sát, shadow AI (khoảng 15 phút)

Đọc kỹ **Phần H** trong `HUONG-DAN-CHI-TIET.md` và `capstone/khung-ai/README.md`.

**Phải làm danh mục trước**, vì script khảo sát kiểm tra mã A.. có tồn tại trong danh mục hay không.

### Bước A · Danh mục
- [ ] `git pull`, rồi `code du-lieu/tinh-nang.csv` và `code capstone/khung-ai/danh-muc-ai.csv`
- [ ] Danh mục hiện chỉ có A01 (= F01). Thêm dòng **A02 đến A10, tương ứng F02 đến F10**; cột `he_thong` ghi đúng tên tính năng
- [ ] Cột `la_ai`: `CO` nếu hệ thống **học từ dữ liệu**, `KHONG` nếu là **quy tắc viết tay cố định** (đọc cột `cach_lam`)
- [ ] Dòng `la_ai = CO`: điền `muc_dich`, `du_lieu`, `loai_quyet_dinh` (`HO_TRO` hoặc `TU_DONG`), `nguoi_bi_anh_huong`, `muc_tac_dong` (`THAP`, `TRUNG_BINH`, `CAO`), `nguoi_can_thiep`, `owner` (chức danh), `shadow_ai` = `KHONG`
- [ ] Hai cột cuối `muc_rui_ro_luat`, `ly_do_phan_loai` **để `…`**: Nguyên điền ở lượt 7
- [ ] Dòng `la_ai = KHONG`: vẫn giữ trong danh mục, các cột khác không bắt buộc

### Bước B · Phân loại 14 phản hồi khảo sát
- [ ] `code du-lieu/khao-sat-ai.csv` (đọc) và `code ngay-07/khao-sat-phan-loai.csv` (điền)
- [ ] Mỗi dòng 1–14 điền `phan_loai`, `ma_danh_muc`, `ly_do`:
  - `CHINH_THUC`: chính là một hệ thống đã có trong danh mục → `ma_danh_muc` = mã A.. đó
  - `SHADOW`: công cụ AI tự dùng, chưa ai duyệt → `ma_danh_muc` = mã A.. **mới** (bước C)
  - `TRUNG_LAP`: **cùng phòng ban, cùng công cụ** với dòng khác → `ma_danh_muc` = **số dòng gốc**
  - `TRANH_LUAN`: chưa chắc có phải AI → để trống `ma_danh_muc`, lý do theo định nghĩa hệ thống AI của OECD
- [ ] Nhớ: cùng công cụ nhưng **khác phòng ban** là hai cách dùng, không phải trùng

### Bước C · Thêm dòng shadow vào danh mục
- [ ] Mỗi dòng `SHADOW` thêm vào `danh-muc-ai.csv` một mã mới A11, A12, … (đánh số theo thứ tự dòng khảo sát từ nhỏ đến lớn)
- [ ] Ghi `la_ai = CO`, `shadow_ai = CO`, điền đủ các cột như bước A (owner = chức danh trưởng phòng đang dùng công cụ)
- [ ] Đối chiếu rubric: khoảng **7 dòng CHINH_THUC**, **4 shadow**, **2 dòng trùng**. Nếu nhóm đếm ra khác, đọc lại các dòng còn phân vân

### Bước D · Kiểm, commit
- [ ] Chạy kiểm tra:

```powershell
python scripts/kiem_khao_sat.py
```

  Đạt khi in số dòng mỗi loại, không còn ✗.
- [ ] Commit và push:

```powershell
git add capstone/khung-ai/danh-muc-ai.csv ngay-07/khao-sat-phan-loai.csv
```

```powershell
git commit -m "Luot 6: Lab B buoc 7 khao sat va shadow AI (Phuong)"
```

```powershell
git push
```

- [ ] Nhắn nhóm: **"đã push lượt 6"** (Nguyên làm lượt 7).

---

## 5. Lượt 9 · Ghi chép, nộp bài, Charter

Đọc kỹ **Phần K** trong `HUONG-DAN-CHI-TIET.md`.

### 5.1. Trong buổi: `lab-7.md` (khoảng 7 phút)
- [ ] `git pull`, rồi `code ngay-07/lab-7.md`
- [ ] Dòng đầu: **Nhóm:** BaChiEm; **Thành viên có mặt:** 3 tên GitHub
- [ ] 4 câu hỏi, mỗi câu 2–4 câu **có bằng chứng** (tên file, con số). Câu 3 **bắt buộc dẫn một con số** từ `ket-qua/so-lieu-datasheet.md`
- [ ] Mục "Câu hỏi mang sang Ngày 8": xóa `…`, viết câu hỏi hoặc ý của nhóm
- [ ] **Bắt buộc (RULES.md):** ghi một dòng về việc dùng trợ lý AI, ví dụ: "Nhóm dùng trợ lý AI (Claude) để lập bảng phân công và hướng dẫn quy trình; mọi quyết định và con số do nhóm tự làm và kiểm lại bằng script."
- [ ] Chạy kiểm tra cuối:

```powershell
python -m labkit
```

  Đạt khi in **"Sẵn sàng nộp."**. Còn ✗ ở file nào thì báo người làm lượt đó sửa.
- [ ] Commit và push:

```powershell
git add ngay-07/lab-7.md
```

```powershell
git commit -m "Luot 9a: ghi chep lab-7 (Phuong)"
```

```powershell
git push
```

- [ ] Nhắn nhóm: **"đã push lượt 9, mọi người nộp link trên LMS"**

### 5.2. Ở nhà: Charter, mục "Quản trị AI" (hạn 23:59 cùng ngày)
- [ ] `git pull`, rồi `code capstone/van-hanh/charter-v0.md`, tìm `## Quản trị AI`
- [ ] **Xóa dòng "Điền ở Ngày 7."**, viết 6 gạch đầu dòng theo khung ngay bên dưới, thay mỗi `<...>` bằng nội dung thật kèm link file. Lấy số từ `danh-muc-ai.csv`, `vong-doi.csv`, `datasheet.md`, `quyet-dinh-thuoc-tinh.csv`, `yeu-cau-kiem-duoc.csv`
- [ ] Không để lại `…` hay `<...>` trong mục này
- [ ] Chạy kiểm tra:

```powershell
python -m labkit --capstone
```

- [ ] Commit và push:

```powershell
git add capstone/van-hanh/charter-v0.md
```

```powershell
git commit -m "Luot 9b: Charter muc Quan tri AI (Phuong)"
```

```powershell
git push
```

### 5.3. Mục INDIVIDUAL và nộp
- [ ] Sau khi Nguyên và Sang đã điền phần của họ: `git pull`, rồi `code TEAM.md`, điền phần dưới `### @daothithuphuong-1801`
- [ ] Commit và push:

```powershell
git add TEAM.md
```

```powershell
git commit -m "TEAM: muc INDIVIDUAL (Phuong)"
```

```powershell
git push
```

- [ ] Nộp **link fork** trên LMS: https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-Day07-BaChiEm-AIGovernance
- [ ] Bài cá nhân sau buổi: xem `docs/handouts/19-phieu-ra-lop-va-bai-ve-nha.md`

## Gặp lỗi thì sao?

| Triệu chứng | Cách gỡ |
|---|---|
| Chữ tiếng Việt in ra lỗi | chạy `$env:PYTHONUTF8 = "1"` trước |
| `python` không tìm thấy | dùng `py` thay cho `python` |
| `code` không tìm thấy | mở VS Code, File → Open Folder, chọn thư mục repo |
| `git push` báo `rejected` | `git pull` rồi `git push` lại |
| `git pull` báo conflict | dừng lại, nhắn Nguyên trước khi sửa tiếp |
| `Permission denied` khi push | chị chưa nhận lời mời collaborator, hoặc đăng nhập nhầm tài khoản |
| Script báo ✗ không hiểu | đọc bảng "Lỗi thường gặp" cuối `README.md`, hoặc hỏi nhóm |
