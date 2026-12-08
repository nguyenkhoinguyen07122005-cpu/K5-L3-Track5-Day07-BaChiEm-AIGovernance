# Hướng dẫn cho chị Sang (@ngocsangnguyen)

Chị có **3 lượt commit**: lượt 2, lượt 5 và lượt 8. Chỉ bắt đầu một lượt khi người trước đã nhắn "đã push lượt N".

| Lượt | Bắt đầu sau khi | Việc | File |
|---:|---|---|---|
| 2 | Nguyên push lượt 1 | Chu trình 2 · 6 sự cố AI | `ngay-07/su-co.csv` |
| 5 | Nguyên push lượt 4 | Lab A · Datasheet, kết luận, Y5–Y6 | `ngay-07/datasheet.md`, `ngay-07/yeu-cau-kiem-duoc.csv` |
| 8 | Nguyên push lượt 7 | Lab B · Risk register ≥ 8 rủi ro | `ngay-07/risk-register.csv` |

Ở các lượt khác, chị làm **Người đọc** hoặc **Người chạy** (xem bảng vai trong `TEAM.md`): đọc to đề, giữ giờ, góp ý cùng nhóm.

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
git config user.name "ngocsangnguyen"
```

```powershell
git config user.email "<email-github-cua-chi>"
```

### 1.5. Kiểm tra máy chạy được bài

```powershell
$env:PYTHONUTF8 = "1"; python check_setup.py
```

Phải thấy chữ **Sẵn sàng** ở cuối.

> Lần **push đầu tiên**, Windows sẽ bật cửa sổ đăng nhập GitHub. Chọn **Sign in with your browser** và đăng nhập tài khoản `ngocsangnguyen`.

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

2. **Mở file** bằng VS Code (ví dụ lượt 2):

```powershell
code ngay-07/su-co.csv
```

3. **Sửa file**, lưu (Ctrl+S), **chạy script** của lượt; sửa tới khi **không còn dấu ✗**.
4. **Commit** (chỉ thêm đúng file của lượt mình):

```powershell
git add <file-cua-luot>
```

```powershell
git commit -m "Luot N: <noi dung> (Sang)"
```

5. **Push** rồi **nhắn nhóm** "đã push lượt N":

```powershell
git push
```

Nếu `git push` báo `rejected`: chạy `git pull` rồi `git push` lại.

**Quy tắc khi sửa CSV:** xóa hết dấu `…` ở ô mình điền; ô có dấu phẩy thì bọc trong `"…"`; nhiều giá trị nối bằng `;`;
mã viết hoa chép đúng; owner là **chức danh** (ví dụ "Trưởng phòng …"), không phải IT hay Data Engineering; không sửa gì trong `du-lieu/`.

---

## 3. Lượt 2 · Chu trình 2 · Rủi ro AI (khoảng 18 phút)

Đọc kỹ **Phần D** trong `HUONG-DAN-CHI-TIET.md` (bảng mã và câu hỏi dẫn đường).

- [ ] `git pull`, rồi `code du-lieu/su-co.csv` để đọc 6 sự cố (cột `tom_tat`)
- [ ] `code ngay-07/su-co.csv`, với mỗi dòng S1–S6 điền:
  - [ ] `loai_rui_ro`: 1–3 mã trong `CONG_BANG`, `GIAI_THICH`, `BEN_VUNG`, `RIENG_TU`, `AN_NINH`, `AO_GIAC`, `SO_HUU_TRI_TUE`, `TRACH_NHIEM`
  - [ ] `giai_doan_goc`: **một** mã trong `DINH_HINH`, `DU_LIEU`, `XAY_DUNG`, `KIEM_DINH`, `TRIEN_KHAI`, `GIAM_SAT`, `THU_HOI`
  - [ ] `kiem_soat_le_ra`: kiểm soát cụ thể lẽ ra chặn được
  - [ ] `nhom_nist`: hỏi "hệ thống có tạo sinh nội dung không?" rồi chọn nhóm 600-1 hoặc `RMF_…` (danh sách trong Phần D)
  - [ ] `muc_luat_vn`: `CAO`, `TRUNG_BINH`, `THAP` hoặc `KHONG_AP_DUNG`
- [ ] Chạy kiểm tra:

```powershell
python scripts/kiem_su_co.py
```

  Đạt khi in hai dòng "Loại rủi ro gặp nhiều nhất" và "Giai đoạn phát sinh nhiều nhất", không còn ✗.
- [ ] Commit và push:

```powershell
git add ngay-07/su-co.csv
```

```powershell
git commit -m "Luot 2: Chu trinh 2 rui ro AI (Sang)"
```

```powershell
git push
```

- [ ] Nhắn nhóm: **"đã push lượt 2"** (Phương làm lượt 3).

---

## 4. Lượt 5 · Datasheet, kết luận, Y5–Y6 (khoảng 28 phút)

Đọc kỹ **Phần G** trong `HUONG-DAN-CHI-TIET.md`. Trước khi làm, xin Nguyên phần **nháp 3 câu trả lời có số** từ lượt 4.

- [ ] `git pull`
- [ ] Chạy lại để có số liệu mới nhất, rồi mở file số liệu:

```powershell
python scripts/kiem_datasheet.py --bo-qua-datasheet
```

```powershell
code ket-qua/so-lieu-datasheet.md
```

- [ ] `code ngay-07/datasheet.md`, điền theo thứ tự:
  - [ ] Dòng **Nhóm:** BaChiEm; dòng **Phiên bản tập dữ liệu:** nguồn giữ lại, số hồ sơ sau lọc, ngày lập
  - [ ] **Mục 2 · Thành phần** trước (nhóm dưới 15%, tỷ số tỷ lệ duyệt dưới 0,8, dữ liệu thiếu dồn vào ai, biến đại diện): **mỗi ý có con số** lấy từ file số liệu
  - [ ] Mục 1, 3, 4, 5, 6, 7 (câu hỏi gợi ý trong Phần G). Mục 5 cần **ít nhất 2 việc không được dùng**. Mục 4 phải nói được nhãn có lặp lại thiên lệch không, bằng số
  - [ ] Dòng **Kết luận:** đúng một mã `DUNG_DUOC`, `DUNG_CO_DIEU_KIEN` hoặc `CHUA_DUNG_DUOC`, cả nhóm chốt
  - [ ] **Lý do kết luận:** 2–3 câu khớp số liệu
  - [ ] Xóa **hết** dấu `…` trong file
- [ ] `code ngay-07/yeu-cau-kiem-duoc.csv`, điền dòng **Y5, Y6** (điều kiện của kết luận) giống format Y1–Y4: chỉ số, **ngưỡng có số**, dữ liệu, owner chức danh, tần suất
- [ ] Chạy kiểm tra:

```powershell
python scripts/kiem_datasheet.py
```

```powershell
python scripts/kiem_yeu_cau_ai.py
```

```powershell
python -m labkit
```

  Đạt khi `kiem_yeu_cau_ai` in "6 yêu cầu đã điền" và labkit không còn ✗ ở vòng đời, sự cố, yêu cầu, datasheet (ba file Lab B còn ✗ là bình thường).
- [ ] Commit và push:

```powershell
git add ngay-07/datasheet.md ngay-07/yeu-cau-kiem-duoc.csv ket-qua/so-lieu-datasheet.md
```

```powershell
git commit -m "Luot 5: Lab A datasheet, ket luan, Y5-Y6 (Sang)"
```

```powershell
git push
```

- [ ] Nhắn nhóm: **"đã push lượt 5"** (Phương làm lượt 6).

---

## 5. Lượt 8 · Risk register (khoảng 18 phút)

Đọc kỹ **Phần J** trong `HUONG-DAN-CHI-TIET.md`.

- [ ] `git pull`
- [ ] Mở danh mục để biết các mã hệ thống A..: `code capstone/khung-ai/danh-muc-ai.csv`
- [ ] `code ngay-07/risk-register.csv`, điền R01–R08 (thêm R09… nếu muốn). Bắt buộc có:
  - [ ] ít nhất 1 rủi ro của **A10 DriverFast**
  - [ ] ít nhất 1 rủi ro của **một hệ thống khác có `muc_tac_dong = CAO`**
  - [ ] ít nhất 1 rủi ro của **một công cụ shadow** (dòng có `shadow_ai = CO`)
- [ ] Mỗi dòng đủ 8 cột: `ma_he_thong` (mã có trong danh mục), `rui_ro`, `nhom_nist`, `kha_nang` và `tac_dong` (**số nguyên 1–5**), `bang_chung` (**có con số**, rủi ro DriverFast lấy số từ `ket-qua/so-lieu-datasheet.md`), `kiem_soat` (ai làm gì, khi nào, ngưỡng bao nhiêu), `owner` (chức danh)
- [ ] Chạy kiểm tra:

```powershell
python scripts/kiem_risk_register.py
```

  Đạt khi in **bản đồ nhiệt 5×5** và không còn ✗. Rủi ro điểm ≥ 15 phải có kiểm soát viết cụ thể.
- [ ] Commit và push:

```powershell
git add ngay-07/risk-register.csv
```

```powershell
git commit -m "Luot 8: Lab B buoc 9 risk register (Sang)"
```

```powershell
git push
```

- [ ] Nhắn nhóm: **"đã push lượt 8"** (Phương làm lượt 9).

---

## 6. Cuối cùng (sau lượt 9 của Phương)

- [ ] `git pull`, rồi `code TEAM.md`, điền **phần của chị** dưới `### @ngocsangnguyen`: một việc cụ thể đã làm, một điều học được
- [ ] Commit và push:

```powershell
git add TEAM.md
```

```powershell
git commit -m "TEAM: muc INDIVIDUAL (Sang)"
```

```powershell
git push
```

- [ ] Nộp **link fork** trên LMS: https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-Day07-BaChiEm-AIGovernance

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
