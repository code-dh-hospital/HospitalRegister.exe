<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue. 📗: Nghiệp vụ, thao tác. 📕: Mô tả cơ sở dữ liệu) </div>

#

## [v.3.26.1231.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612311-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612311-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612311-NasDHSolutions.json)</sup></sup></sub>
- ✨: Register (tiếp nhận): phát hành cùng `DH.ChuKySo.dll` 24.26.1231.0 - khung chữ ký Viettel MySign trên phiếu hiện theo cấu hình của đơn vị: ảnh chữ ký nhân viên (bên trái, bên phải hoặc phía trên), người ký, chức danh, ngày ký, viền, dấu tích.
- 🐛: Ký PDF 1 người bằng Viettel MySign không kèm metadata nay ghi đúng mã nhân viên của người ký.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/316
- 📗: Không thêm bảng, cột.
- 📕: Cần `DH.ChuKySo.dll` 24.26.1231.0 và dịch vụ ký số Go 1.26.1231.2 trở lên. Cấu hình tại HospitalAdmin, chưa cấu hình thì khung ký giữ như cũ. Hướng dẫn: [Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md) ([Local Relative](../../Mo-ta-he-thong/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md))
  - ![Ô chữ ký mẫu theo 4 lựa chọn](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukyso-khungkyviettel-o-chu-ky-mau.png)
  - ![Chữ ký trên PDF - máy chủ Viettel giả lập](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukysogo-khungkyviettel-pdf-da-ky.png)

## [v.3.26.1231.0]()

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Khám bệnh (`Prescription.exe`):** `FrmKhamBenh` → Tab **Đăng ký** → radio **BANT** / **Tất cả** (danh sách chờ khám & khám 2 phòng) và tab **Bệnh án ngày (Hồ sơ EMR)**.
  - **Ngoại trú PHCN (`Prescription.exe`):** `FrmBANTPHCN` (nhận viện) & `FrmTKBANTPHCN` (tổng kết): nút **`In không ký ▼`** (`btnInTK`, `btnTomTatBA`), nút **`Bệnh án mẫu`**.
  - **Quản trị (`HospitalAdmin.exe`):** `XFrmOptionAdmin` → Tab **Khám bệnh** → nhóm **Bệnh án mẫu (PA 2)**.
  - **Phiếu nghỉ ốm (`CT07` — `HosReg.Code.dll`):** `FrmNghiOm` → nút **`In & ký số DH EMR ▼`** (`btnArr.btnInan`) và màn hình cấu hình **`XFrmPrintSignConfig`** (dùng chung toàn hệ thống qua `OTH.XForms.dll`).
- **Tầng UI — Trước vs Sau:**
  - **Danh sách BANT:** *Trước:* trùng 2 dòng BN khi chuyển phòng hoặc có nhiều bản ghi xử trí (`1×2` fan-out). *Sau:* hiển thị đúng 1 dòng/lượt khám, giữ nguyên cờ `chuyen` (`1/0`) cho ca khám 2 phòng.
  - **Popup menu In & Ký số (42 form / 46+ nút):** *Trước:* bấm `In & ký số DH EMR` để lại popup menu treo đè lên hộp thoại xem trước. *Sau:* popup menu đóng hoàn toàn trước khi mở hộp thoại in/ký số.
  - **Tóm tắt & Tổng kết BANT PHCN (`FrmTKBANTPHCN`):** *Trước:* `inTongKetBANT` hardcode `pSoHoa = false` (bấm ký số vẫn mở in thường) và nút `Tóm tắt` chưa có menu hợp nhất DH-EMR. *Sau:* cả 2 tờ hành chính/tổng kết PHCN đều đi đúng luồng ký số DH-EMR; nút `Tóm tắt` (`btnTomTatBA`) có menu hợp nhất (`In & ký số DH EMR`, `In không ký`, `Xem lại các file đã ký số...`, `Cấu hình In & Ký số`).
  - **Bệnh án mẫu (PA 2) cho PHCN:** *Trước:* chưa hỗ trợ PHCN; mô tả trong `HospitalAdmin` chưa ghi PHCN. *Sau:* `FrmBANTPHCN` (12/20 trường) & `FrmTKBANTPHCN` (20/20 trường) hiện nút **`Bệnh án mẫu`** tương thích song song cả mã danh mục cũ `mahsba = 9` và mới `mahsba = 29`; `XFrmOptionAdmin` hiển thị rõ **`Chung 20, RHM 21, YHCT 26/28, PHCN 9/29`**.
  - **Phiếu nghỉ ốm (`FrmNghiOm` — `CT07`):** *Trước:* chưa có nút hợp nhất `Xem lại` / `Hủy ký số DH EMR`; ký 2 chữ ký (`046`, `044`) gửi lưu trùng cả 2 lượt và trùng `MaPhieu` Liên 1/Liên 2. *Sau:* gắn menu hợp nhất (mặc định **TẮT**, `0%` đổi hành vi KH cũ); Liên 1 giữ `MaPhieu = makb`, Liên 2 tách `MaPhieu = {makb}_Lien2`; hỗ trợ xem lại, hủy ký gộp 2 liên (`state = 5`), và bổ sung liên kết **`Xem hướng dẫn triển khai & sử dụng (Wiki) ↗`** trên `XFrmPrintSignConfig` (bấm được cả ở chế độ Xem).
- **Cách bật / tắt & mặc định an toàn:**
  - `Zero-DDL 100%` (tương thích PostgreSQL `9.4+`, không tạo/sửa bảng, cột, index hay hàm SQL).
  - `0%` bắt buộc sửa file `.repx` đơn vị (giữ tương thích ngược `100%` với dữ liệu cũ và KH chưa bật DH-EMR / chưa bật `Bệnh án mẫu`).
  - Mặc định `PrintSignUnified` cho `HosReg.Code.FrmNghiOm` và `Prescription.FrmTKBANTPHCN.TomTatBA` đang **TẮT** (`Enabled = false`); Quản trị bật riêng trong `XFrmPrintSignConfig` khi đơn vị sẵn sàng.
  - **Lưu ý vận hành dịch vụ ký số:** khuyến nghị nâng cấp dịch vụ **`dh-chukyso-go >= 1.26.1229.0`** (nhánh QT10 `EMR_KY_THEO_QUY_TRINH=true`) trên server triển khai; bản vá C# này KHÔNG nâng cấp live service trên máy chủ khách hàng và giữ nguyên tương thích fallback cho server cũ.
  - **Lưu ý mẫu in `Prescription_TomTatBANTPHCN`:** Quản trị đơn vị lưu mẫu `.repx` có marker chữ ký lần đầu trước khi ký số độc lập (đồng nhất hành vi với `Prescription_TomTatBANTChung` và `Prescription_TomTatBANTYHCT`).

- **Bảng phiên bản đồng bộ DAG (13 repo — `TOLAPTRINH#314` / `PR #917`):**

| Tầng | Repo / Module | Phiên bản trước | Phiên bản mới |
| :---: | :--- | :---: | :---: |
| DLL | `OTH` | `1.26.1230.0` | `1.26.1231.0` |
| DLL | `OTH.XForms` | `1.26.1230.3` | `1.26.1231.0` |
| DLL | `OTH.XForms.v.1.0` | `1.26.1230.5` | `1.26.1231.0` |
| DLL | `XtraRPT` | `3.26.1231.0` | `3.26.1231.1` |
| DLL | `HosPre.DataAccess` | `1.26.1231.0` | `1.26.1231.1` |
| DLL | `HosReg.Code` | `3.26.1230.2` | `3.26.1231.0` |
| EXE | `Prescription` | `3.26.1231.1` | `3.26.1231.2` |
| EXE | `Register` | `3.26.1230.2` | `3.26.1231.0` |
| EXE | `Treatment` | `4.26.1231.1` | `4.26.1231.2` |
| EXE | `Printer` | `3.26.1231.2` | `3.26.1231.3` |
| EXE | `Diagnose` | `3.26.1231.0` | `3.26.1231.1` |
| EXE | `Laboratory` | `3.26.1231.0` | `3.26.1231.1` |
| EXE | `HospitalAdmin` | `3.26.1230.5` | `3.26.1231.0` |
- **Tài liệu hướng dẫn (Wiki):** https://i.dh-his.com/dh-assets/dh-huong-dan


### Phần 2 — Chi tiết thay đổi (Tầng Code, Phạm vi ảnh hưởng / Blast Radius & Kiểm chứng)

- **Tầng Code & phạm vi ảnh hưởng (blast radius):**
  - `[A]` **`HosPre.DataAccess`** (`DmBenhNhanAdapter.GetDSBenhNhan`, `GetDSBenhNhanCC`, `BNNoiTruAdapter.InsBANgoaiTru`): bỏ join `NV × TT` gây fan-out `1×2`, thay cờ `chuyen` bằng `EXISTS` 1:1 trên `current.chuyenphong`, đổi lọc ngày sang khoảng SARGable `>= :ngay_tu AND < :ngay_den` kèm neo index `KB.thangkt`/`KB.namkt` (nhánh không phải `p48h`), gỡ 2 `LEFT JOIN` chết; bổ sung kiểm tra idempotency `bnnoitru` và cập nhật `current.khambenh.maxt = '07'` trong cùng transaction có phạm vi `WHERE madv = :madv AND maphong = :maphong AND COALESCE(maba, '') = '' AND xoa = 0` (bảo toàn 100% quy tắc `TOLAPTRINH#299` / `PR #879`). Đồng bộ state `maxt` tại `Prescription/Forms/FrmKhamBenh.EmrBantTab.cs` & `UcEmrBantWorkspace.CoBenhAnHienTai`. **Blast radius:** chỉ ảnh hưởng truy vấn danh sách BN khám bệnh / cấp cứu và thao tác lập BANT.
  - `[B]` **`XtraRPT`** (`UnifiedPrintSignButtonHelper.DispatchMenuActionDeferred`), **`OTH`** (`ReportSignPresetCatalog.cs`), **`Prescription`** (`FrmTKBANTPHCN.cs`): trì hoãn callback popup menu qua `BeginInvoke` (có kiểm `IsDisposed`/`IsHandleCreated`, cờ chống re-entrancy `_isDispatchingMenuAction`, không dùng `Application.DoEvents()`) cho cả 3 nhánh menu (`UIContextMenu`, `DXPopupMenu`, `ContextMenuStrip`) — **blast radius:** khắc phục triệt để treo popup cho `42` form / `46+` nút toàn hệ thống. Sửa `inTongKetBANT(bool pSoHoa)` truyền đúng `pSoHoa` cho cả 2 tờ PHCN; bổ sung `InitUnifiedPrintSignTomTatBA`, `manv_bacsi` fallback, `ApDungCheckboxTomTatBenhAn`, `DHEmrContext` (`BA_NGOAITRU_PHCN`, `MaPhieu = "TOM_TAT"`) và preset `Prescription_TomTatBANTPHCN`.
  - `[C]` **`Prescription`** (`FrmBANTPHCN.cs`, `FrmBANTPHCN.BantMau.cs`, `FrmTKBANTPHCN.cs`, `FrmTKBANTPHCN.BantMau.cs`, `BantMauFieldRegistry.cs`, `BantMauRepository.cs`, `BantMauReportPreviewHelper.cs`, `FrmBantMauPicker.cs`, `FrmBantMauDesigner.cs`, `Prescription.csproj`) & **`OTH.XForms.v.1.0`** (`XFrmOptionAdmin.cs`): mở rộng 20 trường mẫu PHCN, xem trước 2 tờ `xtraPHCN_PhanChung` & `xtraPHCN_TongKetBA` (`0% PII` placeholder), dùng `DmHsbaResolver.IsBantMaHsbaPHCN` / `GetBantEquivalentMaHsba` (không hardcode `"29"`), cập nhật mô tả `grpBantMau`. **Blast radius:** chỉ kích hoạt khi Admin bật `khambenh_option.BantMauEnable = true`.
  - `[D]` **`XtraRPT`** (`ClsXtraRPT.chukyso.cs`, `ClsXtraRPT.void.baseCreateRptIn.cs`), **`HosReg.Code`** (`FrmNghiOm.cs`), **`OTH.XForms`** (`XFrmPrintSignConfig.cs`):
    - **Kiểm định nguyên tắc 3 tầng DH-EMR:** tuân thủ 100% — form C# truyền đủ `DHEmrContext` / `MaNvTrinhKy` / `NguoiThaoTac`; `XtraRPT` không tự khóa tài khoản/người ký theo thứ tự, không lọc `dmcts` mới, không gửi `manv_dang_nhap=""`, không chạm `kyso/api.go`; quyền ký do Go/NodeJS quyết định qua `EMR_KY_THEO_QUY_TRINH`.
    - **Blast radius `[D.1]` (`GoiKySoPdf` + nhánh fallback `ClsXtraRPT.chukyso.cs`):** tính `remainingSteps` thực tế sau probe và bổ sung tham số `autoSkipIntermediateSave` để gửi `isSaveFile = false` cho bước trung gian `0..N-2` và `isSaveFile = true` cho bước cuối `N-1` (vá lỗi trước đây `GoiKySoPdf` bỏ qua `laBuocCuoi` khi `KyTrungGianKhongLuuFile = false`). Giữ nguyên `100%` JSON payload cho phiếu 1 chữ ký, phiếu không có `EmrContext.IdHoSo` (BAĐT), trường hợp caller chủ động truyền `KySoOption.IsSaveFile`, và nhánh QT10 trên server mới. Nếu bước giữa lỗi (`step 1` throw), bước 0 không để lại file mồ côi trên server.
    - **`FrmNghiOm` (`CT07`):** tách helper `BuildNghiOmEmrContext(bool isLien2)` (Liên 1 = `makb`, Liên 2 = `{makb}_Lien2`, đúng `LoaiHoSoKcb`/`MaBa`), gắn `UnifiedPrintSignButtonHelper` (`FunctionKey = "HosReg.Code.FrmNghiOm"`), Preview Liên 1 rồi Liên 2 (`SkipAdminDesignPrompt = true`), `HuyKySoDhEmrNghiOm` idempotent qua `XMsgBox.Ques` + `MarkCancelledState` (`state = 5`), và bỏ các lệnh `CreateXtrRpt` thừa với `htPara` rỗng. Sửa null-check `option` trước `option.SkipAdminDesignPrompt` trong `ClsXtraRPT.void.baseCreateRptIn.cs`.
    - **`XFrmPrintSignConfig`:** gắn hyperlink `lnkHuongDanPrintSignWiki` trỏ tới `https://i.dh-his.com/dh-assets/dh-huong-dan` (`UseMnemonic = false`, `try/catch` + `XMsgBox.Warn`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/314
- 📗: `Zero-DDL 100%` (PostgreSQL `9.4+`) · `0%` bắt buộc sửa `.repx` · dùng `XMsg` / `XMsgBox` chuẩn hệ thống · không chạm `FrmCauHinhMay.cs` · không thêm biến môi trường ngoài `EMR_KY_THEO_QUY_TRINH`.
- 📕: Đã review độc lập chỉ-đọc (vá sạch 2 P0 + 8 P1 + 1 P0 bổ sung tại `GoiKySoPdf` và 1 lỗi z-order kiểm định E2E) · MSBuild Release `0` lỗi toàn DAG · Unit tests `15/15 PASS` · Benchmark đa DB (`77154`, `96148`, `96152`, `92007`) `EXACT MATCH`, nhanh hơn `1.8×–7.8×`, giảm buffers `3×–27×` (ca fan-out `1×2` giảm từ `2 → 1` dòng) · Test giao dịch khám 2 phòng `PASS` · 10 ảnh E2E WinForms `0% PII` (`HTTP 200`):

![Radio BANT trên FrmKhamBenh hết trùng 2 dòng](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-779_capture_agent-frmmain-9aud_1798664350067.png)

![Danh sách Tất cả trên FrmKhamBenh sạch 0 PII](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-780_capture_agent-frmmain-9aud_1798664356861.png)

![Kịch bản khám 2 phòng giữ chính xác cờ chuyển phòng](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-781_capture_agent-frmmain-9aud_1798664480013.png)

![FrmTKBANTPHCN mở từ mã danh mục 9 hiện đủ nút ký số và Bệnh án mẫu](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-783_capture_agent-frmmain-9aud_1798664616360.png)

![Menu hợp nhất DH-EMR trên nút Tóm tắt FrmTKBANTPHCN](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-784_capture_agent-frmmain-9aud_1798664654880.png)

![Popup menu đóng hoàn toàn sau khi bấm In và ký số DH EMR](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-785_capture_agent-frmmain-9aud_1798664676231.png)

![FrmBantMauPicker cho PHCN mã 9 xem trước 2 tờ không chứa PII](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-787_capture_agent-frmmain-kqh7_1798664838873.png)

![FrmNghiOm CT07 tích hợp nút hợp nhất In và ký số DH EMR](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-788_capture_agent-frmmain-kqh7_1798664866106.png)

![HospitalAdmin Tab Khám bệnh liệt kê phạm vi Chung 20 RHM 21 YHCT 26 28 PHCN 9 29](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-790_capture_agent-frmmain-pm8t_1798665055396.png)

![XFrmPrintSignConfig hiển thị liên kết Wiki hướng dẫn triển khai](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-791_capture_agent-frmmain-qtjh_1798665176550.png)

#

## [v.3.26.1230.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612302-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612302-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612302-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (TOLAPTRINH#313 · Item #386 · PA 1 · PR #912)

- **Vị trí trên phần mềm (UI HIS):** `DHG.Hospital Register` (`HospitalRegister.exe`) → menu **Báo cáo thống kê → Lượt đăng ký ban đầu** (`FrmLuotDangKy`, dùng chung với `Reports.exe` & `Prescription.exe`).
- **Mục đích đóng gói:** Phát hành đồng bộ **`HospitalRegister.exe v.3.26.1230.2`** tích hợp **`HosReg.Code.dll v.3.26.1230.2`** (không sửa mã nguồn C# của `Register`; giữ nguyên 100% thay đổi từ `TOLAPTRINH#283` bản `3.26.1230.1`).
- **Hành vi trước / sau trên màn hình `FrmLuotDangKy`:**
  - **Trước:** `ColumnSet0` (`Thông tin bệnh nhân`) gom cả `12` cột (`1.134 px`) với `FrozenColumns = 1`, khiến màn hình `1024×768` bị kín chỗ tới `Cmnd` — không cuộn ngang xem được `Quét CCCD`, `Đã khám`, `In 01/BV`, `KIOS`, `Thu phí`, `Miễn phí`, `Bhyt`, `Trẻ em`, `KSK`, `0-5..>=90`, `Ngày điều trị`, `Ngày hết thuốc`.
  - **Sau:** `ColumnSet0` giảm xuống đúng `3` cột đầu cố định bên trái (`Mã BN | ID | Họ tên` = `313 px`, giữ `"Tổng cộng:"` ghim trái), `ColumnSet1` mới (`Thông tin chi tiết` = `9` cột / `821 px`) cuộn ngang đầy đủ; `ColumnSet1..15` dịch sang `ColumnSet2..16`.
  - **Lưu ý khi xuất Excel dòng tổng theo group:** Header nhóm mới hiển thị `[Thông tin chi tiết] Quét CCCD / Đã khám / KIOS` (và `[Thông tin bệnh nhân] Họ tên`).
- **Phạm vi ảnh hưởng:** Mọi cơ sở y tế mở báo cáo **Lượt đăng ký ban đầu** từ `HospitalRegister.exe`, `Reports.exe`, hoặc `Prescription.exe` (đặc biệt trên màn hình `1024×768` / `1366×768`).
- **Yêu cầu CSDL:** **Zero-DDL 100%** (tương thích PostgreSQL `9.4+`, không chạy script SQL).
- **Bộ phiên bản tương thích (đồng bộ 3 EXE + 2 DLL):**
  | Module | Phiên bản trước | Phiên bản mới |
  | :--- | :---: | :---: |
  | `HosReg.Code.dll` *(đã phát hành)* | `3.26.1230.1` | `3.26.1230.2` |
  | `Statistics.dll` *(đã phát hành)* | `1.26.1224.0` | `1.26.1230.0` |
  | `Reports.exe` | `3.26.1230.0` | `3.26.1230.1` |
  | **`HospitalRegister.exe` (`Register`)** | `3.26.1230.1` | **`3.26.1230.2`** |
  | `Prescription.exe` (`Prescription`) | `3.26.1230.9` | `3.26.1230.10` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: `[Register | TOLAPTRINH#313 · Item #386 · PA 1 · PR #912]` Phát hành đồng bộ **`HospitalRegister.exe v.3.26.1230.2`** tích hợp `HosReg.Code.dll v.3.26.1230.2` (không sửa mã nguồn C# của `Register`, bảo toàn nguyên vẹn `3.26.1230.1`).
- 🐛: Kế thừa bản vá `HosReg.Code/Reports/FrmLuotDangKy.resx`: tách `ColumnSet0` (`12` cột / `1.134 px`) thành `ColumnSet0` (`3` cột cố định / `313 px`) + `ColumnSet1` (`Thông tin chi tiết`, `9` cột / `821 px`), dịch `ColumnSet1..15` → `ColumnSet2..16`, gỡ 2 entry đè ẩn cũ (`10:tuoi`, `9:mathe`), giữ nguyên `FrozenColumns = 1`, `CellLayoutMode = UseColumnSets`, và `ColumnSets["bntaikham"]`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/313
- 📗: Zero-DDL 100%, tương thích ngược PostgreSQL `9.4+`.
- 📕: Kiểm chứng E2E Trước vs Sau trên `FrmLuotDangKy` (`dh-his-bridge v3.31.7`, DB `tra_dongtay_dia_mathinh_03122025`, ngày `03/12/2025`, `403` dòng / `10` khoa/phòng, hồi quy `chkNhom`, `FilterRow`, checkbox lọc, Export Excel `.xls`/`.xlsx`, in Crystal Report `rptLuotDangKy`, `0% PII`, **4/4 ảnh S3 `HTTP 200`**):
  - ![Trước vs Sau (1024×768 cuộn ngang phải)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item-386/202612301154-1214_item386_01_before_vs_after_1024.png)
  - ![Sau (1366×768 đầu bảng & cuối bảng)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/item-386/202612301154-1215_item386_02_after_1366_start_vs_end.png)
  - ![Hồi quy chkNhom & FilterRow](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item-386/202612301154-1216_item386_03_regression_nhom_filterrow.png)
  - ![Export Excel (dòng tổng theo group) & In rptLuotDangKy](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item-386/202612301154-1217_item386_04_excel_group_totals_and_report.png)

## [v.3.26.1230.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612301-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (TOLAPTRINH#283)
- **Mục đích & màn hình:** `HospitalRegister.exe` (tích hợp `HosReg.Code/Forms/FrmCanLamSang.cs` — `KySoPhieuChiDinhClsHelper`) — phát hành đồng bộ chuẩn hóa luồng ký số Phiếu chỉ định CLS tại Tiếp nhận theo nguyên tắc **3 tầng DH-EMR**.
- **Mặc định bật/tắt:** Kích hoạt qua phím tắt `F2` / nút in ký số trên `FrmCanLamSang` khi cấu hình `cks.url`. Quy trình trình ký do Tầng 3 (`EMR_KY_THEO_QUY_TRINH` trên `dh-chukyso-go`) quyết định.
- **Yêu cầu CSDL / dịch vụ:** **Zero-DDL 100%** (PostgreSQL 9.4+). Tương thích `dh-chukyso-go v1.26.1228.1+`, `dh-emr-web-go` (`a134ab52ed`), `XtraRPT` (`PR #848`+) và `HosReg.Code`.
- **Hướng dẫn:** [Wiki dh-assets/dh-huong-dan](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki) · Đặc tả: [Mo-ta-chuan-hoa-ky-so-emr-3-tang-4-nhom-tolaptrinh-283.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-chuan-hoa-ky-so-emr-3-tang-4-nhom-tolaptrinh-283.md)
---
### Phần 2 — Chi tiết thay đổi
- ✨: [Register | TOLAPTRINH#283] Phát hành đồng bộ `HospitalRegister.exe` kèm `HosReg.Code`: chuẩn hóa `MaNvTrinhKy` trong `KySoPhieuChiDinhClsHelper` (`FrmCanLamSang.cs`) sử dụng `XtraRPT.Xtra.GetManvByTaikhoanlv(FrmMain.strUserName)` và bổ sung `TenPhieu = pDienGiai`.
- 🐛: Bỏ gán `MaNvTrinhKy = sMaBacSi` (bác sĩ chỉ định thay vì người đăng nhập thật) và bỏ khóa cứng `emrContext.NguoiKyTheoThuTu[1] = sMaBacSi;`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/283
- 📗: Zero-DDL 100%.
- 📕: Đã kiểm chứng E2E trên `HospitalRegister.exe` → `FrmDangKyBH` → `FrmCanLamSang` (`F2` → `XFrmPdfSignVerification`) trên `pkpn_26122026_full` (`0% PII`):
  - ![E2E DH.EMR & HosReg.Code (0% PII)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-283/202612300423-910_composed-283-emr-hosreg-v2.png)
  - ![E2E dh-emr-web-go Case 3 (0% PII)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-283/202612300609-911_dh_emr_web_go_case3_clean.png)

## [v.3.26.1230.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612300-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (TOLAPTRINH#302 · PR #889)
- **Mục đích & màn hình:** `Register` (`HospitalRegister.exe`) → **Đăng ký KCB** (`FrmDangKyBH`) và **Đăng ký KSK** (`FrmDangKyKSK`). Cho phép cắt mốc ngày vào viện khi kiểm tra bệnh án ngoại trú (`BANT`) chưa kết thúc (`ravien = 0`) từ `01/01/2027` mà không cần sửa dữ liệu lâm sàng 2025/2026 và không bị tái phát chặn khi hồ sơ cũ bị `TraVeDangDT` mở lại `ravien = 0` nhưng vẫn giữ `ngayrv`.
- **Mặc định:** **TẮT** (`null` khi chưa có dòng `register_option` trong `current.coderun`) — giữ nguyên 100% hành vi kiểm tra cũ cho các bệnh viện không cấu hình.
- **Cách bật / tắt (có hiệu lực ngay ở lần Lưu kế tiếp, không cần restart `HospitalRegister.exe`):**
  > Lưu ý: bảng `current.coderun` **không** có PK/UNIQUE trên cột `code`, nên dùng `DELETE` rồi `INSERT` (không dùng `ON CONFLICT`).
  ```sql
  -- BẬT cutoff 2027-01-01 (ví dụ PKĐK Phương Nam 96148 & PKĐK Nam Phương 96152):
  DELETE FROM current.coderun WHERE code = 'register_option';
  INSERT INTO current.coderun (code, description, value)
  VALUES ('register_option', 'Tuy chon phan he Nhan benh (TOLAPTRINH#302 / Item #362 PA 1)', '{"BantCheckFromDate":"2027-01-01"}');

  -- TẮT (quay về mặc định kiểm tra toàn bộ BANT):
  DELETE FROM current.coderun WHERE code = 'register_option';
  ```
- **Yêu cầu CSDL / tương thích ngược:** **Zero-DDL 100%** (PostgreSQL 9.4+). Giữ nguyên overload 2 tham số `ktBNNoiNgoaiTru(string, int)` cho `HosHrm` và caller cũ; nhánh kiểm tra nội trú (`pNamVien = 1`) không đổi. Giá trị JSON lỗi hoặc sai định dạng `yyyy-MM-dd` tự fail-closed về `null` (vẫn chặn chặt).
- **Phát hành đồng bộ (DAG):** `HosReg.DataAccess` → `HosReg.BusinessLogic` → `HosReg.Code` → `Register` (`HospitalRegister.exe`).
- **Phiên bản tương thích:** `HosReg.DataAccess v.1.26.1230.0`, `HosReg.BusinessLogic v.1.26.1230.0`, `HosReg.Code v.3.26.1230.0`, `Register v.3.26.1230.0`.
- **Hướng dẫn:** [Wiki dh-assets/dh-huong-dan](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki) · Theo dõi: [TOLAPTRINH#302](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/302)
---
### Phần 2 — Chi tiết thay đổi
- ✨: [Register] Phát hành đồng bộ `HospitalRegister.exe` kèm `HosReg.DataAccess`, `HosReg.BusinessLogic`, `HosReg.Code` hỗ trợ tùy chọn `current.coderun` (`code = 'register_option'`, khóa `BantCheckFromDate`, định dạng chặt `yyyy-MM-dd`, mặc định TẮT, fail-closed) bỏ qua kiểm tra BANT cũ trước ngày cấu hình tại `Đăng ký KCB` / `KSK`.
- 🐛: Khắc phục tình trạng chặn cứng khi đăng ký khám ngoại trú mới cho bệnh nhân còn hồ sơ BANT cũ `< 2027-01-01` (`ravien = 0`, kể cả ca bị `TraVeDangDT` mở lại từ năm 2025) khi đơn vị chuyển sang giám định BAĐT từ `01/01/2027`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/302
- 📗: Zero-DDL 100% (PG 9.4+). SARGable `AND nt.ngayvv >= :ngayvv_tu`, `Index Scan using bnnoitru_idx_fees1` (`0.098–0.099 ms`, 0 `Seq Scan`).
- 📕: Đã kiểm thử đơn vị 13/13 PASS, build Release 0 lỗi, review độc lập `PASS WITH P2` (0 P0/P1), kiểm chứng E2E trên DB clone `pkpn_26122026_full` (`96148`, 0% PII — Case 1 TẮT, Case 2 BẬT `2027-01-01` + Chỉnh lại OK, Case 3A biên `2027-01-01`, Case 3B/3C fail-closed):
  - ![Đối chiếu Trước/Sau (TẮT vs BẬT 2027-01-01)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item-362/202612291502-709_composed_horizontal_1798556559067.png)
  - ![Case 1 — Option TẮT (chặn cứng BANT cũ < 2027-01-01)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-362/202612291502-705_item362_case1_before_blocked_v2.png)
  - ![Case 2 — Option BẬT 2027-01-01 (Lưu thành công, maba=NULL)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-362/202612291502-706_item362_case2_after_saved.png)
  - ![Case 3A — Biên ngayvv = 2027-01-01 (vẫn chặn cứng)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-362/202612291502-707_item362_case3a_boundary_2027_blocked.png)
  - ![Case 3B — Fail-Closed ngày sai định dạng abc (vẫn chặn cứng)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-362/202612291502-708_item362_case3b_failclosed_invalid_blocked.png)

## [v.3.26.1229.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612290-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (TOLAPTRINH#284 · PR #856)
- **Màn hình:** Register → **Nhận bệnh** (Thêm / Chỉnh); Printer → **In phiếu KCB** (chuột phải lưới bệnh nhân → *Tra cứu lũy kế miễn cùng chi trả*, *Chỉnh thông tin*); Treatment → **Chỉnh đối tượng**, **Bảo hiểm 2**.
- **Mặc định:** bật sẵn, không có tham số mới. Kiểm tra thông tuyến khi lưu theo `reg.thongtuyen` (có KTTT thì mới ghi trường nguồn cổng); ngưỡng miễn = 6 x `luongtt`.
- **Yêu cầu CSDL / dịch vụ:** Zero-DDL, PostgreSQL 9.2+. Bảng `current.lichsuthongtuyen` không bắt buộc (thiếu thì chỉ ghi log cảnh báo). Cần kết nối cổng BHXH như hiện tại.
- **Phát hành đồng bộ (DAG):** `OTH.Adapter` → `HosReg.DataAccess` → `OTH.XForms` → `HosReg.Plus` → `HosReg.Code` → `Treatment`, `Prescription`, `HosPrinter` → `HospitalRegister.exe`, `Printer.exe`. Không có API mới dùng chéo giữa các DLL.
- **Hướng dẫn:** [Wiki dh-assets/dh-huong-dan](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki) · Mô tả: [Mo-ta-tolaptrinh-284-luy-ke-mcct-bao-toan-truong-kttt.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Mo-ta-tolaptrinh-284-luy-ke-mcct-bao-toan-truong-kttt.md)
---
### Phần 2 — Chi tiết thay đổi
- ✨: [Register] TOLAPTRINH#284: Cập nhật DLL `OTH.Adapter`, `HosReg.DataAccess`, `OTH.XForms`, `HosReg.Plus`, `HosReg.Code`: Nhận bệnh tự ghi nhận tiền lũy kế cùng chi trả từ cổng BHXH và không ghi đè trường nguồn KTTT khi sửa hành chính / KSK.
- 🐛: Mất lũy kế cổng (lưu `0`), Chỉnh ghi đè lũy kế/ngày miễn/thẻ gia hạn, KSK ghi `NULL` các trường KTTT.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/284
- 📗: Zero-DDL, không thêm tham số; câu cập nhật theo `(mabn, makb)` / `(mabn, maba)` dùng index sẵn có (Index Scan 0,024 ms trên ~894 nghìn lượt). Mô tả: [Mo-ta-tolaptrinh-284-luy-ke-mcct-bao-toan-truong-kttt.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Mo-ta-tolaptrinh-284-luy-ke-mcct-bao-toan-truong-kttt.md) (Local: [Mo-ta-he-thong](../../Mo-ta-he-thong/BHXH-THONGTUYEN/Mo-ta-tolaptrinh-284-luy-ke-mcct-bao-toan-truong-kttt.md))
- 📕: E2E cổng BHXH GIẢ LẬP trên DB tái hiện PKĐK Phương Nam `tmp_repro_pkpn_luyke_2812`: SAU sửa 27/27 PASS (TRƯỚC sửa 12/27 - tái hiện đúng lỗi); review độc lập chỉ-đọc 6 vòng (vòng cuối 0 P0/P1), đã xử lý 1 P0 + 4 P1 + các P2.
  - ![Thêm mới TRƯỚC/SAU](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-284/debug-image-register-frmdangkybh-truoc-sau-284-them-moi.png)
  - ![Chỉnh sửa hành chính TRƯỚC/SAU](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-284/debug-image-register-frmdangkybh-truoc-sau-284-chinh.png)
  - ![Vượt ngưỡng 6 x LCS TRƯỚC/SAU](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-284/debug-image-register-frmdangkybh-truoc-sau-284-vuot-nguong.png)

## [v.3.26.1228.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612280-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Cho phép cấu hình ánh xạ nhóm máy PACS (**Tab 3 `XFrmOptionPACS` — `Mapping Nhóm Máy (dmloaicls)`**) có hiệu lực đầy đủ khi bệnh viện dùng kết nối **`ECO_HL7`** (cả khi gửi chỉ định mới `CREATE_ORDER` lẫn hủy chỉ định `CANCEL_ORDER`, trường `OBR-24`), đồng thời giữ an toàn mặc định ECO và chặn ký tự đặc biệt HL7 làm lệch bản tin.
- **Phạm vi ảnh hưởng:** Tab 3 `XFrmOptionPACS` (`HospitalAdmin`) và luồng gửi/hủy chỉ định `ECO_HL7` (`Diagnose`, `Prescription`, `Treatment`, `Register`, `Fees`). Giữ nguyên `ORC-5=SC` khi gửi mới và `ORC-5=CA` khi hủy.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** — cấu hình lưu trong JSON `current.coderun` (`code = 'EOptionPACS'`), **0 query phát sinh mới** (dùng cache RAM TTL 60s sẵn có của `PacsOptionHelper`), tương thích hoàn toàn **PostgreSQL `9.4+`**.
- **Tương thích ngược:** Các bệnh viện `ECO_HL7` cũ **chưa có** hoặc để `ModalityGroupMap = null` vẫn giữ nguyên ánh xạ chuẩn ECO (`XQ/XQKTS → DX`, `CCT → CT`, `MRI → MR`, `SA → US`, `NS1 → ES`, `NS2 → ED`, `DT → ECG`, `DN → EEG`, `LX/CN/LHN/TL/DC → OT`, `MG → DX`); mở `XFrmOptionPACS` không còn tự bơm bộ mặc định VIETRAD (`XQ → DR`, `DT → TDCN`...).
- **Lưu ý quan trọng cho Tổ Triển Khai:** Rà soát lại **Tab 3 `Mapping Nhóm Máy (dmloaicls)`** tại các bệnh viện đang bật `ECO_HL7` mà **trước đây đã từng lưu giá trị nháp / thử nghiệm** (ví dụ `CCT → CTXXX` trên `emr_omon`) trước khi đưa vào vận hành chính thức, vì từ bản này `ECO_HL7` sẽ gửi đúng giá trị đã cấu hình trên Tab 3 vào `OBR-24`.
- **Bảng phiên bản tương thích (9 repo DAG — `PR #862` / `e2fb0abb1f`):**
  | Tầng | Module | Phiên bản mới |
  | :---: | :--- | :--- |
  | 1 | `OTH.Entity.dll` | `v.1.26.1228.1` |
  | 1 | `DH.PublicCLS.dll` | `v.3.26.1228.0` |
  | 2 | `OTH.XForms.v.1.0.dll` | `v.1.26.1228.2` |
  | 3 | `HospitalAdmin.exe` | `v.3.26.1228.4` |
  | 3 | `Diagnose.exe` | `v.3.26.1228.1` |
  | 3 | `Prescription.exe` | `v.3.26.1228.1` |
  | 3 | `Treatment.exe` | `v.4.26.1228.2` |
  | 3 | `Register.exe` | `v.3.26.1228.0` |
  | 3 | `Fees.exe` | `v.3.26.1228.1` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Register | `PR #862` (`e2fb0abb1f`)] Phát hành `Register.exe v.3.26.1228.0`: Đóng gói phát hành `Register.exe v.3.26.1228.0` tích hợp bộ DLL `PR #862` (`OTH.Entity v.1.26.1228.1`, `DH.PublicCLS v.3.26.1228.0`, `OTH.XForms.v.1.0 v.1.26.1228.2`). Không sửa mã nguồn C# của EXE này.
- 🐛: Khắc phục lỗi `ECO_HL7` bỏ qua `ModalityGroupMap` khi gửi mới (`DO56/LX` gửi `OBR-24=OT` thay vì `SC`, `CH3079/CCT` gửi `OBR-24=CT` thay vì `CTXXX`) và gửi thô `LX`/`CCT` khi hủy; chặn lệch số cột `|` bằng `SanitizeHl7Modality()` (`| ^ ~ \ &` + `char.IsControl`); vá P1 #1 tại `XFrmOptionPACS.LoadDataFromDB()` tránh ghi đè mặc định VIETRAD vào `current.coderun` của BV `ECO_HL7` cũ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1165
- 📗: Zero-DDL 100% — JSON `current.coderun` (`code = 'EOptionPACS'`), 0 query DB phát sinh mới (`EXPLAIN (ANALYZE, BUFFERS)`: `0.097 ms`, `shared hit=2`).
- 📕: Unit test `Yc1165Tests` **153/153 PASS**, review độc lập chỉ-đọc **`APPROVE_WITH_NOTES` (`0 P0 / 0 P1`)**, E2E WinForms trên clone `tmp_repro_yc1165` (`dh-his-bridge v3.31.3`, mock loopback, `0% PII`, **6/6 ảnh S3 `HTTP 200`**):
  1. ![So sánh Trước / Sau (Case 1 vs Case 2)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1292_debug-image-diagnose-yc1165-compare-before-after.png)
  2. ![Case 1 — Trước sửa (DO56→OT, CH3079→CT)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1288_debug-image-diagnose-yc1165-case1-before-clean.png)
  3. ![Case 2 — XFrmOptionPACS Tab 3 (ECO_HL7, caption/hint mới, SC)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1289_debug-image-admin-xfrmoptionpacs-yc1165-tab3-eco.png)
  4. ![Case 2 — XFrmOptionPACS Reset mặc định ECO_HL7](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1290_debug-image-admin-xfrmoptionpacs-yc1165-reset-eco.png)
  5. ![Case 2 — Sau sửa (DO56→SC, CH3079→CTXXX CREATE & CANCEL)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1291_debug-image-diagnose-yc1165-case2-after.png)
  6. ![Vá P1 #1 — Mở XFrmOptionPACS ECO_HL7 (ModalityGroupMap=null) giữ Mặc định ECO](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281230-1293_debug-image-admin-xfrmoptionpacs-yc1165-eco-null-map-safe.png)

## [v.3.26.1225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612250-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[HosReg.DataAccess / HosReg.BusinessLogic / HosReg.Code / Register]` Tích hợp chức năng xem danh sách, áp nhanh thông tin giấy chuyển tuyến từ tuyến dưới trong `FrmDangKyBH` (badge gọn `&LS ({0} CV)`, popup `FrmChonGiayChuyenTuyenTD`) và báo cáo `Báo cáo thống kê -> Danh sách giấy chuyển tuyến` (`FrmDSGiayChuyenTuyenTD`, xuất Excel UTF-8 XML) theo Phương án 2 (Zero-DDL, không thêm tham số).
- 🐛: Đảm bảo SQL parameterized 100% không `SELECT` cột `bytea`, pad `±1` tháng kỳ kế toán `(thangkt, namkt)` (bắt đúng hồ sơ lệch kỳ KT trên Viện YDHDT), `EXPLAIN` 0 `Seq Scan` trên DB 46.85 GB (`an_omon_full_07122026`), lọc ký tự điều khiển XML 1.0 trước khi xuất Excel, kiểm tra `IsNullDate`/`MinDate`/`MaxDate`, reset `iTuyenCMKT`/`iCsKCB` ở nhánh `cv.thongtu14 == "0"`, và cảnh báo mềm khi giấy quá 1 năm hoặc thiếu `manoigt`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1159
- 📗: Zero-DDL, không thêm tham số `current.system`/`coderun`; phân quyền menu `giaychuyentuyentd` mặc định bật theo `ClsBRole`.
- 📕: `Đăng ký KCB` -> chọn BN (`&LS (N CV)`) -> mũi tên `Lịch sử bệnh` -> `Giấy chuyển tuyến từ tuyến dưới` để xem/áp nhanh vào tab `Chuyển tuyến`; hoặc `Báo cáo thống kê -> Danh sách giấy chuyển tuyến` để tra cứu và xuất Excel UTF-8. Ảnh kiểm chứng E2E (0% PII):
  - So sánh Trước vs Sau áp nhanh: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/yeucau-1159/202612242329-1099_debug-image-register-yeucau-1159-before-after.png
  - Case 1 — Baseline trước sửa: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/yeucau-1159/202612242329-1078_capture_yc1159-baseline_1798151128986.png
  - Case 2 — Báo cáo `tmp_repro` (2 lượt): https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/yeucau-1159/202612242329-1086_capture_yc1159-repro_1798154669911.png
  - Case 2 — Badge `&LS (2 CV)` gọn, không cắt chữ: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/yeucau-1159/202612242329-1087_capture_yc1159-repro_1798154718363.png
  - Case 2 — Popup tắt gộp trùng (`2/2` lượt): https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/yeucau-1159/202612242329-1088_capture_yc1159-repro_1798154735751.png
  - Case 2 — Sau áp nhanh Tab Chuyển tuyến: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/yeucau-1159/202612242329-1089_capture_yc1159-repro_1798154756259.png
  - Case 2 — Báo cáo `db_vienydhdt_122026` (`243/243` lượt): https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/yeucau-1159/202612242329-1090_capture_yc1159-vien_1798154795892.png
  - Case 3 — Popup giấy quá 1 năm: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/yeucau-1159/202612242329-1091_capture_yc1159-vien_1798154838305.png
  - Case 3 — Cảnh báo mềm quá 1 năm: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/yeucau-1159/202612242329-1095_capture_yc1159-vien_1798154875000.png
  - Case 3 — BN 0 CV (khóa Chọn áp dụng): https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/yeucau-1159/202612242329-1096_capture_yc1159-vien_1798154897837.png
  - Case 3 — Giấy thiếu `manoigt` (cảnh báo mềm): https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/yeucau-1159/202612242329-1098_capture_yc1159-vien_1798154918413.png

## [v.3.26.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612240-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosReg.DataAccess / HosPre.DataAccess] Đồng bộ logic `GetLichSuBenh` (PA 3 Zero-DDL) hiển thị lịch sử KCB cho bệnh nhân CLS tự do / KSK chưa kết thúc khám trên cả `Register` và `Prescription`; tối ưu truy vấn bằng `LEFT JOIN LATERAL` + `UNION ALL`, fallback `PS.thangkt`/`PS.namkt`/`PS.maphong` và tham số hóa `:mathe` (luôn `.Trim()` và tách `-mabvdk`).
- 🐛: Khắc phục hồi quy từ `LOI#1014` làm mất bệnh nhân chỉ định CLS tự do / KSK khi `psdangky.ttkham = 0` trong chức năng xem lịch sử bệnh; giữ nguyên loại trừ ca BHYT mới đăng ký chỉ có công khám `KB`. Tài liệu đặc tả: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/REGISTER/Mo-ta-fix-lich-su-benh-cls-tu-do-ksk-loi-1160.md. Ảnh E2E (0% PII):
  - Entry 1 (`Register -> Đăng ký KCB -> [Lịch sử bệnh]`): ![Entry 1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612240525-1041_composed_horizontal_1798089925185.png)
  - Entry 2 (`Register -> Tra cứu lịch sử`): ![Entry 2](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612240525-1042_composed_horizontal_1798089927938.png)
  - Entry 3 (`Prescription -> Tra cứu lịch sử`): ![Entry 3](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612240525-1043_composed_horizontal_1798089930009.png)
  - Entry 4 (`Prescription -> Khám bệnh -> [Lịch sử bệnh]`): ![Entry 4](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612240525-1044_composed_horizontal_1798089931539.png)
  - DB2 O Mon 42.55 GB (`mathe` 14 lượt, che 100% PII): ![O Mon BHYT](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612240525-1040_capture_loi1160-omon-reg_1798089891516.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1160

## [v.3.26.1222.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612221-NasDHSolutions.json)</sup></sup></sub>
- ✨: LOI#1151: HospitalRegister.exe - Nhận bệnh lưu được đăng ký khi cổng BHXH trả mã 004 "Thẻ cũ còn giá trị sử dụng nhưng đã được cấp thẻ mới" (không còn bị chặn bởi reg.thongtuyen.ketqua = 1); thẻ mới đã hiệu lực thì hỏi cập nhật sang thẻ mới.
- 🐛: Đóng gói lại với DLL đã phát hành của LOI#1151 (OTH.XForms, HosReg.Code): hết chặn lưu 004, ngaybd_gh/ngaykt_gh ghi đúng (sửa khóa "ngaybd_gh", parse ngày an toàn), gtTheTuMoi rỗng không bị đổi thẻ. Mã lỗi thật 010/051/060/070 vẫn chặn.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1151
- 📗: Zero-DDL - không đổi cấu trúc CSDL, không thêm tham số.
- 📕: Chi tiết: [Mo-ta-loi-1151-luu-dang-ky-the-cu-con-han-the-moi-004.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Mo-ta-loi-1151-luu-dang-ky-the-cu-con-han-the-moi-004.md) (Local: [Mo-ta-he-thong](../../Mo-ta-he-thong/BHXH-THONGTUYEN/Mo-ta-loi-1151-luu-dang-ky-the-cu-con-han-the-moi-004.md)). E2E 14 ca: sau sửa 98/98 PASS.
  - ![Register 004 TRƯỚC/SAU](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1151/debug-image-register-frmdangkybh-truoc-sau-004.png)

## [v.3.26.1222.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật DLL `HosReg.DataAccess`: tối ưu `GetBenhNhanDK` dùng range SARGable `ngaydk` & `LEFT JOIN LATERAL`, giảm ~70% buffer I/O.
- 🐛: Khắc phục lỗi Danh sách tiếp nhận đăng ký (`FrmDangKyBH` / `FrmDangKyKSK`) và ô Phòng khám (`dgPhong`) hiển thị dư dòng tên bệnh nhân khi lập Bệnh án ngoại trú (BANT) (`HosReg.DataAccess`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1148
- 📗: Zero-DDL (không thay đổi cấu trúc CSDL, tương thích PostgreSQL `9.4+`).
- 📕: Thực hiện theo mô tả [Khắc phục lỗi Danh sách tiếp nhận đăng ký hiển thị dư dòng khi lập BANT](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/REGISTER/Mo-ta-loi-1148-register-ds-tiep-nhan-khong-du-dong.md)
![Đối chiếu Trước / Sau sửa LOI#1148](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1148/debug-image-register-frmdangkybh-so-sanh-truoc-sau.png)

## [v.3.26.1221.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612210-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Register / Tổng hợp EXE từ OTH.Adapter, DH.XML4750, HosReg.Plus, HosReg.Code] (18/12/2026 — Orca Item #172, Đợt 1) Tổng hợp triển khai kiểm tra giới hạn min/max nhập liệu 13 chỉ số sinh hiệu (`Soft`/`Hard`), `HA Tâm thu > Tâm trương` và tính `BMI` thuần C# (`< 1 ms`, `0` SQL) trên 6 màn hình Tiếp nhận / Hiệu chỉnh Đợt 1 (`FrmDangKyBH`, `FrmDangKyBANT`, `FrmDangKyKSK`, `FrmChinhNhapVien`, `FrmNhanBenh`, `FrmHieuChinhBN`). Thực hiện theo mô tả [CẤU HÌNH GIỚI HẠN MIN/MAX NHẬP LIỆU CHỈ SỐ SINH HIỆU (ĐỢT 1)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Mo-ta-cau-hinh-gioi-han-minmax-chi-so-sinh-hieu-dot1.md).
- 🐛: Đảm bảo công tắc mặc định `KichHoat = false` chạy 100% như cũ; khi `KichHoat = true` chống chặn kép tại `DH.XML4750.Helper` (`ValidateVitalSignsWithPrompt` / `TryParseMeasuredDecimal`) và quy đổi `cm ÷ 100 -> m` khi `FrmNhanBenh` import Excel; nâng `numNhipTho.MaxLength` `2 -> 3` ở các form Đợt 1; tách ghi nhật ký `current.nhatky` ngoài `tx.Commit()` khi lưu cấu hình (12/12 unit test PASS trong `DebugIssues/Issue172.SinhHieuMinMax.Tests/`) và dirty-check `XMsgBox.Ques` khi đóng `XFrmCauHinhSinhHieu` (Lưu và Đóng im lặng không popup phụ).
- ☑: Orca Item #172 — Triển khai Đợt 1 (Kế hoạch V3: Cấu hình giới hạn min/max nhập liệu chỉ số sinh hiệu).
- 📗: Zero-DDL 100% (PG 9.4+). Đọc/lưu 1 dòng JSON tại `current.coderun` (`code = 'sinhhieu_cauhinh_option'`), kiểm tra bắt buộc theo 5 tham số `current.system` hiện hành và ghi audit log `current.nhatky`. Xem tài liệu: [Mo-ta-cau-hinh-gioi-han-minmax-chi-so-sinh-hieu-dot1.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Mo-ta-cau-hinh-gioi-han-minmax-chi-so-sinh-hieu-dot1.md).
- 📕: Quản trị viên cấu hình tại `HosAdmin -> Hệ thống -> Cấu hình giới hạn chỉ số sinh hiệu`; phân hệ `Register` tự áp dụng ngay trên 6 màn hình tiếp nhận & hiệu chỉnh khi bật `KichHoat`.
![Tong hop E2E HosAdmin XFrmCauHinhSinhHieu](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-865_debug-image-hosadmin-xfrmcauhinhsinhhieu-tonghop.png)
![Tong hop E2E HosReg Soft va Hard R1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181139-908_debug-image-hosreg-sinhhieu-tonghop-r1.png)
![Tong hop E2E BANT KSK NhanBenh HoiLuu R2](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181202-918_debug-image-hosreg-dot1-morong-tonghop.png)
- Ảnh E2E chi tiết (S3 bucket `votranh415`, 0% PII):
  - `XFrmCauHinhSinhHieu` mặc định: ![844](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-844_debug-image-hosadmin-xfrmcauhinhsinhhieu-macdinh.png)
  - Tải mẫu chuẩn 13 chỉ số: ![845](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-845_debug-image-hosadmin-xfrmcauhinhsinhhieu-mauchuan.png)
  - Bắt lỗi `HardMin > SoftMin`: ![846](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-846_debug-image-hosadmin-xfrmcauhinhsinhhieu-loihardmin.png)
  - Lưu & mở lại `KichHoat = true`: ![847](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-847_debug-image-hosadmin-xfrmcauhinhsinhhieu-luukichhoat.png)
  - `XFrmCauHinhSinhHieu` hỏi lưu khi đóng Bước 1 (`XMsgBox.Ques` Lưu và Đóng im lặng / Bỏ qua): ![910](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181139-910_debug-image-hosadmin-xfrmcauhinhsinhhieu-hoiluu.png)
  - `XFrmCauHinhSinhHieu` hỏi lưu khi đóng Bước 2 qua `Esc` (Đóng không lưu / Hủy quay lại): ![912](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181202-912_debug-image-hosadmin-xfrmcauhinhsinhhieu-hoiluu-buoc2.png)
  - `FrmDangKyBH` chặn Hard + HA 100/120: ![850](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-850_debug-image-hosreg-frmdangkybh-chanhard.png)
  - `FrmDangKyBH` cảnh báo Soft 39.8°C: ![854](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-854_debug-image-hosreg-frmdangkybh-canhbaosoft.png)
  - `FrmHieuChinhBN` chặn Hard + tự mở `palSinhHieu` (0% PII): ![904](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181139-904_debug-image-hosreg-frmhieuchinhbn-chanhard.png)
  - `FrmChinhNhapVien` chặn Hard: ![858](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-858_debug-image-hosreg-frmchinhnhapvien-chanhard.png)
  - `FrmDangKyKSK` chặn Hard + HA 100/120: ![902](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181139-902_debug-image-hosreg-frmdangkyksk-chanhard.png)
  - `FrmNhanBenh` import Excel `280 cm -> 2.8 m` & chặn Hard (0% PII, ẩn path): ![917](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181202-917_debug-image-hosreg-frmnhanbenh-chanhard.png)
  - `FrmDangKyBANT` chặn Hard 7 chỉ số + tự mở `palChuyenTuyen`: ![906](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181139-906_debug-image-hosreg-frmdangkybant-chanhard.png)

## [v.3.26.1217.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612171-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Cập nhật nghiệp vụ từ thư viện `HosReg.Plus.dll`: khắc phục tình trạng màn hình **Hiệu chỉnh thông tin → Mở khóa đang khám** hiển thị hàng loạt hồ sơ Bệnh án ngoại trú (BANT) báo giả cuối ngày — chỉ hiển thị đúng các hồ sơ thực sự đang bị khóa (`dakham = 4`), hồ sơ khám ngoại trú thường bị sự cố sau khi in và hồ sơ nội trú chưa kết thúc, không hiển thị nhầm hồ sơ BANT đã khám bình thường.
- ✨: Tăng tốc độ tải danh sách **Mở khóa đang khám** (hỗ trợ cả lọc theo ngày và chế độ **Cả tháng** kể cả kỳ giao tháng) nhờ tối ưu câu truy vấn lấy dữ liệu tận dụng sẵn index ngày khám/kỳ kết toán trong `HosReg.Plus.dll` (không cần chạy script cập nhật CSDL).
- ☑: [hdhiswork/TOLAPTRINH#217](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/217)
- 📗: Zero-DDL — không thay đổi cấu trúc cơ sở dữ liệu.
- 📕: [Tài liệu mô tả thay đổi hệ thống (DH-02)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BANT/Mo-ta-tolaptrinh-217-va-bao-gia-bant-dakham-mokhoa.md) | ![So sánh Trước và Sau sửa Mở khóa đang khám](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-217/202612171326-359_debug-image-register-frmmokhoadangkham-truoc-sau-va-bant.png)

## [v.3.26.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành `HospitalRegister.exe` liên kết với `HosReg.Code.v.3.26.1217.0`, `DH.XML4750.v.1.26.1217.0`, `DataHelper.v.1.26.1217.1`, `OTH.Adapter.v.1.26.1217.0`, `OTH.XForms.v.1.26.1217.0`.
- 🐛: Đảm bảo khi sửa thông tin / đổi đối tượng từ BHYT (`01`) sang Thu phí (`06`) trên `FrmDangKyBH`, hệ thống tự động gọi `RemoveXML130()` xóa sạch dữ liệu `xml130` cũ tránh lỗi `onlyIn130`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/203
- 📗: Không thay đổi DDL mới trong EXE này. Mô tả: [Mo-ta-tolaptrinh-203-doisoat-xml130-khong-ho-so-vang-tang-toc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-tolaptrinh-203-doisoat-xml130-khong-ho-so-vang-tang-toc.md)
- 📕: Tiếp đón (`HospitalRegister.exe`) -> Đăng ký KCB (`FrmDangKyBH`) -> Sửa đổi đối tượng khám.
![E2E-4d Register Đổi đối tượng sang 06 gọi RemoveXML130](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-203/debug-image-bhxh-reg-e2e4d-doituong-removexml130.png)

## [v.3.26.1215.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612152-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ cập nhật `HosReg.Monitor.dll` (ghi `ngay` khi gọi số, dọn số cũ theo tên máy) & `HosReg.Code.dll` (`DeleteCalledMonitorAfterSave` an toàn khi lỗi mạng).
- 🐛: Sửa lỗi 2 máy tiếp nhận cùng phân khu trùng số Bàn xóa nhầm dòng gọi số của nhau trên TV; lỗi mất kết nối ngay sau khi Lưu đăng ký làm form kẹt ở trạng thái Thêm.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1118#issuecomment-62133 (hdhiswork/YEUCAU#1118)
- 📗: Zero-DDL; `current.monitor` ghi thêm `ngay = LOCALTIMESTAMP` khi gọi số. Thực hiện theo mô tả [MONITOR TIẾP NHẬN CHIA MÀN HÌNH PHÂN KHU – Cập nhật đợt 3 (review #62133)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Ordinal/Mo-ta-yeucau-1118-monitor-chia-phan-khu-tiep-nhan.md) ([Local Relative](../../Mo-ta-he-thong/Ordinal/Mo-ta-yeucau-1118-monitor-chia-phan-khu-tiep-nhan.md)).
- 📕: Mỗi máy tiếp nhận trong cùng phân khu đặt số Bàn/Quầy khác nhau theo [Hướng dẫn triển khai số Bàn/Quầy theo phân khu](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Ordinal/Huong-dan-trien-khai-yeucau-1118-monitor-phan-khu-so-ban.md) ([Local Relative](../../Mo-ta-he-thong/Ordinal/Huong-dan-trien-khai-yeucau-1118-monitor-phan-khu-so-ban.md)).
- Đã fix: cột STT hiển thị trọn `0000` ở font 48pt Bold trên TV 1366px chia 2 khu (Trước | Sau): ![stt48-truoc](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1118/debug-image-monitor-ucphankhumonitor-stt48pt-truoc.png) ![stt48-sau](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1118/debug-image-monitor-ucphankhumonitor-stt48pt-sau.png)
- Font 36pt Bold (Trước | Sau): ![stt36-truoc](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1118/debug-image-monitor-ucphankhumonitor-stt36pt-truoc.png) ![stt36-sau](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1118/debug-image-monitor-ucphankhumonitor-stt36pt-sau.png)

## [v.3.26.1215.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bản phát hành **`XtraRPT.dll v3.26.1215.1`** (Item #100 PA 1 — hotfix tương thích ngược mẫu `.repx` cũ `<<SIGN>>` nhỏ) tích hợp sẵn **`OTH.XForms.dll v1.26.1214.1`** (tự nhận diện mọi khổ giấy PDF & nhóm `Ép khổ in nhanh (1 chạm)` `A4/A5 Đứng/Ngang`, `F5–F8`, lưu cục bộ `Vừa trang (Fit)`) cho phân hệ Tiếp nhận / Đăng ký (HospitalRegister.exe): nâng ngưỡng nhận diện WYSIWYG 100% lên 2 chiều **`rawW >= 120 pt && rawH >= 36 pt`** (`~167×50` trăm-inch), đồng thời áp dụng sàn cứu hộ Nhóm 1 theo khổ trang — **A5/trang nhỏ (`< 550 pt`): `176×58 pt`** (tự co tối đa `floor(pageW * 0.42)` khi trang rất hẹp), **A4/trang lớn (`>= 550 pt`): `190×62 pt`**, lấy `Math.Max(raw, min)` và mở rộng căn theo `TextAlignment` (giữ nguyên mép trên với `Top*` không đè tiêu đề bác sĩ, kẹp biên an toàn `[1, pageSize - boxSize - 1]`).
- 🐛: Khắc phục triệt để tình trạng các mẫu `.repx` cũ có nhãn `<<SIGN>>` nhỏ (hẹp ngang như Toa thuốc A5 `123×74` = `88.5×53.3 pt`, Phiếu CĐ CLS XN `97–131×30–42 pt`, Điện tim `62–102×39 pt`, Siêu âm `100×75 pt`, hoặc mảnh dọc như CLS `181×23 pt`, CLS TH `110×18 pt`) bị thu nhỏ chữ ký số "tí tẹo" sau khi lên `XtraRPT` bản PR #613. Vẫn bảo toàn 100% WYSIWYG cho mọi khung chủ đích `>= 120×36 pt`, Nhóm 3 `RawPdfBytes`, ẩn viền nét đứt C1 và lưới nét liền `XRTableCell`; đã kiểm chứng thực tế trên **3 CSDL bệnh viện / 38 mẫu `.repx` riêng biệt (55 control ký số)** (0 lỗi, 0 hồi quy, 0 chồng đè nhiều chữ ký, chuẩn cả `HundredthsOfAnInch` lẫn `TenthsOfAMillimeter`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/190
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL). Tài liệu đặc tả DH-02: [Hotfix tương thích ngược mẫu .repx <<SIGN>> nhỏ (PA 1)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-hotfix-tuong-thich-nguoc-mau-repx-sign-nho-item100-pa1.md) | [Kiến trúc ký số WYSIWYG VisualBrick.Rect (PA A + C1)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XtraRPT/Mo-ta-ky-so-wysiwyg-visualbrick-theo-cau-hinh-repx.md).
- 📕: Cập nhật gói cài đặt tự động kèm `XtraRPT.dll v3.26.1215.1` — không cần sửa các mẫu `.repx` cũ đang chạy tại bệnh viện; khi KTV kéo khung `<<SIGN>>` đạt đủ `>= 120×36 pt` trên Report Designer hệ thống tự động áp dụng WYSIWYG 100% (sai số `< 1 pt`).
![Item #100 PA 1 — Case 1: Toa thuốc A5 (123×74) Trước (88×53 pt) vs Sau (176×58 pt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item100-pa1/202612150257-188_debug-image-item100-pa1-case1-toathuoc-before-vs-after-v2.png)
![Item #100 PA 1 — Case 2: Phiếu CĐ CLS A5 mẫu gốc Trước (180×50 pt) vs Sau (180×58 pt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item100-pa1/202612150257-186_debug-image-item100-pa1-case2-cls-before-vs-after.png)
![Item #100 PA 1 — Case 3: Khung thiết kế chủ đích >= 120×36 pt WYSIWYG 100% (200×76 pt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item100-pa1/202612150257-189_debug-image-item100-pa1-case3-wysiwyg-200x76-v2.png)

## [v.3.26.1215.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ cập nhật `HosReg.Monitor.dll` & `HosReg.Code.dll` (cơ chế snapshot phiên gọi số `_calledMonitorPhanKhu`/`_calledMonitorBan`/`_calledMonitorSott` và hàm `ClsMonitor.DelMonitorBNTheoPhanKhuBan` không phụ thuộc cột `id`).
- 🐛: Sửa lỗi sau khi lưu đăng ký tiếp nhận (`FrmDangKyBH`) dòng bệnh nhân vẫn còn treo ở danh sách Đang phục vụ trên `Monitor` (bao gồm cả BN mới lẫn BN tái khám `iTaiKham == 1`), đồng thời dọn dòng cũ cùng `(phankhu, ban, module)` khi quầy gọi số kế tiếp để chống bóng ma 2 dòng cùng quầy.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1118#issuecomment-61955 (hdhiswork/YEUCAU#1118)
- 📗: Zero-DDL 100%; chỉ thực thi 1 câu `DELETE` gọn nhẹ trên `current.monitor` khi lưu sau gọi số; tương thích cả DB có cột `id` lẫn DB không có cột `id` (0 lỗi `42703`).
- 📕: Nhân viên tiếp nhận gọi số -> Lưu đăng ký thành công -> dòng bệnh nhân tự biến mất khỏi TV `Monitor` sau `<= 10` giây; đăng ký thủ công và `Chỉnh -> Lưu` không ảnh hưởng dòng quầy khác.
- Ảnh kiểm chứng E2E (Đối chiếu Trước vs Sau): ![compare_before_after_yeucau_1118_pa1a](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1118/202612150140-031_compare_before_after_yeucau_1118_pa1a.png)

## [v.3.26.1214.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612142-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bộ thư viện phát hành mới (`OTH.XForms.dll v1.26.1214.1`, `XtraRPT.dll v3.26.1214.2` tích hợp cả `v3.26.1214.1`) áp dụng kiến trúc ký số WYSIWYG 100% theo `VisualBrick.Rect` (`PA A + C1`, ẩn viền nét đứt thiết kế, bảo toàn lưới `XRTableCell`) và chuẩn hóa in PDF tự động nhận diện mọi khổ giấy + nhóm **`Ép khổ in nhanh (1 chạm)`** (`A4/A5 Đứng/Ngang`, `F5–F8`, lưu cục bộ `Vừa trang (Fit)`) trên `XFrmPdfSignVerification` cho các phiếu in/ký số trên phân hệ Tiếp nhận (`Register`).
- 🐛: Khắc phục đồng bộ lỗi `PrintDialog` chưa nhận đúng khổ giấy thiết kế, in ký số trực tiếp (`view == false`) bị rơi về A4, bỏ ép `WidthF < 120` & chống chồng đè/lệch khung chữ ký số trên khổ A5.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/190
- 📗: Không thay đổi cấu trúc CSDL (`0` DDL). Thực hiện theo mô tả [Kiến trúc ký số WYSIWYG 100% theo cấu hình mẫu in .repx (VisualBrick.Rect · PA A + C1)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XtraRPT/Mo-ta-ky-so-wysiwyg-visualbrick-theo-cau-hinh-repx.md) và [Chuẩn hóa in PDF tự detect mọi khổ & Nhóm Ép khổ in nhanh 1 chạm trên XFrmPdfSignVerification](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/OTH.XForms/Mo-ta-chuan-hoa-in-pdf-va-ep-kho-nhanh-xfrmpdfsign.md).
- 📕: Áp dụng trực tiếp cho các mẫu phiếu tiếp nhận, giấy nghỉ ốm và phiếu in/ký số dùng chung trên `Register`.
![Giao diện XFrmPdfSignVerification và bản in ép khổ giữ trọn chữ ký số thật](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612140901-r4_debug-image-item98-real-softdream-ui-and-force-print.png)

## [v.3.26.1214.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612141-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bộ thư viện phát hành mới (`OTH.XForms.dll v1.26.1214.1`, `XtraRPT.dll v3.26.1214.2` tích hợp cả `v3.26.1214.1`) áp dụng chuẩn hóa in PDF tự động nhận diện mọi khổ giấy (`A5/A4/Ngang/Custom`), nhóm **`Ép khổ in nhanh (1 chạm)`** (`A4/A5 Đứng/Ngang`, phím tắt `F5–F8`, lưu cục bộ `Vừa trang (Fit)`), thanh trạng thái `RibbonStatusBar` trên `XFrmPdfSignVerification` và kiến trúc ký số WYSIWYG 100% theo `VisualBrick.Rect` (`PA A + C1`, ẩn viền nét đứt thiết kế, bảo toàn lưới `XRTableCell`) cho các phiếu in/ký số trên phân hệ Tiếp nhận (`Register`).
- 🐛: Khắc phục đồng bộ lỗi `PrintDialog` chưa nhận đúng khổ giấy thiết kế, in ký số trực tiếp (`view == false`) bị rơi về A4, bỏ ép `WidthF < 120` & chống chồng đè/lệch khung chữ ký số trên khổ A5.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/186
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1131
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/610
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/612
- 📗: Không thay đổi cấu trúc CSDL (`0` DDL). Thực hiện theo mô tả [Chuẩn hóa in PDF tự detect mọi khổ & Nhóm Ép khổ in nhanh 1 chạm trên XFrmPdfSignVerification](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/OTH.XForms/Mo-ta-chuan-hoa-in-pdf-va-ep-kho-nhanh-xfrmpdfsign.md) và [Kiến trúc ký số WYSIWYG 100% theo cấu hình mẫu in .repx (VisualBrick.Rect · PA A + C1)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XtraRPT/Mo-ta-ky-so-wysiwyg-visualbrick-theo-cau-hinh-repx.md).
- 📕: Áp dụng trực tiếp cho các mẫu phiếu tiếp nhận, giấy nghỉ ốm và phiếu in/ký số dùng chung trên `Register`.
![Giao diện XFrmPdfSignVerification và bản in ép khổ giữ trọn chữ ký số thật](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612140901-r4_debug-image-item98-real-softdream-ui-and-force-print.png)

## [v.3.26.1214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bộ thư viện phát hành mới (`OTH.XForms.dll v1.26.1214.1`, `XtraRPT.dll v3.26.1214.2`) áp dụng chuẩn hóa in PDF tự động nhận diện mọi khổ giấy (`A5/A4/Ngang/Custom`), nhóm **`Ép khổ in nhanh (1 chạm)`** (`A4/A5 Đứng/Ngang`, phím tắt `F5–F8`, lưu cục bộ `Vừa trang (Fit)`), thanh trạng thái `RibbonStatusBar` trên `XFrmPdfSignVerification` và ký số WYSIWYG 1:1 theo cấu hình mẫu `.repx` cho các phiếu in/ký số trên phân hệ Tiếp nhận (`Register`).
- 🐛: Khắc phục đồng bộ lỗi `PrintDialog` chưa nhận đúng khổ giấy thiết kế, in ký số trực tiếp (`view == false`) bị rơi về A4, và chống chồng đè khung chữ ký số trên khổ A5.
- ☑: [dh-hos-code-only#610](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/610) | [dh-hos-code-only#612](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/612) | [hdhiswork/TOLAPTRINH#186](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/186) | [hdhiswork/LOI#1131](https://i.dh-his.com/hdhiswork/LOI/issues/1131)
- 📗: Không thay đổi cấu trúc CSDL (`0` DDL). Thực hiện theo mô tả [Chuẩn hóa in PDF tự detect mọi khổ & Nhóm Ép khổ in nhanh 1 chạm trên XFrmPdfSignVerification](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/OTH.XForms/Mo-ta-chuan-hoa-in-pdf-va-ep-kho-nhanh-xfrmpdfsign.md) và [Kiến trúc ký số WYSIWYG VisualBrick theo cấu hình .repx](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XtraRPT/Mo-ta-ky-so-wysiwyg-visualbrick-theo-cau-hinh-repx.md).
- 📕: Áp dụng trực tiếp cho các mẫu phiếu tiếp nhận, giấy nghỉ ốm và phiếu in/ký số dùng chung trên `Register`.
![Giao diện XFrmPdfSignVerification và bản in ép khổ giữ trọn chữ ký số thật](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612140901-r4_debug-image-item98-real-softdream-ui-and-force-print.png)

## [v.3.26.1213.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612131-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosReg.DataAccess, HosReg.BusinessLogic, HosReg.Code] Bổ sung link bấm trên 14 cột số lượng của báo cáo **Lượt khám theo bác sĩ** (`FrmLuotKhamTheoBacSi`) mở danh sách chi tiết đúng `N` bệnh nhân (`FrmDSBNKhamTheoBacSi`, tải on-demand tối ưu PostgreSQL, hỗ trợ tìm nhanh và Xuất Excel).
- 🐛: [HosReg.DataAccess] Fix lỗi đếm x2 lượt khám bệnh nhân có BANT (`bant = 1`) trên báo cáo **Lượt khám theo bác sĩ** (`GetLuotKhamTheoBacSi`), khớp 100% bản chuẩn `3.25.0713.0` (`629` lượt / `BHYT 603`, lệch `0`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/181
- 📗: Không thay đổi cấu trúc CSDL (0 DDL/DML); tối ưu điều kiện ngày SARGable (`EXPLAIN ANALYZE` ~5.4 ms tổng hợp / ~4.5 ms chi tiết).
- 📕: Vào `Báo cáo thống kê` → `Theo bác sĩ` (`FrmLuotKhamTheoBacSi`) → bấm `Xem` → bấm trực tiếp vào ô số lượng xanh `> 0` để đối soát danh sách chi tiết đúng `N` bệnh nhân. Thực hiện theo mô tả [FIX LỖI X2 LƯỢT BỆNH NHÂN CÓ BANT TRÊN BÁO CÁO LƯỢT KHÁM THEO BÁC SĨ & BỔ SUNG LINK LƯỚI XEM DANH SÁCH CHI TIẾT BỆNH NHÂN](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/REGISTER/Mo-ta-tolaptrinh-181-register-fix-x2-bant-luotkham-bs-va-drilldown-dsbn.md)
![Đối chiếu E2E 3 phiên bản 3.25.0713.0 vs lỗi 658 vs sau fix 629](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-181/202612131115-debug-image-register-luotkham-bs-doi-chieu-3ban.png)
![Lưới FrmLuotKhamTheoBacSi sau fix hiển thị 14 cột link xanh](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-181/202612131115-debug-image-register-luotkham-bs-link-xanh.png)
![Bấm link Tổng số = 72 mở đúng 72/72 bệnh nhân, BN BANT chỉ xuất hiện 1 dòng](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-181/202612131115-debug-image-register-luotkham-bs-drilldown-tong-72.png)
![Bấm link phân loại con Nam = 10 mở đúng 10/10 bệnh nhân Nam](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-181/202612131115-debug-image-register-luotkham-bs-drilldown-nam-10.png)
![Kiểm chứng chế độ Tài khoản thực hiện + Nhóm theo ngày mở đúng 9/9 bệnh nhân](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-181/202612131115-debug-image-register-luotkham-bs-drilldown-thuchien-nhomngay.png)

## [v.3.26.1213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật tích hợp `DH.ChuKySo v.24.26.1213.1` & `XtraRPT v.3.26.1213.1` cho phân hệ Tiếp nhận (`Register`), hỗ trợ ký số song song SoftDream (`loai = 0`) và Viettel MySign (`loai = 1`) với khung chữ ký 1:1 theo `XRLabel <<SIGN>>` (timeout `120s`).
- 🐛: Khắc phục lỗi hardcode `["loai"] = 0` trong luồng QT10 `kyTheoQuyTrinh` trên `XtraRPT` (đọc động `loai` từ `current.dmcts`), chuyển `MessageBox.Show` sang `XMsgBox` trên `DH.ChuKySo`, khắc phục lệch phiên bản phát hành `HospitalRegister.exe`, và đồng bộ bản vá `TOLAPTRINH#177` chống `read ECONNRESET` trên dịch vụ ký số.
- ☑: [hdhiswork/YEUCAU#1104](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1104) | [hdhiswork/TOLAPTRINH#177](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/177) | [PR C# #575](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/575) | [PR NodeJS #11](https://i.dh-his.com/code-dh-hospital/dh-javascript-sources/pulls/11)
- 📗: Không thay đổi cấu trúc CSDL (0 DDL); dùng chung `cks.url = http://<server>:8440` và `current.dmcts` (`COALESCE(loai, 0)`). Thực hiện theo mô tả [Tích hợp chữ ký số Viettel MySign & tối ưu dịch vụ ký số chung](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1104-tich-hop-cks-viettel-mysign.md).
- 📕: Ký số phiếu tiếp nhận, giấy nghỉ ốm, giấy KSK & hồ sơ EMR hoạt động ổn định song song SoftDream và Viettel MySign.
![Ký số trực tiếp trên Web DH-EMR và xác thực Viettel-CA 1/1](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-emrweb-hoso-kyso-viettel-live.png)

## [v.3.26.1211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612110-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612110-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosReg.Code] Bổ sung tham số hệ thống `bhxh.lay_sobhxh_theo_cccd` (mặc định `"0"` — không áp dụng) hỗ trợ tự động điền `Số BHXH` theo thứ tự ưu tiên `1. Số BHXH (dmbenhnhan.bhxh 10|12 số) -> 2. Số CCCD 12 số (loại trừ CMND 9 số & Hộ chiếu) -> 3. Số thẻ BHYT (trừ thẻ KT)` khi lập mới/sửa Phiếu nghỉ ốm (`FrmNghiOm`), Phiếu nghỉ dưỡng thai (`FrmNghiDuongThai`) và ngay sau khi lưu cập nhật CCCD bệnh nhân trên `FrmNghiOm`.
- 🐛: [HosReg.Code] Giữ nguyên 100% logic cũ khi tham số = `"0"`; không lấy nhầm CMND 9 số, Hộ chiếu hoặc thẻ tạm trẻ em `KT` vào `Số BHXH` khi bật tham số = `"1"`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1112
- 📗: Không thay đổi cấu trúc bảng (0 DDL). Bổ sung dòng tham số `bhxh.lay_sobhxh_theo_cccd` (`giatri = '0'`, `loai = '1'`, `module = '0'`) trong `current.system`. Thực hiện theo mô tả: [PHIẾU MÔ TẢ THAY ĐỔI HỆ THỐNG - LẤY SỐ BHXH THEO SỐ CCCD](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-lay-so-bhxh-theo-so-cccd-cv3220-gcs-nghiom.md) và [HƯỚNG DẪN SỬ DỤNG](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Huong-dan-su-dung-lay-so-bhxh-theo-so-cccd.md).
- 📕: `HospitalRegister` -> mở `Phiếu nghỉ ốm` / `Phiếu nghỉ dưỡng thai` -> bấm **[Thêm]**: khi `bhxh.lay_sobhxh_theo_cccd = 1` tự điền số BHXH theo ưu tiên `Số BHXH -> CCCD 12 số -> Thẻ BHYT` và in đúng lên `Register_PhieuNghiOm`.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1112/202612110857-debug-image-register-frmnghiom-thamso-1.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1112/202612110857-debug-image-register-phieunghiom-in-thamso-1.png)

## [v.3.26.1210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612100-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Register / HosReg.Code, HosReg.DataAccess] Bổ sung cột ẩn `tenbacsi` trong `ChiDinhCLSAdapter.GetChiDinhCLS` và Design Layout `FrmCanLamSang.resx` để binding trực tiếp họ tên Bác sĩ chỉ định trên form Chỉ định DVKT tự do (`FrmCanLamSang`) khi bật tham số `clstudobs = 1`.
- 🐛: [Register / HosReg.Code, HosReg.DataAccess] Khắc phục 2 lỗi trên form Chỉ định DVKT tự do (`FrmCanLamSang`): (1) không còn khóa `ReadOnly` ô Bác sĩ (`txtMaBacSi_KB`) và Mã bệnh ICD (`txtMaicd`, `txtMaICDPhu`, `txtMaNoiGt`) khi chọn dịch vụ CLS trước cho bệnh nhân thu phí/tự do (`iBHYT == 0`), cho phép nhấn `Enter` / `F2` mở ngay danh sách chọn; (2) bổ sung cập nhật `manv`, `maicd`, `kqcdoan`, `maicdp`, `kqcdoanp`, `manoigt` cho cả dòng `trangthai == 0` và `trangthai == 2` trong `ChiDinhCLSAdapter.Update` (đồng bộ `current.khambenh`) và `Dispose()` instance `frmCanLamSang` cũ khi mở lại từ `FrmDangKyBH` / `FrmDangKyKSK`, khắc phục dứt điểm lỗi bấm Chỉnh -> Lưu hoặc mở lại form bị mất thông tin Bác sĩ và ICD.
- ☑: [hdhiswork/LOI#1126 - Lỗi - Register: Form chỉ định DVKT tự do](https://i.dh-his.com/hdhiswork/LOI/issues/1126)
- 📗: Không thay đổi schema CSDL (0 DDL); đọc/ghi các cột `manv`, `maicd`, `kqcdoan`, `maicdp`, `kqcdoanp`, `manoigt` trên `current.chidinhcls` và đồng bộ `current.khambenh` (áp dụng khi `current.system.clstudobs = 1`).
- 📕: Vào phân hệ Tiếp nhận (`Register` -> `Đăng ký KCB` / `Đăng ký KSK`) -> chọn hồ sơ bệnh nhân -> bấm `Chỉ định DVKT tự do`: ở chế độ `Thêm`, chọn dịch vụ CLS trước vẫn nhấn `Enter` / `F2` tại ô Bác sĩ hoặc Chẩn đoán để mở danh mục chọn; ở chế độ `Chỉnh`, đổi Bác sĩ / ICD rồi bấm `Lưu` sẽ ghi nhận xuống CSDL và giữ nguyên khi đóng/mở lại form.
- Thực hiện theo mô tả [SỬA LỖI KHÓA CHỌN BÁC SĨ / ICD CHO BỆNH NHÂN MỚI, LƯU CẬP NHẬT CHỈNH SỬA VÀ HIỂN THỊ CHỈ ĐỊNH DVKT TỰ DO TRÊN REGISTER](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/REGISTER/Mo-ta-loi-1126-sua-loi-phim-tat-va-hien-thi-chi-dinh-dvkt-tu-do.md)
![KB1 — Thêm dịch vụ CLS trước không khóa ReadOnly & nhấn Enter mở danh sách ICD/Bác sĩ](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1126/202612100807-006_e2e_1126_kb1_them_cls_truoc_enter_mo_ds_icd_v2.png)
![KB2 — Bấm Chỉnh chọn Bác sĩ 027 & ICD K29.7 rồi Lưu đồng bộ 100% UI & CSDL](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1126/202612100813-015_e2e_1126_kb2_chinh_luu_dong_bo_ui_db.png)
![KB3 — Đóng & mở lại Form Chỉ định DVKT tự do giữ nguyên 100% Bác sĩ & ICD](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1126/202612100813-016_e2e_1126_kb3_mo_lai_form_giu_nguyen_bacsi_icd.png)

## [v.3.26.1209.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612092-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bộ thư viện QĐ 3556/QĐ-BYT & XML 130-4750 (`HosReg.Plus v1.26.1209.2`, `HosReg.Code v3.26.1209.3`, `OTH.Adapter v1.26.1209.1`): truyền đầy đủ `makb`/`maba` khi gọi `CapNhatTienLuyKeMienCungChiTra` từ `FrmDangKyBH` và `FrmHieuChinhBN` (tránh ghi đè đợt khám cũ và tương thích ngược overload 3 tham số).
- 🐛: Đóng dứt điểm lỗi nhị phân CLR `MissingMethodException` (`P0-1 / REG-1`) khi tra cứu thẻ BHYT / hiệu chỉnh bệnh nhân ở cả chế độ `V_APDUNG_QD3556 = NotUse` và `Use`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-58044 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới tại module EXE. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `HospitalRegister.exe` -> `FrmDangKyBH` & `FrmHieuChinhBN`: kiểm tra tra cứu thẻ BHYT, cập nhật lũy kế miễn cùng chi trả ở cả 2 chế độ `NotUse` và `Use`.

## [v.3.26.1209.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612091-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [HosReg.Code, HosReg.Plus] Đồng bộ `HosReg.Code.dll` (`v.3.26.1209.2`) và `HosReg.Plus.dll` (`v.1.26.1209.1`): sửa lỗi đăng ký KCB (`FrmDangKyBH`), đăng ký tái khám BANT (`FrmDangKyBANT`) và hiệu chỉnh thông tin (`FrmHieuChinhBN`) ghi nhận sai `tuyenxml = 1` và `muc_huong_188 = 50` khi bệnh nhân BHYT có giấy chuyển tuyến hợp lệ theo Nghị định 188/2025/NĐ-CP; đồng bộ 2 chiều UI khi thêm/xóa giấy chuyển tuyến và chốt chặn tính lại trước khi lưu.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1129
- 📕: Trên `HospitalRegister.exe`, khi nhập mới hoặc chỉnh sửa/hiệu chỉnh bệnh nhân BHYT trái tuyến có giấy chuyển tuyến hợp lệ (`manoigt != ""` và `trangthaichuyentuyen ∈ {2,3,4,5,6}`), cấp cứu hoặc giấy xác nhận lưu, phần mềm tự xóa nhãn `Trái tuyến` và ghi nhận `tuyen = 0, tuyenxml = 0, muc_huong_188 = 0` (Viện phí `Fees` tính đúng tuyến `0đ`).
  - ![Lưu mới có giấy chuyển](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1129/202612090924-LOI1129_10_LuuMoi_TC1a_Register_DB_PASS_overlay.png)
  - ![Fees đúng tuyến 0đ](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1129/202612090924-LOI1129_13_Fees_LuuMoi_TC1a_0d_overlay.png)
  - ![Fees đối chứng trái tuyến 50%](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1129/202612090924-LOI1129_14_Fees_LuuMoi_TC2_25300_overlay.png)

## [v.3.26.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật từ `HosReg.Code`: Không phát sinh tính năng mới.
- 🐛: Ký số BAĐT Phiếu nghỉ ốm (`FrmNghiOm`, In ▼ -> **BAĐT - Ký số Phiếu nghỉ ốm**) khi `nghiom.lien = 1`: liên 2 dùng lại hồ sơ của liên 1 (cùng FileName `EMR130018-<mabn>-<makb>-<maba>-<mabn>_<makb>_<sophieu>_NghiOm.pdf`) nên `HOSO.KySoEMR` lấy lại `filepath` liên 1 trong `badt_dhs.signs` và trả về liên 1 đã ký. Nay gọi in 1 lần (chỉ hỏi thiết kế trang in 1 lần): liên 1 qua `XtraRPT.PrintWithDefault`, liên 2 dựng lại cùng mẫu với `lien = 2` và ký bằng hồ sơ riêng (`..._NghiOm_Lien2`), EMR nhận và trả PDF liên 2; **BAĐT - Hủy Ký Phiếu nghỉ ốm** hủy gộp cả 2 liên (liên 2 chỉ hủy khi đang ở trạng thái đã ký). Liên 1 giữ nguyên tên cũ; `nghiom.lien = 0` không đổi.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1083#issuecomment-57915 (hdhiswork/YEUCAU#1083) (Phân tích và triển khai: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/515)
- 📗: Không thay đổi cấu trúc CSDL. Mô tả: [Mo-ta-yeucau-1083-ky-so-badt-cls-va-phieu-nghi-om.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KetNoi-EMR/Mo-ta-yeucau-1083-ky-so-badt-cls-va-phieu-nghi-om.md) ([Local Relative](../../Mo-ta-he-thong/KetNoi-EMR/Mo-ta-yeucau-1083-ky-so-badt-cls-va-phieu-nghi-om.md))
- 📕: Danh sách BN đã đăng ký / Khám bệnh -> Phiếu nghỉ ốm -> In ▼ -> BAĐT - Ký số Phiếu nghỉ ốm (ký liên 1, đóng PDF, phần mềm tự gửi ký liên 2). Launcher DebugIssues/Issue1083.Register_BADT_NghiOm_Lien2 12/12 ĐẠT (dữ liệu thật emr_omon, EMR giả, dọn lại dòng badt_dhs.signs):
  - ![Trước khi sửa: PDF liên 2 vẫn là Liên: 1](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1083/debug-image-register-frmnghiom-badt-lien2-pdf-truoc-1.png)
  - ![Sau khi sửa: EMR nhận và trả PDF liên 2](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1083/debug-image-register-frmnghiom-badt-lien2-pdf-sau-1.png)
  - ![Kết quả tự kiểm 12/12](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1083/debug-image-register-frmnghiom-badt-lien2-mockemr.png)
  - ![EMR thật: liên 2 đã ký (Liên: 2)](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1083/debug-image-register-frmnghiom-badt-lien2-emrthat.png)

## [v.3.26.1208.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612081-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành `HospitalRegister.exe` đồng bộ bộ thư viện QĐ 3556/4750 (`OTH.Entity`, `OTH.Adapter` — `ACheckTheBHYT2018.CapNhatTienLuyKeMienCungChiTra` giới hạn cập nhật `tongtienbn_luyke` và `ngaymienct` theo đúng `makb` / `maba` mới nhất).
- 🐛: Tránh ghi đè `tongtienbn_luyke` / `ngaymienct` vào các đợt khám / nội trú cũ khi tra cứu miễn cùng chi trả (`#57590`, `#57616`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-57590 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới tại module EXE. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `HospitalRegister.exe`: Tiếp nhận & check thẻ BHYT chỉ cập nhật lũy kế miễn cùng chi trả cho đúng đợt khám/nội trú hiện tại.
- ✨: Cập nhật từ `HosReg.Code`: Bổ sung **`BAĐT - Ký số Phiếu nghỉ ốm`** và **`BAĐT - Hủy Ký Phiếu nghỉ ốm`** trên `FrmNghiOm` (mở từ Danh sách BN đã đăng ký `FrmDangKyBH`), gửi ký số BAĐT qua `HOSO.KySoEMR` với mã mẫu `EMR130018`.
- 🐛: Không phát sinh.
- ☑: [YEUCAU#1083](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1083#issuecomment-56853 (hdhiswork/YEUCAU#1083))
- 📗: [Mo-ta-yeucau-1083-ky-so-badt-cls-va-phieu-nghi-om.md](../../Mo-ta-he-thong/KetNoi-EMR/Mo-ta-yeucau-1083-ky-so-badt-cls-va-phieu-nghi-om.md)
- 📕:
  - ![FrmNghiOm BAĐT Phiếu nghỉ ốm](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1083/debug-image-register-frmnghiom-kysobadt.jpg)
- ✨: Cập nhật từ `HosReg.DataAccess`: Không phát sinh tính năng mới.
- 🐛: Sửa lỗi SQL `42601: each UNION query must have the same number of columns` khi nạp `Danh sách bệnh nhân đăng ký` trên `FrmDangKyBH` (`DmBenhNhanAdapter.GetBenhNhanDK`, nhánh `pTaiKham == 1`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1124
- 📗: [Mo-ta-loi-1124-sua-sql-union-ds-dang-ky.md](../../Mo-ta-he-thong/REGISTER/Mo-ta-loi-1124-sua-sql-union-ds-dang-ky.md)
- 📕: Trên `FrmDangKyBH`, chọn tab `Danh sách bệnh nhân đăng ký` hoặc bấm Làm mới (`btnRefreshDK`) nạp danh sách bệnh nhân bình thường.
  - ![Danh sách bệnh nhân đăng ký](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1124/202612051326-395_debug-image-register-frmdangkybh-bridge-dsdangky.png)
  - 🎬 [Video kiểm chứng Bridge (48s)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1124/202612051326-397_video_agy-issue-1124-dangkybh_1796477211733.mp4)
- ✨: Cập nhật từ `HosReg.Code`: Hỗ trợ mở nhanh danh sách bác sĩ chỉ định và danh sách ICD bằng phím `Enter` / `F2` trên form Chỉ định DVKT tự do (`FrmCanLamSang`); giới hạn phím tắt `F2` gọi ký số CLS chỉ hoạt động ở trạng thái `Xem`.
- 🐛: Sửa lỗi `FrmCanLamSang` bị mất hiển thị Bác sĩ chỉ định, mã bệnh khi mở lại form hoặc sau khi lưu (`dgChiDinhCLS_SelectionChanged`), và lỗi chưa lưu chỉ định (trạng thái `Thêm`/`Chỉnh`) nhưng bấm `F2` vẫn gọi ký số `cks.chidinhcls` (`YEUCAU#990`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1126
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/990
- 📗: [Mo-ta-loi-1126-sua-loi-phim-tat-va-hien-thi-chi-dinh-dvkt-tu-do.md](../../Mo-ta-he-thong/REGISTER/Mo-ta-loi-1126-sua-loi-phim-tat-va-hien-thi-chi-dinh-dvkt-tu-do.md)
- 📕: Trên `Register` -> `Chỉ định DVKT tự do`: (1) Ở trạng thái `Thêm`/`Chỉnh`, `F2`/`Enter` mở danh sách bác sĩ/ICD và không gọi ký số khi chưa Lưu; (2) Sau khi Lưu hoặc mở lại form vẫn giữ đầy đủ Bác sĩ chỉ định và mã bệnh; (3) Kiểm thử lại luồng ký số `YEUCAU#990` (`cks.chidinhcls = 1|2`).
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1126/debug-image-register-frmcanlamsang-f2-enter-bacsi-icd.jpg)

## [v.3.26.1208.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật từ `HosReg.Code`: Hỗ trợ mở nhanh danh sách bác sĩ chỉ định và danh sách ICD bằng phím `Enter` / `F2` trên form Chỉ định DVKT tự do (`FrmCanLamSang`); giới hạn phím tắt `F2` gọi ký số CLS chỉ hoạt động ở trạng thái `Xem`.
- 🐛: Sửa lỗi `FrmCanLamSang` bị mất hiển thị Bác sĩ chỉ định, mã bệnh khi mở lại form hoặc sau khi lưu (`dgChiDinhCLS_SelectionChanged`), và lỗi chưa lưu chỉ định (trạng thái `Thêm`/`Chỉnh`) nhưng bấm `F2` vẫn gọi ký số `cks.chidinhcls` (`YEUCAU#990`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1126
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/990
- 📗: [Mo-ta-loi-1126-sua-loi-phim-tat-va-hien-thi-chi-dinh-dvkt-tu-do.md](../../Mo-ta-he-thong/REGISTER/Mo-ta-loi-1126-sua-loi-phim-tat-va-hien-thi-chi-dinh-dvkt-tu-do.md)
- 📕: Trên `Register` -> `Chỉ định DVKT tự do`: (1) Ở trạng thái `Thêm`/`Chỉnh`, `F2`/`Enter` mở danh sách bác sĩ/ICD và không gọi ký số khi chưa Lưu; (2) Sau khi Lưu hoặc mở lại form vẫn giữ đầy đủ Bác sĩ chỉ định và mã bệnh; (3) Kiểm thử lại luồng ký số `YEUCAU#990` (`cks.chidinhcls = 1|2`).
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1126/debug-image-register-frmcanlamsang-f2-enter-bacsi-icd.jpg)

## [v.3.26.1207.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Build và phát hành đồng bộ `HospitalRegister.exe` với bộ thư viện QĐ 3556 mới (`OTH.Entity`, `DH.PublicCLS`, `OTH.Adapter`).
- 🐛: Không.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167
- 📗: Không thay đổi cấu trúc CSDL. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `HospitalRegister.exe` đồng bộ phiên bản DLL QĐ 3556 mới nhất (tiếp nhận, check-in thẻ BHYT).
- ✨: Cập nhật từ `HosReg.Code`: Bổ sung **`BAĐT - Ký số Phiếu nghỉ ốm`** và **`BAĐT - Hủy Ký Phiếu nghỉ ốm`** trên `FrmNghiOm` (mở từ Danh sách BN đã đăng ký `FrmDangKyBH`), gửi ký số BAĐT qua `HOSO.KySoEMR` với mã mẫu `EMR130018`.
- 🐛: Không phát sinh.
- ☑: [YEUCAU#1083](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1083#issuecomment-56853 (hdhiswork/YEUCAU#1083))
- 📗: [Mo-ta-yeucau-1083-ky-so-badt-cls-va-phieu-nghi-om.md](../../Mo-ta-he-thong/KetNoi-EMR/Mo-ta-yeucau-1083-ky-so-badt-cls-va-phieu-nghi-om.md)
- 📕:
  - ![FrmNghiOm BAĐT Phiếu nghỉ ốm](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1083/debug-image-register-frmnghiom-kysobadt.jpg)
- ✨: Cập nhật từ `HosReg.DataAccess`: Không phát sinh tính năng mới.
- 🐛: Sửa lỗi SQL `42601: each UNION query must have the same number of columns` khi nạp `Danh sách bệnh nhân đăng ký` trên `FrmDangKyBH` (`DmBenhNhanAdapter.GetBenhNhanDK`, nhánh `pTaiKham == 1`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1124
- 📗: [Mo-ta-loi-1124-sua-sql-union-ds-dang-ky.md](../../Mo-ta-he-thong/REGISTER/Mo-ta-loi-1124-sua-sql-union-ds-dang-ky.md)
- 📕: Trên `FrmDangKyBH`, chọn tab `Danh sách bệnh nhân đăng ký` hoặc bấm Làm mới (`btnRefreshDK`) nạp danh sách bệnh nhân bình thường.
  - ![Danh sách bệnh nhân đăng ký](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1124/202612051326-395_debug-image-register-frmdangkybh-bridge-dsdangky.png)
  - 🎬 [Video kiểm chứng Bridge (48s)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1124/202612051326-397_video_agy-issue-1124-dangkybh_1796477211733.mp4)

## [v.3.26.1205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật từ `HosReg.DataAccess`: Không phát sinh tính năng mới.
- 🐛: Sửa lỗi SQL `42601: each UNION query must have the same number of columns` khi nạp `Danh sách bệnh nhân đăng ký` trên `FrmDangKyBH` (`DmBenhNhanAdapter.GetBenhNhanDK`, nhánh `pTaiKham == 1`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1124
- 📗: [Mo-ta-loi-1124-sua-sql-union-ds-dang-ky.md](../../Mo-ta-he-thong/REGISTER/Mo-ta-loi-1124-sua-sql-union-ds-dang-ky.md)
- 📕: Trên `FrmDangKyBH`, chọn tab `Danh sách bệnh nhân đăng ký` hoặc bấm Làm mới (`btnRefreshDK`) nạp danh sách bệnh nhân bình thường.
  - ![Danh sách bệnh nhân đăng ký](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1124/202612051326-395_debug-image-register-frmdangkybh-bridge-dsdangky.png)
  - 🎬 [Video kiểm chứng Bridge (48s)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1124/202612051326-397_video_agy-issue-1124-dangkybh_1796477211733.mp4)

## [v.3.26.1204.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612045-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612045-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612045-NasDHSolutions.json)</sup></sup></sub>
- ✨: QĐ 3556/QĐ-BYT (Phát hành đồng bộ `HospitalRegister.exe` kèm `HosReg.Code.dll` mới nhất): cập nhật điều kiện bắt buộc nhập họ tên cha hoặc họ tên mẹ trên `FrmNghiOm` sang kiểm tra tuổi `< 7` theo ngày sinh (`ccboNgaySinh`) và đồng bộ dữ liệu tra cứu/tiếp đón MCCT trên `FrmDangKyBH`.
- 🐛: Khắc phục lỗi `FrmNghiOm` kiểm tra thẻ chứa `"TE"` thay vì kiểm tra trẻ em dưới 7 tuổi theo Thông tư 25/2025/TT-BYT và QĐ 3556/QĐ-BYT.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167
- 📗: Không thay đổi cấu trúc CSDL tại `Register`. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: Tiếp nhận (`HospitalRegister.exe`) -> Đăng ký BHYT (`FrmDangKyBH` tra cứu MCCT) và Giấy chứng nhận nghỉ việc hưởng BHXH (`FrmNghiOm`: trẻ em `< 7` tuổi bắt buộc nhập họ tên cha hoặc mẹ).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-register-frmdangkybh-tracuumcct.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-register-frmnghiom-chancanhbaotre7tuoi.jpg)

## [v.3.26.1204.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612044-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612044-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612044-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ `HosReg.Code` (`FrmNghiOm` ký số BAĐT Phiếu nghỉ ốm `EMR130018`) và phát hành `HospitalRegister.exe`.
- 🐛: Không phát sinh.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1083
- 📗: [Mo-ta-yeucau-1083-ky-so-badt-cls-va-phieu-nghi-om.md](../../Mo-ta-he-thong/KetNoi-EMR/Mo-ta-yeucau-1083-ky-so-badt-cls-va-phieu-nghi-om.md)
- 📕:
  - ![FrmNghiOm BAĐT Phiếu nghỉ ốm](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1083/debug-image-register-frmnghiom-kysobadt.jpg)

## [v.3.26.1204.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612043-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612043-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612043-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật từ `HosReg.Code`: Bổ sung **`BAĐT - Ký số Phiếu nghỉ ốm`** và **`BAĐT - Hủy Ký Phiếu nghỉ ốm`** trên `FrmNghiOm` (mở từ Danh sách BN đã đăng ký `FrmDangKyBH`), gửi ký số BAĐT qua `HOSO.KySoEMR` với mã mẫu `EMR130018`.
- 🐛: Không phát sinh.
- ☑: [YEUCAU#1083](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1083#issuecomment-56853)
- 📗: [Mo-ta-yeucau-1083-ky-so-badt-cls-va-phieu-nghi-om.md](../../Mo-ta-he-thong/KetNoi-EMR/Mo-ta-yeucau-1083-ky-so-badt-cls-va-phieu-nghi-om.md)
- 📕:
  - ![FrmNghiOm BAĐT Phiếu nghỉ ốm](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1083/debug-image-register-frmnghiom-kysobadt.jpg)

## [v.3.26.1204.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612042-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612042-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612042-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Tổng hợp DLL: DH.PublicCLS] Đóng gói lại `Register.exe` với hotfix N1–N3 của `DH.PublicCLS` (YEUCAU #1081): chuẩn hóa tách hóa đơn theo `hdthudichvu = 1/2/3/4` + `dichvu`, sửa tên cột ngày fallback chẩn đoán `ngaygio`/`ngaykcb`, và loại bỏ wildcard `_` khi so khớp `soctvpcl`.
- 🐛: Đảm bảo phân hệ Tiếp nhận đồng bộ bản `DH.PublicCLS` mới nhất sau tái kiểm toán.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1081
- 📗: Không thay đổi DDL. Mô tả: [Mo-ta-yeucau-1081-pacs-gui-sau-thu-vien-phi.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-yeucau-1081-pacs-gui-sau-thu-vien-phi.md)
- 📕: Không thay đổi thao tác người dùng tại phân hệ Tiếp nhận.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-image-frmcanlamsang-canhbao-guitay-chuathu.png)
🎬 **Video kiểm thử E2E trên phân hệ thật (9/9 trường hợp · 02:00 · 1600×900 HD):** [debug-video-yeucau-1081-pacs-afterpayment-e2e-live.mp4](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-video-yeucau-1081-pacs-afterpayment-e2e-live.mp4)

## [v.3.26.1204.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612041-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Tổng hợp DLL: HosReg.Code, DH.PublicCLS, OTH.Entity] Cập nhật phân hệ Tiếp nhận (`Register.exe`) tích hợp chế độ gửi PACS sau khi thu viện phí (`ModernFramework + AfterPayment`), hộp thoại cảnh báo xác nhận `XMsgBox` HTML khi gửi tay dịch vụ chưa thu, cùng bản sửa sau review (C1–C4, H1/H4, M1–M3).
- 🐛: Đóng gói lại `Register.exe` với `HosReg.Code` và `DH.PublicCLS` mới nhất sau rà soát review (YEUCAU #1081).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1081
- 📗: Không thay đổi schema CSDL. Mô tả: [Mo-ta-yeucau-1081-pacs-gui-sau-thu-vien-phi.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-yeucau-1081-pacs-gui-sau-thu-vien-phi.md)
- 📕: Tại Tiếp nhận (`Register`), khi bật `AfterPayment`, chỉ định chưa thu sẽ chờ thu tại Fees; nếu cần gửi gấp, nhân viên chọn menu `Gửi PACS` và xác nhận trên hộp thoại cảnh báo.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-image-frmcanlamsang-canhbao-guitay-chuathu.png)
🎬 **Video kiểm thử E2E trên phân hệ thật (9/9 trường hợp · 02:00 · 1600×900 HD):** [debug-video-yeucau-1081-pacs-afterpayment-e2e-live.mp4](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-video-yeucau-1081-pacs-afterpayment-e2e-live.mp4)

## [v.3.26.1204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói phát hành lại `HospitalRegister.exe` đồng bộ đầy đủ với `DH.PublicCLS.dll` (`3.26.1203.1`), `OTH.XForms.v.1.0.dll` (`1.26.1203.0`) và `OTH.Entity.dll` (`1.26.1203.0`) trên `dhlibraries`.
- 🐛: Đảm bảo bản đóng gói CI `HospitalRegister.exe` mang đúng `DH.PublicCLS.dll v.3.26.1203.1` hỗ trợ mapping `EOptionPACS.ModalityGroupMap` theo `dmloaicls` và nút `Gửi Thông tin hành chính sang PACS`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058
- 📗: Đọc cấu hình JSON `EOptionPACS.ModalityGroupMap` trong `current.coderun`, tra cứu `current.dmcls.maloai` & `current.dmloaicls`. Tài liệu mô tả: [Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md)
- 📕: Đóng gói lại bộ cài `Register` đồng bộ đầy đủ DLL mới nhất từ `dhlibraries`.

## [v.3.26.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32612030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phân hệ Tiếp nhận (`HospitalRegister.exe`) sử dụng `DH.PublicCLS` mới hỗ trợ `EOptionPACS.ModalityGroupMap` (`dmloaicls.maloai -> orders[].group`), menu `Gửi Thông tin hành chính sang PACS` và kiểm tra điều kiện gửi PACS an toàn theo `kho`/`maloai`.
- 🐛: Tránh lỗi sai nhóm máy khi gửi chỉ định từ Tiếp nhận / Đăng ký khám và sử dụng `XMsgBox` HTML đồng bộ toàn hệ thống.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058
- 📗: Dùng cấu hình `EOptionPACS.ModalityGroupMap` trong `current.coderun` và kiểm tra dữ liệu chỉ định trước khi cập nhật hành chính PACS. Tài liệu mô tả: [Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md)
- 📕: Đóng gói phát hành EXE `Register` đồng bộ với thư viện lõi `DH.PublicCLS`.

## [v.3.26.1126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611260-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.PublicCLS] Đồng bộ thư viện `DH.PublicCLS` mới nhất chuẩn hóa tích hợp PACS VIETRAD (JSON thuần Mục 3.3.1–3.3.6 & đối tác [#55194](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058#issuecomment-55194 (hdhiswork/YEUCAU#1058))) trên 1 luồng điều phối chung với `ECO_HL7`: chuẩn hóa Order/Cancel JSON (`orderDate`, `priority`, `healthInsurance`, `status = 'NEW'/'CANCELLED'`, `orders[0].id = orderNumber` khớp `{serviceID}`), tùy chọn `WrapPatientInUpdateRequest`, `SecretKeyHeaderName`, `CustomHeaders`, parse Array/Object lỗi và bổ sung `EnrichBhytDates` (`current.bnnoitru` / `current.psdangky`).
- 🐛: [DH.PublicCLS] Khắc phục sai lệch payload JSON gửi/hủy chỉ định PACS Vietrad, lỗi đọc `data.error` dạng mảng/chuỗi và rollback `idpacs` an toàn khi đối tác từ chối, giữ tương thích ngược 100% với `ECO_HL7`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/355
- 📗: Đọc hạn thẻ BHYT từ `current.bnnoitru` / `current.psdangky`, cấu hình `current.coderun` (`EOptionPACS`), cập nhật/rollback `current.chidinhcls.idpacs` (`varchar(50)`). Không sửa hàm `badt_dhs.insertdiagnose`.
- 📕: Trên phân hệ Tiếp nhận / Chỉ định CLS (`Register`), khi chỉ định hoặc hủy dịch vụ PACS cấu hình `VIETRAD_JSON`, hệ thống đồng bộ gửi/hủy qua `DH.PublicCLS` thống nhất trên 1 luồng chung với `ECO_HL7`.
- Tài liệu mô tả: [Tích hợp PACS VIETRAD (JSON thuần) và InsertDiagnose - Issue #1058](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-publiccls-vietradjson-send-cancel-viewer.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-diagnose-vietradjson-fullflow.png)
![](https://images-worker.tlt15.workers.dev/i/01a2169b-9319-73e0-82ce-58431ecd581a)
![](https://images-worker.tlt49.workers.dev/i/01a2169b-5e8a-75c7-a427-af67d337bc37)

## [v.3.26.1125.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ thư viện `DH.PublicCLS` mới nhất: chuẩn hóa cô lập `idpacs` theo từng dòng dịch vụ và thống nhất cấu trúc HL7 `OBR-2` dạng `|[idpacs]^[idpacs]|` khi gửi chỉ định CĐHA sang PACS.
- 🐛: Khắc phục triệt để lỗi cập nhật đè `idpacs` giữa các CLS cùng đợt chỉ định (`idchidinh`) và đồng bộ chuẩn định dạng `OBR-2`, `ORC-12` trên phân hệ Tiếp nhận (`Register`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1052 , https://i.dh-his.com/hdhiswork/LOI/issues/1103
- 📗: Không thay đổi cấu trúc CSDL tại `Register`; sử dụng `current.chidinhcls` và `current.pacs_message_log`.
- 📕: Mở Tiếp nhận (`Register`) -> Chỉ định nhiều dịch vụ CĐHA cùng lúc -> Lưu -> Mỗi CLS nhận một `idpacs` riêng biệt và `OBR-2` hiển thị chuẩn `|[idpacs]^[idpacs]|`.
![Minh chứng kiểm thử](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1052/debug-image-publiccls-pacsdispatcher-bac-si-va-idpacs.png)

## [v.3.26.1124.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611241-NasDHSolutions.json)</sup></sup></sub>
# NHẬT KÝ MÃ NGUỒN - Register
### Ngày: 24/11/2026
- ✨: Đồng bộ thư viện DH.PublicCLS (v.3.26.1124.1): chuẩn hóa định dạng bác sĩ chỉ định ORC-12 (|[mabs]^[hoten_bacsi]|) khi tiếp nhận và chỉ định dịch vụ cận lâm sàng gửi sang máy chủ PACS.
- 🐛: Khắc phục triệt để lỗi lặp mã bác sĩ trong chuỗi HL7 ORC-12 tại phân hệ Tiếp nhận và đảm bảo bảo tồn IDPACS trong CSDL current.chidinhcls.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1052 , https://i.dh-his.com/hdhiswork/LOI/issues/1103
- 📗: current.chidinhcls (idpacs character varying(50)), current.dmnhanvien.
- 📕: Mở phân hệ Tiếp nhận (Register) -> Đăng ký bệnh nhân -> Chỉ định CĐHA tự do -> Bấm Lưu / Gửi PACS bản tin ORC-12 hiển thị chuẩn xác mã và họ tên bác sĩ.
![Minh chứng kiểm thử](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1052/debug-image-publiccls-pacsdispatcher-bac-si-va-idpacs.png)

## [v.3.26.1124.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ cơ chế gửi chỉ định sang PACS tự động và bảo tồn mã IDPACS khi tiếp đón, chỉ định dịch vụ tại phòng khám / tiếp nhận
- 🐛: Khắc phục lỗi lấy nhầm tên bác sĩ đăng nhập máy trạm khi gửi PACS (ORC-12) và lỗi nuốt exception không lưu được idpacs vào chidinhcls
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1052 , https://i.dh-his.com/hdhiswork/LOI/issues/1103
- 📗: current.chidinhcls (idpacs character varying(50)), current.dmnhanvien
- 📕: Tiếp đón, đăng ký khám bệnh và chỉ định cận lâm sàng ngoại trú đồng bộ với hệ thống PACS
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1052/debug-image-publiccls-pacsdispatcher-bac-si-va-idpacs.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1052/debug-image-prescription-frmchidinhcls-fullflow-integration.png)

## [v.3.26.1123.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuẩn hóa nhãn nút chức năng trên Form Tiếp nhận (FrmDangKyBH) từ "Chỉ định C&LS tự do" thành "Chỉ định &DVKT tự do". Tự động check Khám dịch vụ tại Tiếp nhận khi đối tượng có khamdichvu >= 1.
- ✨: Tự động đánh dấu tick Dịch vụ và lấy Đơn giá dịch vụ khi nhân viên Tiếp nhận mở form Chỉ định DVKT tự do (FrmCanLamSang) cho bệnh nhân có đối tượng cấu hình khamdichvu = 2 (Khám dịch vụ & chỉ định CLS DV), người dùng vẫn có thể bỏ tick dịch vụ khi cần thiết.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1032
- 📗: Không thay đổi cấu trúc bảng CSDL; đồng bộ xử lý khamdichvu từ bảng dmdoituong cho FrmDangKyBH và FrmDangKyKSK.
- 📕: Thực hiện theo mô tả [MỞ RỘNG CẤU HÌNH DANH MỤC ĐỐI TƯỢNG VÀ TỰ ĐỘNG CHECK DỊCH VỤ CẬN LÂM SÀNG KHI CHỈ ĐỊNH](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CAN_LAM_SANG/Mo-ta-Prescription-Register-tu-dong-check-dich-vu-khi-chi-dinh-cls-yeucau-1032.md)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/FOR_HIS_BUCKET/issues/issue-1032/debug-image-register-frmdangkybh-frmcanlamsang-chuyencls-dv.png)

## [v.3.26.1117.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611171-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Register & DH.PublicCLS] Đồng bộ thư viện DH.PublicCLS.dll (v.3.26.1117.0) cập nhật chuẩn hóa chuỗi chẩn đoán ICD và bản tin HL7 OMI^O23 gửi máy chủ PACS ECO.
- 🐛: [Register] Đảm bảo mã ICD chính đi liền ngay sau tên chẩn đoán chính theo định dạng "Chính (ICD chính) ; Phụ (ICD phụ)" khi FrmCanLamSang thực hiện gửi PACS tự động lúc Lưu (LOI #1096).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1096
- 📗: Không thay đổi CSDL; dữ liệu đọc từ current.psdangky và current.chidinhcls.
- 📕: Phân hệ Tiếp đón / Đăng ký khám (Register) đóng gói kèm DH.PublicCLS.dll mới nhất, tự động gửi bản tin chuẩn sang hệ thống PACS.

## [v.3.26.1117.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611170-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosReg.Code / HosReg.DataAccess] Tự động check và lock chkBHYeuCau ("Khám dịch vụ") khi đối tượng hoặc phòng khám có cấu hình dịch vụ trên FrmDangKyBH.
- 🐛: Đảm bảo áp đúng đơn giá công khám dịch vụ giadv, chống sai sót hoặc quên tick khám dịch vụ khi tiếp đón.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1008
- 📗: Đồng bộ trường khamdichvu từ current.dmdoituong vào psdangky.khamdv.
- 📕: Mở phân hệ Tiếp đón Register -> Đăng ký bệnh nhân -> Chọn đối tượng khám dịch vụ -> Kiểm tra ô "Khám dịch vụ" tự động tick và khóa.
- Thực hiện theo mô tả [TỰ ĐỘNG CHECK "KHÁM DỊCH VỤ" THEO CẤU HÌNH DANH MỤC ĐỐI TƯỢNG (YEUCAU #1008)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/REGISTER/Mo-ta-Register-Prescription-tu-dong-check-kham-dich-vu-dm-doi-tuong-yeucau-1008.md)
![Giao diện tiếp nhận tự động check và khóa Khám dịch vụ](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1008/debug-image-register-frmdangkybh-tudong-check-khamdichvu.png)

## [v.3.26.1111.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật DLL liên quan HosReg.Code: Bổ sung menu 'In - ký số', phím tắt F2 và hàm KySoPhieuChiDinhClsHelper ký số EMR trên FrmCanLamSang; chuẩn hóa sMaBacSi lấy đúng manv của tài khoản FrmMain.strUserName thay vì lấy tên tài khoản; loại bỏ LayPdfDaKy ở client; mở rộng tham số cks.chidinhcls = 2 tự động ký số ngay khi Lưu.
- 🐛: Đồng bộ tính năng menu In - ký số và tự động ký số chỉ định CLS cho phân hệ Tiếp nhận / Đăng ký khám giống như Prescription.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/990
- 📗: Cập nhật tham số cks.chidinhcls (bổ sung giá trị 2). Mô tả: [Mo-ta-YEUCAU-Issue-990-Tu-Dong-Ky-So-Chi-Dinh-CLS.md](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-YEUCAU-Issue-990-Tu-Dong-Ky-So-Chi-Dinh-CLS.md)
- 📕: Không sửa code C# Register; cập nhật DLL HosReg.Code. Thao tác: Tiếp nhận -> Chỉ định CLS -> nút In có menu 'In - ký số' (hoặc F2) / cks.chidinhcls = 2 -> Lưu -> tự động kích hoạt ký số EMR.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-990/debug-image-register-frmcanlamsang-tudongkyso.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-990/debug-image-register-hospitalregister-fullflow.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-990/debug-image-admin-thamso-cks-chidinhcls-giatri-2.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-990/debug-image-register-frmcanlamsang-bam-luu-tu-dong-ky-so.jpg)

## [v.3.26.1111.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật DLL liên quan HosReg.Code: Bổ sung menu 'In - ký số', phím tắt F2 và hàm KySoPhieuChiDinhClsHelper ký số EMR trên FrmCanLamSang; loại bỏ LayPdfDaKy ở client; mở rộng tham số cks.chidinhcls = 2 tự động ký số ngay khi Lưu.
- 🐛: Đồng bộ tính năng menu In - ký số và tự động ký số chỉ định CLS cho phân hệ Tiếp nhận / Đăng ký khám giống như Prescription.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/990
- 📗: Cập nhật tham số cks.chidinhcls (bổ sung giá trị 2). Mô tả: [Mo-ta-YEUCAU-Issue-990-Tu-Dong-Ky-So-Chi-Dinh-CLS.md](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-YEUCAU-Issue-990-Tu-Dong-Ky-So-Chi-Dinh-CLS.md)
- 📕: Không sửa code C# Register; cập nhật DLL HosReg.Code. Thao tác: Tiếp nhận -> Chỉ định CLS -> nút In có menu 'In - ký số' (hoặc F2) / cks.chidinhcls = 2 -> Lưu -> tự động kích hoạt ký số EMR.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-990/debug-image-register-frmcanlamsang-tudongkyso.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-990/debug-image-register-hospitalregister-fullflow.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-990/debug-image-admin-thamso-cks-chidinhcls-giatri-2.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-990/debug-image-register-frmcanlamsang-bam-luu-tu-dong-ky-so.jpg)

## [v.3.26.1109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Sổ phẫu thuật / Sổ thủ thuật hiển thị và xuất thêm Ngày/giờ chỉ định, Ngày/giờ kết thúc (dùng DH.ReportCLS 3.26.1106.0, DH.DALCLS 3.26.1106.1 trở lên) - đồng bộ với Reports.
- 🐛: Register chưa thấy cột Ngày/giờ chỉ định, Ngày/giờ kết thúc trên Sổ phẫu thuật / Sổ thủ thuật do bản phát hành trước còn kèm DH.ReportCLS / DH.DALCLS cũ (YEUCAU #1002 comment #52199).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1002#issuecomment-52199 (hdhiswork/YEUCAU#1002)
- 📗: Không sửa code Register: menu Sổ phẫu thuật / Sổ thủ thuật đã mở DH.ReportCLS.BaoCao.PT_TT.FrmSoPhauThuat_ThuThuat; phát hành lại để kèm DLL mới. Thực hiện theo mô tả [Mô tả yêu cầu 1002 - Sổ thủ thuật / phẫu thuật ngày chỉ định, ngày kết thúc](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CAN_LAM_SANG/Mo-ta-yeu-cau-1002-so-thu-thuat-phau-thuat-ngay-chi-dinh-thuc-hien.md)
- 📕: Không phát sinh cột mới (ngày chỉ định: COALESCE(chidinhcls.ngaykcb, chidinhcls.ngaycd); kết thúc: phauthuat.ngaygiokt). Thao tác: Register: Báo cáo -> Sổ phẫu thuật / Sổ thủ thuật (HosReg.Code FrmMain) -> chọn khoảng thời gian -> Xem.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1002/debug-image-register-prescription-frmsophauthuatthuthuat-so-phau-thuat.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1002/debug-image-register-prescription-frmsophauthuatthuthuat-so-thu-thuat.png)

## [v.3.26.1105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật DLL HosReg.Code (bản phát hành lại) - bắt buộc Số điện thoại + CCCD khi tiếp nhận KSK hợp đồng (Đăng ký KSK HĐ, Nhận bệnh bằng file Excel).
- 🐛: Khắc phục bản 3.26.1104.0 chưa chặn hồ sơ KSK HĐ thiếu CCCD / SĐT do gói phát hành vẫn kèm HosReg.Code.dll cũ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/994 (phản hồi tester: https://i.dh-his.com/hdhiswork/YEUCAU/issues/994#issuecomment-51874 (hdhiswork/YEUCAU#994); báo cáo: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/301)
- 📗: Cập nhật DLL liên quan: HosReg.Code (Classes/ClsKiemTraKskHopDong.cs, Forms/FrmDangKyKSK.cs, Forms/FrmNhanBenh.cs). Không thay đổi CSDL. Mô tả: [Mo-ta-Register-Bat-buoc-CCCD-SDT-tiep-nhan-KSK-hop-dong.md](../../Mo-ta-he-thong/REGISTER/Mo-ta-Register-Bat-buoc-CCCD-SDT-tiep-nhan-KSK-hop-dong.md)
- 📕: Sau khi cập nhật, kiểm tra: Đăng ký KSK HĐ bỏ trống Điện thoại / CMND -> Lưu phải báo lỗi; Nhận bệnh -> Danh sách (Excel) -> Kiểm tra dữ liệu phải báo dòng thiếu / sai.

## [v.3.26.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32611040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bắt buộc nhập Số điện thoại và CCCD khi tiếp nhận khám sức khỏe hợp đồng (form Đăng ký KSK HĐ và Nhận bệnh bằng file Excel) theo ràng buộc Cổng KSK Sở Y tế: số điện thoại 10 chữ số bắt đầu bằng 0; số giấy tờ bắt buộc; CCCD / Định danh 12 số phải khớp giới tính và năm sinh (số thứ 4: sinh 1900-1999 Nam 0 / Nữ 1, sinh 2000-2099 Nam 2 / Nữ 3; số thứ 5-6: 2 số cuối năm sinh). CMND 9 số và hộ chiếu chỉ kiểm định dạng như cũ. Dùng chung hàm `HosReg.Code.Classes.ClsKiemTraKskHopDong`.
- 🐛: Khắc phục tình trạng hồ sơ KSK hợp đồng lưu được khi thiếu CCCD / số điện thoại hoặc CCCD lệch giới tính - năm sinh, dẫn đến gửi Cổng KSK lỗi và phải chỉnh lại hàng loạt hồ sơ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/994 - Báo cáo: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/288
- 📗: Đọc `current.dmbenhnhan` (`dienthoai`, `cmnd`, `gioitinh`, `ngaysinh`), `current.psdangky.madvhd`; không thay đổi cấu trúc CSDL. Mô tả: [Mo-ta-Register-Bat-buoc-CCCD-SDT-tiep-nhan-KSK-hop-dong.md](../../Mo-ta-he-thong/REGISTER/Mo-ta-Register-Bat-buoc-CCCD-SDT-tiep-nhan-KSK-hop-dong.md)
- 📕: Register -> Đăng ký KSK HĐ -> bỏ trống / nhập sai Điện thoại hoặc CMND -> Lưu -> báo lỗi, không lưu. Register -> Nhận bệnh -> Danh sách (nạp Excel) có dòng thiếu / sai -> báo lỗi theo tên bệnh nhân, không cho Đăng ký khám.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-994/debug-image-register-frmnhanbenh-kiemtra-cccd-sdt-ksk.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-994/debug-image-register-frmdangkyksk-chan-thieu-sdt.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-994/debug-image-register-frmdangkyksk-chan-cccd-lech-gioi-tinh.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-994/debug-image-register-frmnhanbenh-kiem-tra-du-lieu-bao-loi.png)

## [v.3.26.1015.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610150-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610150-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Register & DH.PublicCLS] Cập nhật bản tin HL7 OMI^O23 gửi máy chủ PACS ECO chuẩn hóa trường phân đoạn OBR-47.1 phân định dịch vụ hưởng BHYT (giá trị 1) và dịch vụ viện phí / thu phí (giá trị 0) căn cứ đồng thời current.dmdoituong.bhyt IN (1, 2) và current.chidinhcls.bhyt = 1.

- 🐛: [Register & DH.PublicCLS] Khắc phục triệt để lỗi trường OBR-48 thừa số lượng (1.00) ở cuối segment OBR khiến OBR-47.1 bị nhận diện nhầm là 1 khi chỉ định CLS cho bệnh nhân thu phí hoặc dịch vụ BHYT không thanh trên phân hệ Tiếp đón / Đăng ký.

- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38

- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-48950 (hdhiswork/DUAN#38)

- 📗: current.dmdoituong (bhyt IN (1, 2)), current.chidinhcls (bhyt = 1).

- 📕: Thực hiện theo mô tả [Tự động gửi chỉ định PACS OnSaveOrder đa phân hệ](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-tu-dong-gui-chi-dinh-pacs-onsaveorder-da-phan-he.md)

## [v.3.26.1014.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610142-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [Register & HosReg.DataAccess] Sửa lỗi mất và nhảy mới mã idpacs của cận lâm sàng CĐHA cũ khi thêm CLS mới rồi nhấn [Lưu] trên phân hệ Tiếp nhận ngoại trú (FrmCanLamSang) bằng cách bổ sung cột idpacs vào base.arrField và kế thừa chính xác idpacs_cu khi delete & insert lại dòng cũ trong ChiDinhCLSAdapter.Insert.
- ✨: [Register & DH.PublicCLS] Đồng bộ thư viện DH.PublicCLS cập nhật phân đoạn OBR-47.1 gửi sang máy chủ PACS ECO phân định dịch vụ hưởng BHYT (1) vs dịch vụ viện phí (0) căn cứ đồng thời current.dmdoituong.bhyt IN (1, 2) và current.chidinhcls.bhyt = 1.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-48278 (hdhiswork/DUAN#38)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-48788 (hdhiswork/DUAN#38)
- 📗: current.dmdoituong, current.chidinhcls (bảo toàn cột idpacs và kiểm tra đối tượng BHYT khi gửi bản tin HL7 OMI^O23).
- 📕: Thực hiện theo mô tả [Tự động gửi chỉ định PACS OnSaveOrder đa phân hệ](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-tu-dong-gui-chi-dinh-pacs-onsaveorder-da-phan-he.md)


- 📕: Thực hiện theo mô tả [Tự động gửi chỉ định PACS OnSaveOrder đa phân hệ](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-tu-dong-gui-chi-dinh-pacs-onsaveorder-da-phan-he.md)

## [v.3.26.1014.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610141-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [Register & HosReg.DataAccess] Sửa lỗi mất và nhảy mới mã idpacs của cận lâm sàng CĐHA cũ khi thêm CLS mới rồi nhấn [Lưu] trên phân hệ Tiếp nhận ngoại trú (FrmCanLamSang) bằng cách bổ sung cột idpacs vào base.arrField và kế thừa chính xác idpacs_cu khi delete & insert lại dòng cũ trong ChiDinhCLSAdapter.Insert.
- ✨: [Register & DH.PublicCLS] Đồng bộ thư viện DH.PublicCLS cập nhật phân đoạn OBR-47.1 gửi sang máy chủ PACS ECO phân định dịch vụ hưởng BHYT (1) vs dịch vụ viện phí (0) căn cứ đồng thời current.dmdoituong.bhyt IN (1, 2) và current.chidinhcls.bhyt = 1.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-48278 (hdhiswork/DUAN#38)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-48788 (hdhiswork/DUAN#38)
- 📗: current.dmdoituong, current.chidinhcls (bảo toàn cột idpacs và kiểm tra đối tượng BHYT khi gửi bản tin HL7 OMI^O23).
- 📕: Thực hiện theo mô tả [Tự động gửi chỉ định PACS OnSaveOrder đa phân hệ](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-tu-dong-gui-chi-dinh-pacs-onsaveorder-da-phan-he.md)

## [v.3.26.1014.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610140-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Register & DH.PublicCLS] Bổ sung 2 trường dữ liệu định danh PV1-19 (AdmissionCode = makb) và OBR-19 (ParaClinReqCode = iddienbien hoặc makb.madv.maphong) vào bản tin HL7 OMI^O23 gửi máy chủ PACS ECO, chuẩn hóa đồng bộ 3 bên HIS - PACS - EMR.
- 🐛: Khắc phục sự cố PACS trả kết quả sang EMR bị thiếu thông tin định danh lượt khám (AdmissionCode) và mã đợt diễn biến chỉ định (ParaClinReqCode), đảm bảo EMR nhận diện và gắn kết quả CĐHA chính xác vào hồ sơ bệnh án.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-48617 (hdhiswork/DUAN#38)
- 📗: current.chidinhcls (iddienbien, makb, madv, maphong), current.khambenh (makb)
- 📕: Phân hệ Tiếp nhận: Tự động trích xuất ParaClinReqCode (sinh theo makb.madv.maphong khi ngoại trú) và AdmissionCode (makb) đóng gói vào phân đoạn PV1-19 và OBR-19 khi tự động gửi PACS lúc lưu chỉ định hoặc gửi lại thủ công.

## [v.3.26.1013.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Danh sách bệnh nhân đăng ký → Phiếu nghỉ ốm: bệnh nhân đã in phiếu thanh toán vẫn được Chỉnh phiếu nghỉ ốm, chỉ mở các thông tin không liên quan thanh toán BHYT (Người đại diện, Bác sĩ, Họ tên cha, Họ tên mẹ, Mẫu số); các ô thuộc XML11 thanh toán giữ khóa, Xóa vẫn chặn; chỉ khi chỉnh phiếu đã in phiếu thanh toán mới ghi nhật ký riêng (cũ -> mới) và nhắc In - ký số lại.
- 🐛: Bỏ khóa nút Chỉnh phiếu nghỉ ốm theo CheckDain6556 (psdangky.dain = 1) khi phiếu đã có số phiếu.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/959
- 📗: Cập nhật DLL liên quan: HosReg.Code (Forms/FrmNghiOm.cs). Thực hiện theo mô tả [Cho phép chỉnh phiếu nghỉ ốm sau khi in phiếu thanh toán](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/REGISTER/Mo-ta-Cho-phep-chinh-phieu-nghi-om-sau-in-phieu-thanh-toan.md)
- 📕: Không dùng tham số, không thay đổi CSDL; không sửa code Register.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-959/debug-image-register-frmnghiom-chinh-sau-in-phieu-thanh-toan.png)

## [v.3.26.1012.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610122-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610122-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610122-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [Register & HosReg.DataAccess] Sửa lỗi mất và nhảy mới mã idpacs của cận lâm sàng CĐHA cũ khi thêm CLS mới rồi nhấn [Lưu] trên phân hệ Tiếp nhận ngoại trú (FrmCanLamSang) bằng cách bổ sung cột idpacs vào base.arrField và kế thừa chính xác idpacs_cu khi delete & insert lại dòng cũ trong ChiDinhCLSAdapter.Insert.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-48278 (hdhiswork/DUAN#38)
- 📗: current.chidinhcls (bảo toàn cột idpacs khi cập nhật/chèn lại chỉ định CLS ngoại trú)
- 📕: Phân hệ Tiếp nhận ngoại trú: Khi bệnh nhân đã có chỉ định CLS CĐHA trước đó (đã gửi PACS và có mã idpacs), người dùng vào thêm chỉ định CLS khác rồi nhấn [Lưu], hệ thống bảo toàn 100% mã Accession Number (idpacs) của các dịch vụ đã chỉ định trước đó, chỉ cấp mới idpacs cho dịch vụ mới thêm.

## [v.3.26.1012.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610121-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Tiếp nhận ngoại trú: Đồng bộ trường OBR-5 trong bản tin HL7 gửi PACS hiển thị đúng trạng thái cấp cứu Y (Cấp cứu) và N (Thường) từ thông tin chỉ định CLS tiếp nhận.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-48154 (hdhiswork/DUAN#38)
- 📕: Tự động gửi OBR-5 chuẩn xác khi lưu chỉ định hoặc gửi lại chỉ định cận lâm sàng từ Tiếp nhận ngoại trú.

## [v.3.26.1012.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Tiếp nhận ngoại trú: Đồng bộ bản tin HL7 gửi PACS hiển thị đúng giới tính PID-8 (M/F) và tên dịch vụ OBR-4.2 không có tiền tố số thứ tự.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-48154 (hdhiswork/DUAN#38)
- 📕: Tự động gửi OBR-4.2 và PID-8 chuẩn xác khi lưu chỉ định cận lâm sàng từ Tiếp nhận ngoại trú.

## [v.3.26.1009.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610092-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Tiếp nhận ngoại trú: Sửa lỗi trường OBR-4.2 trong bản tin HL7 OMI^O23 gửi sang PACS hiển thị tên dịch vụ chỉ định cận lâm sàng thay vì tên khoa/đơn vị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-47973 (hdhiswork/DUAN#38)
- 📕: Tự động gửi OBR-4.2 chính xác khi lưu chỉ định cận lâm sàng từ Tiếp nhận ngoại trú.

## [v.3.26.1009.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610091-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Bổ sung lại mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị MaBVBH
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ thư viện PACS mới nhất với các overload tương thích ngược đa phân hệ
- 🐛: Khắc phục lỗi MissingMethodException khi bấm Lưu chỉ định cận lâm sàng tiếp nhận gửi PACS
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38
- 📗: Không thay đổi CSDL
- 📕: Phân hệ tiếp nhận bệnh nhân tương thích hoàn toàn dịch vụ PACS

## [v.3.26.1008.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610084-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610084-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610084-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuẩn hóa nhận diện thương hiệu DH.HIS và tương thích hiển thị phiên bản trên thanh trạng thái
- 🐛: Sửa lỗi System.FormatException khi parse phiên bản phần mềm trong FrmMain.dangNhap() và tmrTime_Tick()
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Không thay đổi CSDL
- 📕: Quản lý tiếp đón bệnh nhân và đăng nhập phân hệ Register
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-register-frmmain-home.png)

## [v.3.26.1008.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610083-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610083-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610083-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung thông tin khoa và phòng chỉ định cho bản tin HL7 OMI^O23 gửi sang PACS từ module Register
- 🐛: Khắc phục lỗi thiếu thông tin phòng và khoa tiếp nhận trong phân đoạn PV1 và ORC khi gửi PACS từ form tiếp nhận
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-47554 (hdhiswork/DUAN#38)
- 📗: Làm giàu dữ liệu phòng khám và đơn vị tiếp nhận từ dmphong và dmdonvi
- 📕: Tự động trích xuất mã phòng, mã khoa từ thông tin bệnh nhân tiếp nhận htCLS khi lưu hoặc gửi lại chỉ định PACS

## [v.3.26.1008.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610082-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610082-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610082-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị theo hợp đồng MaBVBH_ByHopDong
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1008.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610081-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalRegister & HosReg.Code] Tích hợp DLL HosReg.Code mới chứa nút động [Hủy gửi PACS] / [Gửi lại PACS] (btnPacsAction) trên FrmCanLamSang; tự động gửi PACS khi lưu OnSaveOrder và tự động Hủy PACS khi xóa chỉ định.
- 🐛: [HospitalRegister & HosReg.Code] Tránh trùng lặp gửi PACS khi lưu lại chỉ định đã có idpacs; đồng bộ cập nhật CSDL an toàn.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-46979 (hdhiswork/DUAN#38)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-46703 (hdhiswork/DUAN#38)
- 📗: Cập nhật và làm sạch cột idpacs trong bảng current.chidinhcls khi thực hiện hủy gửi hoặc gửi lại PACS.
- 📕: Thực hiện theo mô tả [Triển khai cơ chế tự động gửi chỉ định CĐHA sang PACS khi lưu phiếu OnSaveOrder đa phân hệ và chức năng Hủy/Gửi lại PACS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-tu-dong-gui-chi-dinh-pacs-onsaveorder-da-phan-he.md)
  - EXE HospitalRegister nạp thư viện HosReg.Code, DH.PublicCLS điều phối gửi PACS ngầm.
  - Ảnh GIF động kiểm chứng OnSaveOrder: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-38/pacs-prescription-flow.gif
  - Ảnh GIF động kiểm chứng Hủy/Gửi lại/Xóa CLS: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-38/pacs-cancel-resend-flow.gif
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)

## [v.3.26.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610080-NasDHSolutions.json)</sup></sup></sub>

- ✨: [HospitalRegister & HosReg.Code] Tích hợp DLL HosReg.Code mới chứa nút động [Hủy gửi PACS] / [Gửi lại PACS] (btnPacsAction) trên FrmCanLamSang; tự động gửi PACS khi lưu OnSaveOrder và tự động Hủy PACS khi xóa chỉ định.
- 🐛: [HospitalRegister & HosReg.Code] Tránh trùng lặp gửi PACS khi lưu lại chỉ định đã có idpacs; đồng bộ cập nhật CSDL an toàn.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-46979 (hdhiswork/DUAN#38)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-46703 (hdhiswork/DUAN#38)
- 📗: Cập nhật và làm sạch cột idpacs trong bảng current.chidinhcls khi thực hiện hủy gửi hoặc gửi lại PACS.
- 📕: Thực hiện theo mô tả [Triển khai cơ chế tự động gửi chỉ định CĐHA sang PACS khi lưu phiếu OnSaveOrder đa phân hệ và chức năng Hủy/Gửi lại PACS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-tu-dong-gui-chi-dinh-pacs-onsaveorder-da-phan-he.md)
  - EXE HospitalRegister nạp thư viện HosReg.Code, DH.PublicCLS điều phối gửi PACS ngầm.
  - Ảnh GIF động kiểm chứng OnSaveOrder: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-38/pacs-prescription-flow.gif
  - Ảnh GIF động kiểm chứng Hủy/Gửi lại/Xóa CLS: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-38/pacs-cancel-resend-flow.gif
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)

## [v.3.26.1007.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chuẩn hóa giao diện bản quyền DH.HIS Register (Đăng ký khám) khi kích hoạt DHHIS_BANQUYEN
- 🐛: Đồng bộ nhận diện thương hiệu DH.HIS, thanh trạng thái 4 ô logoDH và tiêu đề Form Home
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-47093 (hdhiswork/DUAN#34)
- 📗: Không thay đổi CSDL
- 📕: Chuẩn hóa nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN = 1
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)

## [v.3.26.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610070-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Register & HosReg.Code] Tích hợp cơ chế tự động gửi chỉ định CĐHA sang máy chủ PACS ở chế độ `OnSaveOrder` trên form chỉ định tiếp nhận `HosReg.Code.Forms.FrmCanLamSang` thông qua `DH.PublicCLS.Pacs.Services.PacsDispatcherHelper`.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-46703 (hdhiswork/DUAN#38)
- 📗: Tự động cập nhật cột `idpacs` trong bảng `current.chidinhcls` và lưu vết giao tiếp vào `current.pacs_message_log` (`action_type = 'CREATE_ORDER'`).
- 📕: Đồng bộ luồng gửi PACS nền không chặn giao diện (non-blocking background thread) cho phân hệ tiếp nhận khi nhân viên lưu chỉ định hoặc xóa chỉ định CLS.
- Thực hiện theo mô tả [Triển khai cơ chế tự động gửi chỉ định CĐHA sang PACS khi lưu phiếu (OnSaveOrder) đa phân hệ](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-tu-dong-gui-chi-dinh-pacs-onsaveorder-da-phan-he.md)

## [v.3.26.1006.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610062-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610062-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610062-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung tiếp nhận và truyền ngày đủ 5 năm liên tục khi kiểm tra thông tuyến BHYT tại các nút Kiểm tra thông tuyến trên phân hệ Tiếp nhận (Register) qua HosReg.Plus
- 🐛: Khắc phục lỗi khi gọi hàm setCheckMaThe kiểm tra thông tuyến trên màn hình Hiệu chỉnh thông tin bệnh nhân (FrmHieuChinhBN), đảm bảo bệnh nhân đã có ngày 5 năm trên hệ thống khớp đúng ngày 5 năm, không bị cảnh báo sai lệch thẻ hoặc hiện popup hỏi cập nhật ngày 5 năm
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015#issuecomment-46368 (hdhiswork/LOI#1015)
- 📗: Lấy giá trị ngày đủ 5 năm từ control cboNgay5Nam (tương ứng trường ngay5nam bảng current.psdangky) truyền vào hàm setCheckMaThe
- 📕: Phân hệ Tiếp nhận (Register) - Hiệu chỉnh thông tin bệnh nhân: hệ thống kiểm tra và khớp đúng ngày 5 năm, không cảnh báo sai lệch
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-prescription-frmhieuchinhbn-kttt-khop-ngay5nam.png)

## [v.3.26.1006.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN=1: nạp thư viện LibraryApp mới, tự động đổi hình nền đăng nhập FrmDangNhap theo tông màu y tế background_dh, chuẩn hóa thanh trạng thái Status Bar 4 ô với biểu tượng logoDH và gán tiêu đề Form Home DH.HIS Register.
- 🐛: Khắc phục lỗi kiểm tra kết nối ClsConnection.v_conn trong FrmDangNhap, đảm bảo phân hệ khởi chạy an toàn khi kiểm thử hoặc ngoại tuyến.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-46526 (hdhiswork/DUAN#34)
- 📗: Không thay đổi cấu trúc bảng hay dữ liệu PostgreSQL, cơ chế bản quyền chạy độc lập hoàn toàn với CSDL.
- 📕: Khi biến môi trường DHHIS_BANQUYEN=1:
  1. Giao diện đăng nhập FrmDangNhap chuyển sang hình nền nhận diện DH.HIS, loại bỏ thương hiệu cũ DHG Pharma.
  2. Tiêu đề Form Home chuyển thành DH.HIS Register.
  3. Thanh trạng thái Status Bar chuẩn hóa 4 ô: Tháng làm việc: MM/YYYY | Tài khoản đăng nhập: Fullname | [logoDH] Bản quyền © 2020-2026 thuộc về DH | Phiên bản: <version>.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)

## [v.3.26.1006.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật form nhận bệnh Excel: lấy chính xác mã xã dmxa4750.id khi tự động tra cứu từ địa chỉ
- 🐛: Khắc phục lỗi lấy nhầm mã xã 5 số khiến kiểm tra danh mục báo không tồn tại
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/902
![](https://i.vgy.me/Nr4xts.png)

## [v.3.26.1004.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật tiếp đón nhận bệnh bằng Excel: lưu dữ liệu tiêm chủng vào pskhamsuckhoe và tự động tra cứu mã xã từ địa chỉ
- 🐛: Khắc phục lỗi kiểm tra ràng buộc tiêm chủng/sinh hiệu khi để trống và lỗi lưu mặc định 0 thay vì NULL
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/902
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/FOR_HIS_BUCKET/issues/issue-902/debug-image-register-frmnhanbenh-bo-rang-buoc-sinh-hieu.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/FOR_HIS_BUCKET/issues/issue-902/debug-image-register-frmnhanbenh-bo-rang-buoc-tiem-chung.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/FOR_HIS_BUCKET/issues/issue-902/debug-image-register-frmnhanbenh-luu-pskhamsuckhoe-tiem-chung.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/FOR_HIS_BUCKET/issues/issue-902/debug-image-register-frmnhanbenh-tu-dong-tim-maxa-dia-chi.png)

## [v.3.26.1001.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610011-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610011-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610011-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đồng bộ logic kiểm tra Bệnh án ngoại trú (isBANT) theo dòng bệnh nhân đang chọn trên lưới tại form Hiệu chỉnh thông tin bệnh nhân (FrmHieuChinhBN - HosReg.Plus): khắc phục triệt để lỗi khi mở form từ Menu hệ thống (Cấu hình hệ thống > Hiệu chỉnh thông tin) nếu không check Cấp cứu thì sau khi bấm Lưu phần mềm tự động biến thành Cấp cứu.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1025
- 📗: Không thay đổi cấu trúc bảng CSDL; chuẩn hóa đồng bộ 3 bảng current.bnnoitru (tinhtrangvv), current.psdangky (tinhtrang), current.khambenh (tinhtrang): khi không check Cấp cứu (Bình thường) lưu tinhtrangvv='0', psdangky.tinhtrang=1, khambenh.tinhtrang=1; khi check Cấp cứu lưu tinhtrangvv='1', psdangky.tinhtrang=0, khambenh.tinhtrang=0.
- 📕: Register, Prescription > Cấu hình hệ thống > Hiệu chỉnh thông tin (FrmHieuChinhBN) & Bệnh án ngoại trú (FrmBenhAnNgoaiTru): lưu chính xác trạng thái Cấp cứu / Bình thường cho cả bệnh nhân BANT và bệnh nhân ngoại trú thường. Đóng gói EXE HospitalRegister.exe cùng HosReg.Plus.dll.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1025/debug-image-prescription-frmbenhanngoaitru-capcuu-bant.gif)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1025/debug-image-hosreg-plus-frmhieuchinhbn-capcuu-bant.gif)

<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue. 📗: Nghiệp vụ, thao tác. 📕: Mô tả cơ sở dữ liệu) </div>

## [v.3.26.1001.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32610010-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung tự động điền ngày 5 năm liên tục BHYT khi KTTT và nạp thông tin bệnh nhân cũ
- 🐛: Khắc phục triệt để lỗi mất ngày 5 năm, cảnh báo sai lỗi mạng khi bấm Bỏ qua và không lưu được thông tin thẻ BHYT
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015
- 📗: Bảng current.psdangky trường ngay5nam
- 📕: Đóng gói EXE Register với các DLL cập nhật: HosReg.DataAccess, HosReg.Code, HosReg.Plus
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-register-frmdangkybh-khamtiep-ngay5nam-1.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-register-frmdangkybh-khamtiep-ngay5nam-2.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-kttt-chedoxem-ngay5nam-1.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-kttt-chedoxem-ngay5nam-2.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmdangkybh-prescription-canhbao-ngay5nam.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-ketquathongtuyen-thanhcong.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-mokhoasua.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-tudongdien-ngay5nam.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-treatment-frmhieuchinhtt-ngay5nam-1.gif)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-kttt-ngay5nam.gif)

## [v.3.26.0930.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609301-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Khử trùng lặp danh sách tái khám Bệnh án ngoại trú (FrmDangKyBANT): bỏ hoàn toàn LEFT JOIN current.khambenh và các cột sinh hiệu thừa trong GetBNBenhAnNgoaiTru (HosReg.DataAccess), triệt tiêu tận gốc lỗi nhân đôi dòng bệnh nhân khi lần khám trước có từ 2 phòng khám trở lên.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1025
- 📗: Không thay đổi cấu trúc CSDL; tối ưu truy vấn GetBNBenhAnNgoaiTru: bỏ JOIN current.khambenh, không lấy các cột sinh hiệu (huyetap, mach, nhiptho, chieucao, vongdau, vongnguc, cannang, nhietdo, hb, fio2) vì FrmDangKyBANT không sử dụng và chỉ lấy tay trực tiếp trên form tái khám.
- 📕: Register > Đăng ký tái khám BANT (FrmDangKyBANT): bệnh nhân đã khám từ 2 phòng trở lên trong lần trước nay hiển thị đúng 1 dòng duy nhất trong danh sách.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1025/debug-image-prescription-frmbenhanngoaitru-capcuu-bant.png)

## [v.3.26.0930.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609300-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosReg.DataAccess] Sửa công thức tính thành tiền và tiền chênh lệch công khám cho bệnh nhân BHYT khi cấu hình laygiadan = 1
- 🐛: [HosReg.DataAccess] Khắc phục lỗi khi nhận bệnh nhân BHYT có laygiadan = 1 thì thanhtien công khám bị ép về giabh làm mất khoản chênh lệch giá dân khiến Fees không thu được. Lỗi phát sinh từ commit 2f1e284719 của Lê Quốc Thống ngày 03/06/2026 khi giải quyết issue YEUCAU #779 ép cứng thanhtien = giabh; bản sửa lỗi tính thanhtien = giabh + chenhlech và bảo đảm không sinh chênh lệch sai khi áp tỉ lệ % lần 2 (#779)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1023
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/779
- 📗: current.chidinhcls (dongia, giabh, thanhtien, chenhlech, tile, giabhdm), current.system (laygiadan = 1)
- 📕: Phân hệ Register / Tiếp đón: Khi tiếp nhận bệnh nhân BHYT có thu chênh lệch giá dân, thành tiền được tính bằng giá BHYT cộng chênh lệch để phân hệ Fees thu đủ tiền. [LƯU Ý TESTER]: Kiểm thử lại đồng thời 2 luồng: (1) Bệnh nhân BHYT có laygiadan = 1 thu đúng tiền chênh lệch (#1023); (2) Bệnh nhân BHYT khám lần 2 trong ngày hưởng 30% BHYT với laygiadan = 0 (#779) không sinh chênh lệch thừa.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1023/debug-image-register-frmdangkybh-laygiadan1.png)

## [v.3.26.0929.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609290-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosReg.Code/HosReg.DataAccess] Bổ sung UNION current.qtdieutri trong PsDangKyAdapter.GetLichSuBenh cho BANT đợt hiển thị đầy đủ các lần khám trong đợt điều trị lên lưới dgLichSuBenh.
- 🐛: [HosReg.Code/HosReg.DataAccess] Sửa lỗi xem lịch sử bệnh bị kẹt ở bệnh nhân cũ trên Register (FrmBenhNhan.cs, FrmDangKyBH.cs) bằng cách giải phóng frmLichSuBenh.Dispose() trước khi khởi tạo Form mới; trong load_LichSuBenh và FrmLichSuBenh_Load đồng bộ đúng strMaBn sang txtMabn.Text; Sửa lỗi font chữ Mojibake trên Register (chuẩn hóa literal tiếng Việt có dấu Chẩn đoán, Thuốc, Cận lâm sàng, Nữ, Tháng, Ngày); Bỏ điều kiện AND CLS.kho <> 'KB' trong GetLSCLS nạp đầy đủ dịch vụ công khám (KH231); Lấy toàn bộ chi phí đợt theo maba.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1014
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1014#issuecomment-44080 (hdhiswork/LOI#1014)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1014#issuecomment-44084 (hdhiswork/LOI#1014)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1014#issuecomment-44730 (hdhiswork/LOI#1014)
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/1014
- 📗: Bỏ điều kiện lọc kho <> 'KB' trên current.dmcls và current.chidinhcls; kết hợp truy vấn current.qtdieutri.
- 📕: Giao diện Tiếp nhận / Cấp thẻ khám bệnh trên Register khi click xem lịch sử bệnh nhiều bệnh nhân liên tiếp luôn load chính xác thông tin bệnh nhân đang chọn; hiển thị đúng font tiếng Việt, nạp đủ dịch vụ công khám và toàn bộ chi phí theo đợt BANT. Chi tiết: https://github.com/code-dh-hospital/Mo-ta-he-thong/blob/main/BANT/Mo-ta-Sua-loi-lich-su-benh-khong-lay-duoc-toa-thuoc-BANT.md
![](https://i.vgy.me/SujB4K.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-prescription-frmlichsubenh-bantdot.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-prescription-frmlichsubenh-bantngay-chuyenphong.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-prescription-frmlichsubenh-bantngay.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-register-frmbenhnhan-doibenhnhan-thanhcong.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-register-frmlichsubenh-bantdot.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-register-frmlichsubenh-bantngay-chuyenphong.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-register-frmlichsubenh-bantngay.png)

## [v.3.26.0928.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609280-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Register] Chuẩn hóa và tái sử dụng hàm `ktInput` cho toàn bộ các khâu kiểm tra (tiền kiểm tra file Excel trước khi tải lên lưới, nút 'Kiểm tra thông tin' và 'Đăng ký khám'); tối ưu danh mục `lstDmDoituong` nạp 1 lần bộ nhớ; dẫn giá trị sai vào thông báo lỗi khi không khớp danh mục (mã dân tộc, nghề nghiệp, nguồn chi trả, đối tượng KSK, mã đối tượng KCB); bổ sung hướng dẫn 4 case cho `maloaigiayto` (1: CCCD 12 số, 2: CMND 9 số, 3: Định danh 12 số, 4: Hộ chiếu) trên file mẫu Excel và ValidateCMND; chuẩn hóa kiểm tra SĐT (10 số, đầu 0), ngày sinh/ngày cấp (dd/MM/yyyy); chuẩn hóa câu hỏi xác nhận Đồng ý / Bỏ qua.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/902
- ☑: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/REGISTER/BO_SUNG_THONG_TIN_CHUC_NANG_NHAN_BENH_EXCEL.md
- 📗: current.dmdoituong, current.pskhamsuckhoe, current.dmbenhnhan
- 📕: Cập nhật DLL liên quan: HosReg.Code. Tái sử dụng `ktInput` kiểm tra an toàn theo cột; dẫn rõ giá trị sai khi kiểm tra `madt`, `madantoc`, `manghe`, `nguon_chitra`, `doituong`, `maloaigiayto`; xử lý bắt lỗi chặt chẽ khi nhập mã loại giấy tờ dạng số thập phân (1.1) hoặc không hợp lệ; thêm hướng dẫn 4 case cho `maloaigiayto` đúng theo `ValidateCMND` trong file mẫu Excel (dòng 0 và sheet huong_dan); tiền kiểm tra file Excel có cảnh báo và xác nhận trước khi nạp lưới.
![](https://i.vgy.me/wSlvX2.png)
![](https://i.vgy.me/mrJQKb.png)
- 🐛: [Register] Hỗ trợ hiển thị và trích xuất đầy đủ mã số BHXH 12 ký tự từ thẻ BHYT 17 ký tự trên Phiếu nghỉ ốm và Phiếu nghỉ dưỡng thai.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1019
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/37
- ☑: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/REGISTER/Mo-ta-Register-Ho-tro-ma-so-BHXH-12-ky-tu-phieu-nghi-om.md
- 📗: current.nghiom, current.nghiduongthai (trường sobhxh varchar(50))
- 📕: Vào chức năng Phiếu nghỉ ốm / Phiếu nghỉ dưỡng thai, số BHXH được tự động trích xuất đủ 12 chữ số từ thẻ BHYT 17 ký tự.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1019/debug-image-register-frmnghiduongthai-sobhxh-12kytu.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1019/debug-image-register-frmnghiom-sobhxh-12kytu.png)

## [v.3.26.0927.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609270-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [HosReg.Code] Hỗ trợ hiển thị và trích xuất đầy đủ mã số BHXH 12 ký tự từ thẻ BHYT 17 ký tự (bỏ hardcode cắt 10 ký tự sMaThe.Substring(5, 10), tăng txtSoBHXH.MaxLength = 20) trên Phiếu nghỉ ốm (FrmNghiOm) và Phiếu nghỉ dưỡng thai (FrmNghiDuongThai).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1019
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/37
- 📗: current.nghiom, current.nghiduongthai (trường sobhxh varchar(50))
- 📕: Giao diện Tiếp nhận / FrmNghiOm và FrmNghiDuongThai tự động lấy đúng số BHXH 12 ký tự khi thêm mới hoặc rời ô thẻ BHYT, hỗ trợ nhập tối đa 20 ký tự. Chi tiết: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/REGISTER/Mo-ta-Register-Ho-tro-ma-so-BHXH-12-ky-tu-phieu-nghi-om.md

![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1019/debug-image-register-frmnghiduongthai-sobhxh-12kytu.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1019/debug-image-register-frmnghiom-sobhxh-12kytu.png)

## [v.3.26.0925.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609251-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609251-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosReg.Code/HosReg.DataAccess] Bổ sung UNION current.qtdieutri trong PsDangKyAdapter.GetLichSuBenh cho BANT đợt hiển thị đầy đủ các lần khám trong đợt điều trị lên lưới dgLichSuBenh.
- 🐛: [HosReg.DataAccess/HosReg.Code] Sửa lỗi font chữ Mojibake trên Register (chuẩn hóa literal tiếng Việt có dấu Chẩn đoán, Thuốc, Cận lâm sàng, Nữ, Tháng, Ngày; lưu chuẩn UTF-8 with BOM); Bỏ điều kiện AND CLS.kho <> 'KB' trong GetLSCLS khắc phục lỗi làm mất các dịch vụ công khám (như KH231, KH235); Sửa GetLSThuoc và GetLSCLS hỗ trợ lấy toàn bộ chi phí đợt theo maba.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1014
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1014#issuecomment-44080 (hdhiswork/LOI#1014)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1014#issuecomment-44084 (hdhiswork/LOI#1014)
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/1014
- 📗: Bỏ điều kiện lọc kho <> 'KB' trên current.dmcls và current.chidinhcls; kết hợp truy vấn current.qtdieutri.
- 📕: Giao diện Lịch sử bệnh trên Register hiển thị đúng font tiếng Việt, nạp đủ dịch vụ công khám và toàn bộ chi phí theo đợt BANT. Chi tiết: https://github.com/code-dh-hospital/Mo-ta-he-thong/blob/main/BANT/Mo-ta-Sua-loi-lich-su-benh-khong-lay-duoc-toa-thuoc-BANT.md

![](https://i.vgy.me/SujB4K.png)

## [v.3.26.0925.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đóng gói HosReg.Code đã sửa - nhận bệnh nhân cũ, kiểm tra thông tuyến và bấm 'Đồng ý khám tiếp' đã gán 'ngày đủ 5 năm liên tục' từ Cổng BHXH.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015
- 📕: Thực hiện theo mô tả [Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md)

![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-kttt-chedoxem-ngay5nam-1.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-kttt-chedoxem-ngay5nam-2.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-register-frmdangkybh-khamtiep-ngay5nam-1.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-register-frmdangkybh-khamtiep-ngay5nam-2.png)

## [v.3.26.0924.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609241-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Register & HosReg.Code] Mở rộng phân hệ Đăng ký tiếp đón tiếp nhận đối tượng trẻ em dưới 6 tuổi (madt = 03, bhyt = 2) và đối tượng BHYT (madt = 01, bhyt = 1) hỗ trợ mã thẻ BHYT chuẩn 15 và 17 ký tự (mẫu định danh CCCD mới); đồng bộ HosReg.Code.dll mới từ dhlibraries.

- 🐛: [Register & HosReg.Code] Khắc phục triệt để lỗi lọt mã thẻ 16 ký tự khi có check Có thẻ, chặn đúng cảnh báo 'Thẻ bảo hiểm không đúng độ dài (15 hoặc 17 ký tự).' cho cả hai trường hợp có check và không check Có thẻ.

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1001
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/27

- 📗: [Register & HosReg.Code] Tương thích trường dữ liệu current.psdangky.mathe và current.dmthebhyt.mathe.

- 📕: [Register & HosReg.Code] Tiếp nhận bệnh nhân tại phân hệ Đăng ký KCB, kiểm tra chặn thẻ 16 ký tự và lưu thành công thẻ BHYT 15 hoặc 17 ký tự cho đối tượng trẻ em và BHYT.

- Thực hiện theo mô tả [Đăng ký khám chữa bệnh đối tượng trẻ em dưới 6 tuổi thẻ BHYT 17 ký tự](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Mo-ta-Dang-ky-KCB-doi-tuong-tre-em-the-BHYT-17-ky-tu.md)

![](https://lh3.googleusercontent.com/pw/AP1GczPNb-oigQQ_mpaCjD5WQi3QEM7-GlH5IXvhJPYYkdVucXuOYRdPj5OU_SNieedno7OALdfz7GbnWs9EaA7autjoqwRcHOS4VSRiUKoJr5Rl0m3ohkIjXCj6Ac5G2gOcoS1gmb5tsjmL9azuAElXe47M=w1703-h912-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP5Vd76JD3wFKiiMa7ic3zFDCL6ispDjhdltjKu3eDxMUZb7vOQ3mdqApQmgT0bxnVpQ-CjCqVCODO2z6sVxecAQXWlmMWFwR7z4-rPj9_j-UMRoXVL_sJ0TyxKUYC-mmJh4BjS9U4Fsc5tjKgY4y-4=w1704-h912-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczODN3JBSXcuPAtQ0vI0CflvbYRcrQ4aGx-euzL3d5-pQVQNkWabwg2nSBKzDYjrZyvMPmwjRqhqwXI5JR3G3TsJHvBvJ_Uh41z8TW1sPtZxZjpI3QkwOKnfRErolGHaeEE09kwfuBpCNLDOMXoYrq5g=w1066-h640-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMoZanJGME84AlOBKIQ1VQzEu9yOn803_iGjtJhe2b5KYgkkI5yU3aTzkTJY_djpistC-agd9HZ_g1ztH5Msnxy2B_kR9siujGhqhjEs6sy3lQGsjeKFTM1jr2VcmH1fDwZEeAg2Fr6Y2HCPzg71Gyk=w1814-h973-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPYIROcsJZhfvUfn8yqvssbrlkoXhunNjY1SjJRiWPHVt9i3hGUa_7o8_2kunOdBBNBcqmh483HgZyQWaIowZ-a0pwGwLR9w2m_LmT_qepRAXe2-O-aTnYLn75tB29hBFjl2waYCX7ibIgQ3TvFwBmf=w1824-h973-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNX8eTg18eSRCuPiSeVQY55YvPCu5XG9MOI5J08sr7VkM9O96VO_9I1s2ym6F7it_qTHsWtQBNWuGI5mB0LNe9iu4QwUYEvcOhexVOjy75qrIHbbPPzyZFN8GjeW2GJVG9-IKog7PmKL8zr9O5fFa-a=w1837-h973-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNhk4aZAfJhk9OThLiDOBJeAyLllsDRdAM4yMDcMvBYJtMR9lBrnHLG110DAOU8VfYSSpoyq61ZwqTYEcUnPmiEDaNXP7BsxTxOleZFbiseyrD5uED4Q2DnjrVCwCSc-LlE-pUlhsKzvtbUpob5ci64=w1814-h973-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczO5O0daXjvARmx0O8MLJHUx3lyHyZMnUhTipVRS_N8-OUVTDAovr4iC4nM2py6XFm-yUom-g2q1zv4gebeXLts0yUglPoT3EnKRAzaCe2tjF3lEEAIjmbTKJBNbOLiLTtC-ggkHVyToXzmGauVmVbOM=w1826-h973-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOoZqreK6Xs3cNNkFZy7vMDcJU9Vnt7MmQ7dV2elnJULvU_9QjvzU-6hpS7ielcURR6O4slI_tZjBrtQQQq66mKx7f43t1L_z17a-7RKesPgcslvYMCI3nJ-UuZy2xa0M5oTjRxxx2VCxPs49dJwO7l=w1911-h970-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczO_uqQlaSNzZQpr5d__aXLzFXQBivxLG_nXF0S57IF-QHAsYJIpRQKhYoG03EeEiBsCvxUZoWlKDrCcbdk-Ro8D5_jzBHypwheG9rG_Y0uz25tz61YJKeqZZTQDzEm8ziNMaqJJ5a0DM8a7w4cQf8IH=w1825-h973-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOEpG6UyfeqGHRQyAUMYTjHqBR-HYYUqjmu5h2qTW1kEg1VwqatyQ4alZUZBZeVqoWftmhrloPuBJQMMoXn-rwphaB6jSn9f6-VesM4wqg8wJiRJpzg1Hsd7x-_WNztz-fgO0aWRC4SgZ8AlGV45rhN=w1822-h973-s-no-gm?authuser=0)

## [v.3.26.0924.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Rebuild module EXE Register đồng bộ phiên bản mới, hỗ trợ xem lịch sử bệnh đầy đủ toa thuốc và cận lâm sàng cho hồ sơ BANT đợt và BANT ngày.
- 🐛: Sửa lỗi hiển thị lịch sử khám chữa bệnh phân hệ Register (BV Thốt Nốt) không lấy được đơn thuốc và kết quả cận lâm sàng của bệnh án ngoại trú.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1014
- ☑: https://github.com/tolaptrinh/Mo-ta-he-thong/blob/main/BANT/Mo-ta-Sua-loi-lich-su-benh-khong-lay-duoc-toa-thuoc-BANT.md
- 📗: Đồng bộ liên kết với HosReg.DataAccess.dll, HosReg.BusinessLogic.dll và HosReg.Code.dll.
- 📕: Phân hệ Tiếp đón / Đăng ký khám - Chức năng Xem lịch sử bệnh nhân hoạt động chính xác theo quy trình BANT đợt và BANT ngày.

![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-prescription-frmlichsubenh-bantdot.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-prescription-frmlichsubenh-bantngay-chuyenphong.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-prescription-frmlichsubenh-bantngay.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-register-frmlichsubenh-bantdot.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-register-frmlichsubenh-bantngay-chuyenphong.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1014/debug-image-register-frmlichsubenh-bantngay.png)

## [v.3.26.0923.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đóng gói lại `HosReg.Plus.dll` mới nhất — sửa lỗi chức năng "Hiệu chỉnh thông tin bệnh nhân" (`FrmHieuChinhBN.cs`, nút "KTTT") không cảnh báo khi kiểm tra thông tuyến thất bại hoặc không trả về "ngày đủ 5 năm liên tục" BHYT.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015
- 📕: Tiếp nhận → Hiệu chỉnh thông tin bệnh nhân → bấm "Sửa" → bấm "KTTT". Nếu Cổng BHXH không trả về "ngày đủ 5 năm liên tục" hoặc bản thân việc kiểm tra thất bại, hệ thống hiển thị cảnh báo thay vì bỏ trống âm thầm như trước. Thực hiện theo mô tả [Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md)

![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmdangkybh-prescription-canhbao-ngay5nam.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-ketquathongtuyen-thanhcong.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-mokhoasua.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-tudongdien-ngay5nam.png)

## [v.3.26.0922.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [HosReg.Code] Sửa lỗi chức năng "Kiểm tra thông tuyến" (FrmDangKyBH) không cảnh báo khi không xác định được "ngày đủ 5 năm liên tục" BHYT của bệnh nhân, dẫn đến bỏ sót dữ liệu khi tiếp nhận lại bệnh nhân cũ đã có lịch sử khám.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015
- 📕: Mở Tiếp nhận -> Đăng ký khám bệnh -> nhập bệnh nhân cũ -> bấm "Kiểm tra thông tuyến". Nếu Cổng BHXH không trả về "ngày đủ 5 năm liên tục", hệ thống hiển thị cảnh báo thay vì bỏ trống âm thầm như trước.
- Thực hiện theo mô tả [Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md)

## [v.3.26.0915.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Chức năng nhận bệnh bằng file excel bổ sung thêm 1 số thông tin
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/902
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/REGISTER/BO_SUNG_THONG_TIN_CHUC_NANG_NHAN_BENH_EXCEL.md
- 📕: Bổ sung thông tin cho file excel mẫu cho chức năng nhận bệnh excel. thêm danh mục cứng của 2062 sử dụng chung

![](https://i.vgy.me/DXfcCs.png)
![](https://i.vgy.me/WzqCSo.png)

## [v.3.26.0911.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609112-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609112-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609112-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Register & HosReg.Code] Mở rộng phân hệ Đăng ký tiếp đón tiếp nhận đối tượng trẻ em dưới 6 tuổi (madt = 03, bhyt = 2) hỗ trợ mã thẻ BHYT 17 ký tự (mẫu định danh CCCD mới); đồng bộ HosReg.Code.dll mới từ dhlibraries.

- 🐛: [Register & HosReg.Code] Khắc phục triệt để lỗi cảnh báo chặn "Thẻ bảo hiểm không đúng độ dài 15 ký tự." khi tiếp nhận bệnh nhân trẻ em thẻ 17 ký tự tại FrmDangKyBH cả hai trường hợp có check và không check Có thẻ trên danh mục đối tượng.

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1001

- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/27

- 📗: [Register & HosReg.Code] Tương thích trường dữ liệu current.psdangky.mathe và current.dmthebhyt.mathe.

- 📕: [Register & HosReg.Code] Tiếp nhận bệnh nhân tại phân hệ Đăng ký KCB, chọn đối tượng BHYT Trẻ em, nhập thẻ 17 ký tự và nhấn Lưu (F2) thành công.

- Thực hiện theo mô tả [Đăng ký khám chữa bệnh đối tượng trẻ em dưới 6 tuổi thẻ BHYT 17 ký tự](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Mo-ta-Dang-ky-KCB-doi-tuong-tre-em-the-BHYT-17-ky-tu.md)

![](https://lh3.googleusercontent.com/pw/AP1GczPNb-oigQQ_mpaCjD5WQi3QEM7-GlH5IXvhJPYYkdVucXuOYRdPj5OU_SNieedno7OALdfz7GbnWs9EaA7autjoqwRcHOS4VSRiUKoJr5Rl0m3ohkIjXCj6Ac5G2gOcoS1gmb5tsjmL9azuAElXe47M=w1703-h912-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP5Vd76JD3wFKiiMa7ic3zFDCL6ispDjhdltjKu3eDxMUZb7vOQ3mdqApQmgT0bxnVpQ-CjCqVCODO2z6sVxecAQXWlmMWFwR7z4-rPj9_j-UMRoXVL_sJ0TyxKUYC-mmJh4BjS9U4Fsc5tjKgY4y-4=w1704-h912-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczODN3JBSXcuPAtQ0vI0CflvbYRcrQ4aGx-euzL3d5-pQVQNkWabwg2nSBKzDYjrZyvMPmwjRqhqwXI5JR3G3TsJHvBvJ_Uh41z8TW1sPtZxZjpI3QkwOKnfRErolGHaeEE09kwfuBpCNLDOMXoYrq5g=w1066-h640-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMoZanJGME84AlOBKIQ1VQzEu9yOn803_iGjtJhe2b5KYgkkI5yU3aTzkTJY_djpistC-agd9HZ_g1ztH5Msnxy2B_kR9siujGhqhjEs6sy3lQGsjeKFTM1jr2VcmH1fDwZEeAg2Fr6Y2HCPzg71Gyk=w1814-h973-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPYIROcsJZhfvUfn8yqvssbrlkoXhunNjY1SjJRiWPHVt9i3hGUa_7o8_2kunOdBBNBcqmh483HgZyQWaIowZ-a0pwGwLR9w2m_LmT_qepRAXe2-O-aTnYLn75tB29hBFjl2waYCX7ibIgQ3TvFwBmf=w1824-h973-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNX8eTg18eSRCuPiSeVQY55YvPCu5XG9MOI5J08sr7VkM9O96VO_9I1s2ym6F7it_qTHsWtQBNWuGI5mB0LNe9iu4QwUYEvcOhexVOjy75qrIHbbPPzyZFN8GjeW2GJVG9-IKog7PmKL8zr9O5fFa-a=w1837-h973-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNhk4aZAfJhk9OThLiDOBJeAyLllsDRdAM4yMDcMvBYJtMR9lBrnHLG110DAOU8VfYSSpoyq61ZwqTYEcUnPmiEDaNXP7BsxTxOleZFbiseyrD5uED4Q2DnjrVCwCSc-LlE-pUlhsKzvtbUpob5ci64=w1814-h973-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczO5O0daXjvARmx0O8MLJHUx3lyHyZMnUhTipVRS_N8-OUVTDAovr4iC4nM2py6XFm-yUom-g2q1zv4gebeXLts0yUglPoT3EnKRAzaCe2tjF3lEEAIjmbTKJBNbOLiLTtC-ggkHVyToXzmGauVmVbOM=w1826-h973-s-no-gm?authuser=0)

## [v.3.26.0911.1]()
- ✨: [Register] Bổ sung cấu hình BuildZip tự động đóng gói toàn bộ thư mục bin/BuildZip thành file ZIP (HospitalRegister.v.{version}.zip) qua visualstudio-external-tool.js (không sao chép file vào dhlibraries), sẵn sàng cho quy trình nạp binary cập nhật phân hệ Tiếp nhận / Ngoại trú lên CSDL độc lập
- 🐛: Khắc phục hạn chế đóng gói cập nhật thủ công; tích hợp quy trình cập nhật tự động Universal Auto-Detect & Update đồng bộ CSDL cập nhật dhupdate-bin qua DH.ModuleClient
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845
- 📗: current.coderun (EOptionAdmin = 145), public.module, pg_largeobject
- 📕: Chuyển cấu hình giải pháp trên Visual Studio sang BuildZip|AnyCPU để tự động xuất gói ZIP HospitalRegister.v.{version}.zip phục vụ nạp binary cập nhật; client tự động nhận diện và cập nhật toàn bộ thư viện phụ thuộc
- Thực hiện theo mô tả [Mô tả bổ sung cấu hình AppUpdate Postgres App tách biệt DB HIS chính](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-bo-sung-cau-hinh-appupdate-postgres-app-tru-db-his-chinh.md)

![](https://images-worker.tlt49.workers.dev/i/01a08a61-d1e5-75ff-ad90-9fd69d25f6f8)
![](https://images-worker.tlt14.workers.dev/i/01a08b33-4103-79d2-9e16-a4c443e701b8)

## [v.3.26.0911.0]()
- ✨: [Register] Bổ sung cấu hình BuildZip tự động đóng gói toàn bộ thư mục bin/BuildZip thành file ZIP (HospitalRegister.v.{version}.zip) qua visualstudio-external-tool.js (không sao chép file vào dhlibraries), sẵn sàng cho quy trình nạp binary cập nhật phân hệ Tiếp nhận / Ngoại trú lên CSDL độc lập
- 🐛: Khắc phục hạn chế đóng gói cập nhật thủ công; tích hợp quy trình cập nhật tự động Universal Auto-Detect & Update đồng bộ CSDL cập nhật dhupdate-bin qua DH.ModuleClient
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845
- 📗: current.coderun (EOptionAdmin = 145), public.module, pg_largeobject
- 📕: Chuyển cấu hình giải pháp trên Visual Studio sang BuildZip|AnyCPU để tự động xuất gói ZIP HospitalRegister.v.{version}.zip phục vụ nạp binary cập nhật; client tự động nhận diện và cập nhật toàn bộ thư viện phụ thuộc
- Thực hiện theo mô tả [Mô tả bổ sung cấu hình AppUpdate Postgres App tách biệt DB HIS chính](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-bo-sung-cau-hinh-appupdate-postgres-app-tru-db-his-chinh.md)

![](https://images-worker.tlt49.workers.dev/i/01a08a61-d1e5-75ff-ad90-9fd69d25f6f8)
![](https://images-worker.tlt14.workers.dev/i/01a08b33-4103-79d2-9e16-a4c443e701b8)

## [v.3.26.0910.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609101-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng tra cứu tiền miễn cùng chi trả theo phụ lục công văn 1839/CNTT-PM #900
- 🐛: Có lịch sử cùng chi trả nhưng phần mềm báo là tìm thấy tiền cùng chi trả
![](https://i.vgy.me/NbjsUO.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/900

## [v.3.26.0910.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng tra cứu tiền miễn cùng chi trả theo phụ lục công văn 1839/CNTT-PM #900
- tab Tra cứu tiền MCCT bị che khuất -> đề nghị mỡ rộng form hoặc đưa ra phía tab bệnh nhân để người dùng nhìn thấy.
- Khi tra cứu tiền miễn cùng chi trả báo lỗi 400
![](https://i.vgy.me/mhdkbI.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/900

## [v.3.26.0909.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609091-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Register & HosReg.Code] Mở rộng tiếp nhận đối tượng trẻ em dưới 6 tuổi (madt = 03, bhyt = 2) hỗ trợ mã thẻ BHYT 17 ký tự (mẫu định danh CCCD mới).
- 🐛: [Register & HosReg.Code] Khắc phục lỗi cảnh báo chặn "Thẻ bảo hiểm không đúng độ dài 15 ký tự." khi tiếp nhận bệnh nhân trẻ em thẻ 17 ký tự tại FrmDangKyBH.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1001
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/27
- 📗: [Register & HosReg.Code] Tương thích trường dữ liệu current.psdangky.mathe và current.dmthebhyt.mathe.
- 📕: [Register & HosReg.Code] Tiếp nhận bệnh nhân tại phân hệ Đăng ký KCB, chọn đối tượng BHYT Trẻ em, nhập thẻ 17 ký tự và nhấn Lưu (F2) thành công.
- Thực hiện theo mô tả [Đăng ký khám chữa bệnh đối tượng trẻ em dưới 6 tuổi thẻ BHYT 17 ký tự](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Mo-ta-Dang-ky-KCB-doi-tuong-tre-em-the-BHYT-17-ky-tu.md)

![](https://lh3.googleusercontent.com/pw/AP1GczPNb-oigQQ_mpaCjD5WQi3QEM7-GlH5IXvhJPYYkdVucXuOYRdPj5OU_SNieedno7OALdfz7GbnWs9EaA7autjoqwRcHOS4VSRiUKoJr5Rl0m3ohkIjXCj6Ac5G2gOcoS1gmb5tsjmL9azuAElXe47M=w1703-h912-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP5Vd76JD3wFKiiMa7ic3zFDCL6ispDjhdltjKu3eDxMUZb7vOQ3mdqApQmgT0bxnVpQ-CjCqVCODO2z6sVxecAQXWlmMWFwR7z4-rPj9_j-UMRoXVL_sJ0TyxKUYC-mmJh4BjS9U4Fsc5tjKgY4y-4=w1704-h912-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczODN3JBSXcuPAtQ0vI0CflvbYRcrQ4aGx-euzL3d5-pQVQNkWabwg2nSBKzDYjrZyvMPmwjRqhqwXI5JR3G3TsJHvBvJ_Uh41z8TW1sPtZxZjpI3QkwOKnfRErolGHaeEE09kwfuBpCNLDOMXoYrq5g=w1066-h640-s-no-gm?authuser=0)
![](https://images-worker.tlt20.workers.dev/i/01a08538-3005-7b8c-95fe-7fa0e6a4aec5)

## [v.3.26.0909.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng tra cứu tiền miễn cùng chi trả theo phụ lục công văn 1839/CNTT-PM
![](https://i.vgy.me/rU4KQS.png)
![](https://i.vgy.me/gG7Ywe.png)
![](https://i.vgy.me/3sWBhE.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/900

## [v.3.26.0908.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609081-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register Nhập phần trăm miễn giảm Khi chỉ định CLS tự do không lấy đúng số % cần nhập mà tự nhảy về 0 #988
![](https://i.vgy.me/sE09Rb.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/988

## [v.3.26.0908.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609080-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalRegister & HosReg.Code] Mở rộng tiếp nhận thẻ BHYT 17 ký tự (mã số CCCD) trên FrmDangKyBH, tự động phân tách 6 ô nhập liệu với ô cuối (txtBH6) chứa 6 chữ số thay vì 4 chữ số, tương thích song song cả thẻ 15 ký tự và 17 ký tự.
- ✨: [HospitalRegister & HosReg.Plus] Mở rộng tiếp nhận thẻ BHYT 17 ký tự trên FrmHieuChinhBN (Hiệu chỉnh thông tin bệnh nhân), nâng MaxLength txtBHMoi6 từ 4 lên 6, cập nhật split_BHMoi, split_BH và hàm kiểm tra hợp lệ ktTheBHYT hỗ trợ cả thẻ 15 và 17 ký tự.
- ✨: [HospitalRegister & HosReg.Code] Mở rộng tiếp nhận thẻ BHYT 17 ký tự trên FrmChinhNhapVien (Chỉnh nhập viện), nâng MaxLength txtBHMoi6 từ 4 lên 6, cập nhật split_BHMoi auto-detect 15/17 ký tự.
- 🐛: [HospitalRegister & HosReg.Code] Mở rộng MaxLength từ 15 lên 17 ký tự trên FrmNghiOm và FrmNghiDuongThai khi nhập số thẻ BHYT liên quan.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/909
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/25
- 📗: Mở rộng trường ma_the_bhyt, mathebhyt lên varchar(17) trong current.psdangky, current.benhan, current.thebhyt, current.thebhyt_chitiet, current.psbhyt, current.thongtinksk, xml130.bang01, xml130.bang02.
- 📕: Tiếp đón / Đăng ký khám BHYT (FrmDangKyBH, FrmNghiOm, FrmNghiDuongThai, FrmHieuChinhBN, FrmChinhNhapVien).
- Thực hiện theo mô tả [Mở rộng hỗ trợ mã thẻ BHYT 17 ký tự (CCCD)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Thong-mo-ta-Mo-rong-ho-tro-ma-the-BHYT-17-ky-tu-CCCD.md)

![](https://images-worker.tlt40.workers.dev/i/01a07f0f-6a88-75df-9d3f-5519df9a8612)
![](https://images-worker.tlt37.workers.dev/i/01a07f15-70bd-7b34-a6d6-b5aa1e3a1fa7)
![](https://images-worker.tlt33.workers.dev/i/01a07f11-332c-7292-8740-11ad3b851c5f)

## [v.3.26.0905.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609050-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalRegister & HosReg.Code] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmMain_Load` (ngay sau khi hiển thị FrmHome và trước khi đăng nhập) và `ApplyChildForm` trong constructor của `FrmHome`, tự động đổi tiêu đề thành `DH.HIS Register` (loại bỏ tiền tố DHG trên tab Home), nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn nhóm Trợ giúp (ebRegister.Groups["trogiup"]) khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar và ảnh nền FrmHome phải đợi sau khi đăng nhập mới hiển thị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).
![](https://images-worker.tlt07.workers.dev/i/01a06f06-058d-799c-818b-2fc2a419193e)

## [v.3.26.0904.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609041-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalRegister & HosReg.Code] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmMain_Load` (ngay sau khi hiển thị FrmHome và trước khi đăng nhập) và `ApplyChildForm` trong constructor của `FrmHome`, tự động đổi tiêu đề thành `DH.HIS Register`, nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn nhóm Trợ giúp (ebRegister.Groups["trogiup"]) khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar và ảnh nền FrmHome phải đợi sau khi đăng nhập mới hiển thị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).
![](https://images-worker.tlt12.workers.dev/i/01a06c82-7702-78f2-92a8-7ae6f043adb0)

## [v.3.26.0904.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32609040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung gọi SetPara số điện thoại (dienthoai, dienthoaibn) và các chỉ số sinh hiệu (chieucao, cannang, vongnguc, vongdau, huyetap, mach, nhietdo, nhiptho) trong phương thức inPhieuKhamCustomize (FrmDangKyBH.cs) và btnDangKy_Click (FrmDangKyBANT.cs) khi in phiếu số thứ tự khám bệnh Register_PhieuKhamBenh qua XtraRPT.Xtra.Print.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/904
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/16
- 📕: Trên form Đăng ký KCB (FrmDangKyBH) và Đăng ký BANT (FrmDangKyBANT), khi người dùng nhập thông tin sinh hiệu, số điện thoại và thực hiện lưu hoặc in phiếu, hệ thống tự động truyền các tham số này vào mẫu in phiếu khám bệnh / số thứ tự phòng khám.
- Thực hiện theo mô tả [BỔ SUNG CÁC PARAMETER SINH HIỆU VÀ SỐ ĐIỆN THOẠI VÀO PHIẾU KHÁM BỆNH (SỐ THỨ TỰ)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Thong-mo-ta-bo-sung-para-sinh-hieu-va-sdt-phieu-stt-kham-benh.md)
  ![](https://images-worker.tlt40.workers.dev/i/01a06a46-4a03-78bd-9d92-f383fe0e31ce)
  ![](https://images-worker.tlt31.workers.dev/i/01a06a43-af08-75e9-8e15-fc3233f4a6f0)

## [v.3.26.0826.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608260-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi
1. Lỗi đăng ký bệnh nhân đối tượng thu phí bắt nhập thông tin thẻ bhyt
![](https://lh3.googleusercontent.com/pw/AP1GczMZG2CX0-6N9nTBnJkzrk34_qEriJIcCkVWLixG9hN7FpHflByj3U-4gkoa-GqDG6Ro3htGVUU5NG6t_M2O_De5CZNOdQYEWJ_0T33AbC7_ocIzQHTlYcxuD_s9285lGBYklcM84fNbQJPdfJYDXAeE=w1661-h879-s-no-gm?authuser=0)
2. Lỗi không cảnh báo được thông tin bệnh nhân bị sai khi kiểm tra thông tuyến
![](https://lh3.googleusercontent.com/pw/AP1GczOCvkFQZuwdI0epcAnc8h0Ft24pjANtnHNUhrFKCUVuAPaYdiv7S0Ygsg3iA4MK5PN2aaLx6V5UTuOh6CUnkin5BcruhhYkK4i9hZDgXkJzHBze9p6SiL0CycxsS_Ku88xAoKAsRirIp8Qprv-juw5S=w1661-h879-s-no-gm?authuser=0)
3. chọn bỏ qua không cập nhật thông tin -> phần mềm không lưu được thông tin đăng ký bệnh nhân
![](https://lh3.googleusercontent.com/pw/AP1GczN5IcODojlBRgnEEH9vA-DJ6rcyS76iZCgv8twujSGGmpvhmiT5zJ5h5dWwyp03VO9l9lByINVqj0hawS9vc7ORIcjKvP6EuaEKvc1aLbKuF5rdKp5RdAfrhK3R4ACZP0Us6K0JYMY2vboHc7sNIDJi=w1661-h879-s-no-gm?authuser=0)
4. Phần mềm lưu bắt buộc cập nhật thông tin thẻ -> mặc dù thông tin bệnh nhân không có thông tin nào bị sai.
![](https://lh3.googleusercontent.com/pw/AP1GczMcdk5fUHS8Br3TE5iLySENPQ_pjdwY97wr68dxQQLTVzMfvxVhTFoxlEsk913nsViI7NfvM8bzcxDtctUBpsrLVBd3PphXm5At_bAvg5SSsc2sR3f1frBcz6HE9rpP_XuEyYuWih--ZQ-lmgVCEu_0=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-33874 (hdhiswork/YEUCAU#862)

## [v.3.26.0824.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng kiểm tra thông tuyến
1. Sửa lỗi kiểm tra thông tuyến/lưu: ghi nhận sai họ tên, giới tính, ngày kết thúc thẻ, ngày đủ 5 năm, ...
![](https://lh3.googleusercontent.com/pw/AP1GczMcnQzoGHu1Sp2KEPURuotZbDB4vuaJuH9Y6H-kc_cyZTxxUiKUW74EvrVAvmmYkdUKHK_KHA2TCQ2Ue7x1j9RA_IMW0-SRoOsIDilnqZq6VWXk9PnG_Tee5vxE4aNKojXp35BSSurls14IlxMNoXi6=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczND3q6BHhHMsz38SOrELAe7zq2hALGD4aZaPIcj2wmmEsEgvobcWHnY68lxraqZYqaDl5CbYDS21AFHf_YRzE1QISX97h9nUreWEaoJb_NtRKKV9hTLlKdoAiZfU824eoqjkLsPopZQrVS02afg8UXV=w1654-h879-s-no-gm?authuser=0)
2. Sửa lỗi không lấy được mã bệnh nhân cũ khi cập nhật lại thẻ BHYT.
![](https://lh3.googleusercontent.com/pw/AP1GczORg9qIFmPVDE1c-zFBiyeXj8p2Ju57F707or2-lhAFDZVDmLwjumtj6wOyOscz7Rl_PqEG6uE-Fr-7e3TohUmv3dxoo34_P_if66-mZuMXq8-IsFdshoCrK0Gp3rBsDxejcO3Ki05axrTYXwyg_ybJ=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMmdOcAEvO0yPLU6C0uRz55wQgz7CuZt7FEn41fhJf16ERUALh7ZI9ijkOu1bul2aufpDGKFFTNIG00jN8Vki4tEH5-lZ81K0Y-TbmHtTGCbH6u7-aNbr6T7Pxa3LNfRvUiv6a-WgiTnyL0S8kObCvj=w1654-h879-s-no-gm?authuser=0)
3. Sửa lỗi form hiệu chỉnh thông tin bệnh nhân sau khi kiểm tra thông tuyến/lưu: ghi nhận sai họ tên, giới tính, ngày kết thúc thẻ, ngày đủ 5 năm, ...
![](https://lh3.googleusercontent.com/pw/AP1GczMFhQPdiIPPPeE0S57bY9D6_YI0EaGCC_JHBjid3Oq7RhSljn2GRx-ehxeM5q50PJWl2SM_wzRvbk4LNSAhkWvnWICtfXrcm6SNh3JXCJBC2w_mysJYVrMIYGvJFpnhdMdJ5V__R3UjWO_y4TgQFBeu=w1553-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOR97da7W744vwD8Iwm4kc9xNFWq64X4GKN_eTpc6wCfdOTKulXgOZx510ukfJ1lwi66Vl9LfhLN8oJmqG0_nobMTCsDWgKuORBkRqqbom_uoXWE4TBoed1J4KQXmOpjFb8efBxKj6dECcZhS8RTr8t=w1529-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-33724 (hdhiswork/YEUCAU#862)

## [v.3.26.0822.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608220-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật chức năng kiểm tra thông tuyến:
1. Form đăng ký KCB: Bỏ ràng buộc phải có thông tin mã đối tượng, nếu có thì chỉ áp dụng cho đối tượng BHYT. Nếu chưa có đối tượng, sau khi kiểm tra thông tuyến sẽ gán giá trị mặc định cho đối tượng (phụ thuộc vào mã thẻ).
![](https://lh3.googleusercontent.com/pw/AP1GczOzUAJxSnhxxJsT9jwi-dqBGtr-BC4d2Ow_D5OaUfBb-Frs31CFVr_sgdyNRv5RbU5eSuXrZtxISEr86flQ91MdAClzofwR3JEueKZiT-BJabd3ZbAPvZOZYu-f1WZVb6kjm8vDI9kAbX0-b86IVXpU=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOfwWhSj3NCULOnSk_FMW38FBrXBCCBSu1575V3cJrK6a6myAWIABrQH6RG81hQWkyJLXcJQ6E7FzqYZrsphCP4ohoDsUgT0Im2ICSjFcQ2odQmLpYGgLHMz2FH9n9UEgBu1DH8uO8r4cZcGtVNp1Zz=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOt4a9flvN3NX9Erpa_cTz1XLe5VcId5i-0oKEthga8lNFjxvfZPnWZSR9QhPhM3tF6XuroTYwvngZpggg6mEdSX6tbyPih0vcH_c9LZT43xYTfs9nEseV_6b9_CR_3Xg1DCl_wFllA9jVoRY74chcb=w1654-h879-s-no-gm?authuser=0)

2. Form hiệu chỉnh thông tin bệnh nhân: Khi thực hiện hiệu chỉnh => Cho phép kiểm tra thông tuyến: Bỏ ràng buộc phải có thông tin mã đối tượng, nếu có thì chỉ áp dụng cho đối tượng BHYT. Nếu chưa có đối tượng, sau khi kiểm tra thông tuyến sẽ gán giá trị mặc định cho đối tượng (phụ thuộc vào mã thẻ).
![](https://lh3.googleusercontent.com/pw/AP1GczMjhc6_zE5jq2PAxlGxKaM1M-cR9iN-ia75rm_OOI7P2YYnk7nDIlZsCMIwKmXv3HrvPjqFqPhRgsiWGNhTqpDgspIPvBZNSagSEje-seS2sTkyZT7BiTPcs6scfTa-bCh7mc3GhaQZePg7nIfkgoQ4=w1529-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMYmJpeOR9NeywLrs5oYO_YLbakEzwQFShx2ckWooK3T-gdI5y0PkhQIP340f_jT1FHb-zCVijpYjxHAJQ1MJWBbIVCPQg1MM6ngvdl6NlVus5H3b9mhgBfyNG1k2l5BR_Bg1yR068--E-YfJU7ZdZ3=w1529-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMpxYMSiFbYCgHSf4WTClOIMYKrkIPR2icmDKdw8_viD_0dVZbvGsMX8cpz3Ww96iAcJxFBSK5brV667KyvbM8CKnzjhPd6s152dX8jd2nOEUDTv54vAMaj7i1FhXDyAl2ECZYIS1vEg9WvCPmKmG2g=w1529-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-33587 (hdhiswork/YEUCAU#862)

## [v.3.26.0819.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608190-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi form đăng ký BH.
1. Chức năng kiểm tra thông tuyến khi lưu -> Register không cảnh báo được mã thẻ bhyt bị sai.
![](https://lh3.googleusercontent.com/pw/AP1GczPYQAZLSgjYmM_ko1Xv9R1AX_obCgQ_HtZd04SR9OeFcrjyb3UZhtvtYoNl6jL53_b3vVJcPiizwDExUtxcATktLuXXqYhZCPyhuxrAuG5gYB4qEKaOBsbKj2wY_oc24LL3E3gmt-9Ni8RoZ8seWZKk=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPuOYBtamlx_I3KjLBcPxsh1DWFf1dZyTQhZ7ARJobR0T7Ilx8Q7evOfPlvznXDptlYj6rIlOjo1tJxnT2C0AX40ElkAt2zh6HFzqy7s6FPgOFc4vQBDqc7YDwkPltrN_pHKY0Y-ZlG3oafacSzgGGJ=w1654-h879-s-no-gm?authuser=0)
2. Chức năng kiểm tra thông tuyến: không áp dụng khi đối tượng không thuộc phạm vi BHYT hoặc chưa chọn đối tượng.
![](https://lh3.googleusercontent.com/pw/AP1GczMmkcS0XuDh2_kFK8vX9o0JBgjjUZ5-ahVjr4yyy5075hELDyhn3Nj0zXEL2_zOzkiZsBv6Y-rOTEsl-prGwsR0b36W8CtwoWVFUM3Pt1ZmDitZU38-mfW0EnWpCuoUvp4WrhPNB1SQQmcrVJi-DyU_=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPqosgiY0-OFRS4vLXVMH-YgROlM14V6KOlt-sakCzAXu2PAJF0lrCshOX19wQqXTym1JbYoZhQR5HfGifyhc5Tln2rqg3MHlnICTZ5USXV6ZLqaym4AeRaIHpkfJ1n2cI-e36JqUIUiiyJgvo2EHwl=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-33373 (hdhiswork/YEUCAU#862)

## [v.3.26.0818.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608180-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cải tiến code theo yêu cầu.
![](https://lh3.googleusercontent.com/pw/AP1GczMsou5PVkjSLxN1V9H65fp78VWDnudsAZ3PdJpTno8DFDzbicjLZL2sy_PnU_ueWAieED_fLfwIRtSxyFCKKFs7sScfiRErtTTiDOeRWkmjV2_4-MMN7z3iplKLW4KgJ9EcMBYGBo2y2FoKQN4opZMn=w1031-h723-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPYIhTYjC0KqYr_lKPoUF51ektCU2qTvKjDkOjg57hpPPAXPEY96pqR1_hSNQb1EM3stg7bi1UvLaUd1tFDF-mPZ14j3r8tav3EpdQ9SaVonlcXrZLdTa0FRorqTviYliY-fH24Kh8EBgHI_XZ4tvPB=w1469-h494-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNZY5edAhVs_79OlecG0qF0XT6maRGnbn-gH6Y5G__7iw0zBzK01PUGLqd3BTEdVLrZYYlN0WVMNm8q1c8NjB8NTSn_X8QfWpoELs5dvwosCbYrKdKnbIQnGTZP9RsHXvueuICLLUvbr1HQOTfMS31B=w1595-h415-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMEN3iL5_YWSFa0BnRUFryx-HxZiiwevtK_dxEr8S9pTztaThQvyGRvvIH5RdirGiIS3ws8WejbI4MC926d6-U9edud3sRbhM3qAbuh5n_xENZgh0nRW6y63uqXshmpLGAaoEF88HGclwphVlI3e_eQ=w738-h296-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczO_6jFsmVXtAA_OJwqxgpA9TrVAFIDDSRKdyB_0D2XT35qzFqTHVVEsbTMYWxi7JGGYCpXLq-NtNrh9KnnGByFHA_x6h8_5NdQb7jNslUPEHlbBXMaJYnYHb8zQzWGzV-u8AImygy0BJSVj6fBIypxA=w867-h796-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPGcUtZYFeMytJURuFEo5_stNph3Yp37ebDhw-j0EdBaKgq95d1YS4XEJnuxV-ic4RD1oTvNqCKB24oiF1Hi8bKhUipFthjwhtdKBEMejaXJEAyjgJN0vs40185hT21OfHFva9tSjSHLrnJqCqKQlt3=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-33203 (hdhiswork/YEUCAU#862)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-33205 (hdhiswork/YEUCAU#862)

## [v.3.26.0817.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608170-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi kiểm tra thông tuyến bằng CCCD.
![](https://lh3.googleusercontent.com/pw/AP1GczNWTeVAZs4oUReqM9mC6PoB9CORaLB9W67KQzFI7VaR4e2gRMullyemf8DgFCZN7-WVjsNjc6l99fMFIABsA-gvDWZVJ3zm7WjBn4vtITiVHqDUvkqesLkBFAR30WGrQ0GWRvaFucH7OpTMtJ5Xjr0F=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczM9P6te0K7nR2Z8W8oAWd3rB4Fw2O4VuR9nU0pNShnfpt_hQbjRsFFyswVOuQ7SuIQUj2DdswceB2EiuetcL89s654soP0lXstZQkcN_I0pOz5ADPGvSANAkFVQUKgqhk8KMXa7feOMouAGfqkDlBqE=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-33149 (hdhiswork/YEUCAU#862)

## [v.3.26.0814.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608142-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ công văn 2746/BHXH-CNTT sử dụng ĐDCN/CCCD thay thế mã số BHXH - Hệ thống thông tin giám định BHYT. Bổ sung chức năng cấu hình `[Sử dụng mã kiểm tra thông tuyến cổng BHYT]` theo mô tả [BHXH-THONGTUYEN/Ma-kiem-tra-thong-tuyen-cong-BHYT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Ma-kiem-tra-thong-tuyen-cong-BHYT.md). Lưu ý: hiện tại test trên cổng đào tạo => cổng chưa cập nhật.
![](https://lh3.googleusercontent.com/pw/AP1GczPK7T-jgKgMibDneH2zJXWJqZxLurYKGwNHpkjVT9ynUu99TC1GxN6pHgPQVNNcqKCvQEXPSWNI9QoEZnq5JyApq58WDHNewC-0AqHFt9QfkV8iB3buBezs1QEuh1MBAVfw_wAFHlRL3BTqKirLhdKk=w1651-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOoABq7MlhxSEmP1QpK7nIR0dLORBu9Z_AhsFOWk1a0BrAmKjZTTgZMSVuHAjTdNyPqPZQEiLDFGteqoCntwetWPnVXxQcYnKdxpNLSS4LSSvfo285beACBr4cRKPYy9fzsRk2CWmMrRGKi0NUjyMh_=w1452-h826-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-32791 (hdhiswork/YEUCAU#862)

## [v.3.26.0814.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608141-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register/Laboratory: Chưa hiển thị được CLS con với đối tượng người nước ngoài #966
![](https://i.vgy.me/vtEo7U.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/966

## [v.3.26.0814.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608140-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ công văn 2746/BHXH-CNTT sử dụng ĐDCN/CCCD thay thế mã số BHXH - Hệ thống thông tin giám định BHYT. Bổ sung chức năng cấu hình `[Sử dụng mã kiểm tra thông tuyến cổng BHYT]` theo mô tả [BHXH-THONGTUYEN/Ma-kiem-tra-thong-tuyen-cong-BHYT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Ma-kiem-tra-thong-tuyen-cong-BHYT.md). Lưu ý: hiện tại test trên cổng đào tạo => cổng chưa cập nhật.
![](https://lh3.googleusercontent.com/pw/AP1GczPK7T-jgKgMibDneH2zJXWJqZxLurYKGwNHpkjVT9ynUu99TC1GxN6pHgPQVNNcqKCvQEXPSWNI9QoEZnq5JyApq58WDHNewC-0AqHFt9QfkV8iB3buBezs1QEuh1MBAVfw_wAFHlRL3BTqKirLhdKk=w1651-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOoABq7MlhxSEmP1QpK7nIR0dLORBu9Z_AhsFOWk1a0BrAmKjZTTgZMSVuHAjTdNyPqPZQEiLDFGteqoCntwetWPnVXxQcYnKdxpNLSS4LSSvfo285beACBr4cRKPYy9fzsRk2CWmMrRGKi0NUjyMh_=w1452-h826-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-32791 (hdhiswork/YEUCAU#862)

## [v.3.26.0813.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Hỗ trợ chức năng nhận bệnh KSK bằng CCCD (TTYT Đức Linh) #829
- 🐛: Không nhập được thông tin vào ô nơi cấp khi ấn chỉnh thông tin đăng ký
![](https://i.vgy.me/LMoR1Z.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/829

## [v.3.26.0812.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608121-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register khi bấm vào nút in thẻ #968
- 🐛: hiện thông báo khi cấu hình tham số nhưng không tìm được file `thekhambenh.doc`
![](https://i.vgy.me/apdoCc.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/968

## [v.3.26.0812.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Hỗ trợ chức năng nhận bệnh KSK bằng CCCD (TTYT Đức Linh) #829
- 🐛: Phần mềm chưa lấy được ngày cấp CCCD và không cho chỉnh ngày cấp CCCD khi mới đăng ký
![](https://i.vgy.me/2NUXuB.png)
- 🐛: Phần mềm tự lấy ngày cấp CCCD là ngày hiện tại
![](https://i.vgy.me/hcdwi9.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/829

## [v.3.26.0811.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Hỗ trợ chức năng nhận bệnh KSK bằng CCCD (TTYT Đức Linh) #829
- 🐛: Lỗi tự biết hoa toàn bộ địa chỉ
- 🐛: Không chỉnh được ngày cấp CCCD
- 🐛: Quét CCCD xong bấm phím F2 trên bàn phím không lấy được thông tin
- 🐛: Phường xã không lấy được thông tin khi xem lại thông tin đã đăng ký:
![](https://i.vgy.me/AhyYXS.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/829

## [v.3.26.0811.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Hỗ trợ chức năng nhận bệnh KSK bằng CCCD (TTYT Đức Linh) #829
![](https://i.vgy.me/0xjoI8.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/829

## [v.3.26.0810.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608101-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Đăng ký BANT 1 bệnh án hiển thị 2 dòng (BV Thốt Nốt) #964
![](https://i.vgy.me/lab8o9.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/964

## [v.3.26.0810.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register hỗ trợ chức năng nhập sinh hiệu khi đăng ký tái khám bệnh án ngoại trú (PK Thiên Ân) #764
- 🐛: Thông tin Sinh hiệu không lưu được vào quá trình điều trị của bệnh nhân dẫn đến khi khám bệnh phần mềm vẫn bắt nhập lại sinh hiệu.
![](https://i.vgy.me/oHLmZG.png)
![](https://i.vgy.me/uc0RyS.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/764

## [v.3.26.0805.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608050-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sổ thủ thuật, phẫu thuật khi xuất báo cáo tháng bị quá chậm gây treo hệ thống.
![](https://lh3.googleusercontent.com/pw/AP1GczOP-S3-XT9suAR01zN1CRIMbKzJ4cgs4w4wXEKsoWvRvd_4I5C7lqJm6iSW2nBRz_vHStIphyeCImbnt4Y8hacUp6FqQ8EJRyDd-WUxTNVXuxHN5xdW7EJACitzzpKvbY2JDyI494hj6k90NH_zhfsV=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/959#issuecomment-31849

## [v.3.26.0803.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32608030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register hỗ trợ chức năng nhập sinh hiệu khi đăng ký tái khám bệnh án ngoại trú (PK Thiên Ân) #764
![](https://i.vgy.me/HJREC6.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/764

## [v.3.26.0727.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607270-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi
1. Chức năng đăng ký bệnh nhân khi chỉnh bệnh nhân đã đăng ký -> chọn bỏ qua báo lỗi
![](https://lh3.googleusercontent.com/pw/AP1GczOSMphcvkG0AxCzGDYhzqccKAD15yANyf0BQHDybHEUQCKtCUcxxfS_aYCvdYbKOwjLbgK-_PPxDe7EeU1DemdjYllWLDmf06qDM6DOrdUhTq6S8Jy6BUvKYZHzM0eqJzPnBk7Em58X9roYgkj2ADsH=w1661-h879-s-no-gm?authuser=0)
2. Chức năng đăng ký tái khám bệnh án nhập mã nơi giới thiệu -> Register không bắt nhập thông tin chuyển tuyến
![](https://lh3.googleusercontent.com/pw/AP1GczNyryTCxchuH1Q3kLLuyIX-PPhz032G4Fbnsc1BnL0ZsLzMneyxo8sRA9TK48gICKDDPpOgO0ZeOPhQoHdN16Jr6ONQNh-vIg3yMlh0BX8mSOX0BeQnfQ6VN5oQZ6Ot5ox9xFMQIAgEbyzR7vLIhxpc=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/852#issuecomment-31420

## [v.3.26.0724.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi `Chưa nhập mã nơi giới thiệu` khi vào chức năng `Đăng ký BANT`.
![](https://lh3.googleusercontent.com/pw/AP1GczPQLee4JeYTmPJwXdtdgoujTtbXrKvOZJIIhiwhLLc8AOwqqFIsgiyKUd50jdITPHZRm2Si2I2pX6FVmZY_A31agY2KBpYWscwbkaime7Rw-B1qnkqJx_En_2VAkKCa_vP64tjPWTIe9EkNL47S2BPn=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/852#issuecomment-31362

## [v.3.26.0723.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607232-NasDHSolutions.json)</sup></sup></sub>
- ✨:  cầu - Cấp key HIS và Buiding các module triển khai cho Phòng khám đa khoa Thánh Tâm (TP. HCM (tỉnh Bình Dương cũ))- Yêu
- ✨:  ***Bổ sung key theo Hợp đồng: `74167`.***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/851#issuecomment-31292

## [v.3.26.0723.1]()
- ✨:  cầu - Cấp key HIS và Buiding các module triển khai cho Phòng khám đa khoa Thánh Tâm (TP. HCM (tỉnh Bình Dương cũ))- Yêu
- ✨:  ***Bổ sung key theo Hợp đồng: `74167`.***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/851#issuecomment-31292

## [v.3.26.0723.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607230-NasDHSolutions.json)</sup></sup></sub>

- ✨: Ghi nhận thông tin trái tuyến chức năng tái khám bệnh án ngoại trú theo mô tả: [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md)
![](https://lh3.googleusercontent.com/pw/AP1GczNhBxyHMoUI89CrXw-ZJ9zpN8A9luLWF9gizKtBIPxOfNK-DEw6hQO_rfm9VEA_CISIbmnMuBv5gY4OQT3kBS58u-iQ-jjHFHFW6Vkn9PZew2MqW4a0Ym79TaaE4jQ4jLCdmvyQHxsawJR2hBkbmyaR=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/852#issuecomment-31238

## [v.3.26.0721.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607210-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng cấu hình và danh mục loại KCB theo mô tả [XML130/QD4570/ma_loai_kcb_QD1804.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_loai_kcb_QD1804.md).
![](https://lh3.googleusercontent.com/pw/AP1GczP3rwEyQPUMbkj8W-3O2FiSOezIyD2BT-3EbkBMPS8hYMeoprYLMymMFpPoku0d5qjY2k8-ndLTJF-gWS0xssGDkiIW4xQoxRNFJbZNxPonqyQkpc4N7eAm-udBEM8DS1yuKFYobhtlFm1v9K-gCEnb=w1374-h845-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/839#issuecomment-31029

## [v.3.26.0716.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607160-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi nhận bệnh Có giấy chuyển nhưng thể hiện Trái tuyến.
![](https://lh3.googleusercontent.com/pw/AP1GczOMOA0AGcJ-UJWVu-MWsxTQWed9b84zDCCVIUKavke_lOSO6NjV433d33nClxEEDXvqvxvVdF5QN-Lvhy2MmYl62kTb20KItGDOjAt5ExD2jF9bxJoOhqVUOB5Nu_BzbhnoTefxYDZxpk8-wre2WM_n=w1166-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP3-XodE3yqoYQ4JGAhR5WLwWA4hGIXseQXkLsN56tLWjpEuDKbZsHasftAEeUWGzbjiFfSylAjgo5c2yVmfaxjRZ4y5WGPNxp0L7msY-XFffJTdPae3D0JyUcOI_UdrKyl8MNcBqRCvoXCSPoI7eel=w1267-h424-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/923#issuecomment-30822

## [v.3.26.0709.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Presscription hỗ trợ thêm mẫu Giấy cam kết chấp nhận thủ thuật, phẫu thuật, gây mê hồi sức theo thông tư 32
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/827
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHAMBENH/BO_SUNG_GIAY_CAM_KET_PTTT_THEO_TT32_NGOAI_TRU.md
- 📕: Bổ sung thêm namsinhqh và tuoiqh để người dùng cập nhật thông tin

![](https://i.vgy.me/qgipLV.png)
![](https://i.vgy.me/pH7Mpe.png)

## [v.3.26.0708.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Điều chỉnh theo mô tả [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md): Thay đổi điều kiện ngày áp dụng, từ `[Ngày áp dụng] <= [Ngày hiện tại của hệ thống dữ liệu]` thành `[Ngày áp dụng] <= [Ngày đăng ký]`.
![](https://lh3.googleusercontent.com/pw/AP1GczMI-X-MRJcfbUfsiUzNStlim_8zvd4V6lO26QIdsHWGnqNlRV-LLUf6MaMwdRJ5__NeayEGB_S0G1bswxH1S8anoCAoejbBnQmhT72MjKjBmMGLv_eeoRNciOd0U-MAKhPkMgcOsri0EpjfviTm3qnc=w936-h475-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/814#issuecomment-30246

## [v.3.26.0707.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607071-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng lấy trạng thái trái tuyến theo Nghị định 188/2025/NĐ-CP và tiếp nhận/hiệu chỉnh người bệnh trái tuyến theo mô tả [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNcSBXWZ3dg2656Gq249HHqzmb740h1CU5Qn_IigaJiIC4UlU6wXs-en8waSq16pUQ4qYXUhFSlyS-PqM_o7uCRhhlv6eiT3MUreN4aYO4Xum1wNhM6Wpz0O-geENTNcqV3s3iA7UG6N8dir5gdlnDd=w1288-h671-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOZL7I9TPczhO9FRTP62veLYEw8xGjTzncFMxiLTWcyZwY3DqeLt9tZ4HFLJcf50R-iI9oeFxZgiFsCBlbFBVdXILOeiCuBHSbwKk9U_9tqysIxBAzLJXQUPpKgX97jNuKFFtQShHWPWvvlY1Wx1Qvn=w1250-h845-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOip8x_oc9_iV8iNXP9L1AeDXO2K3vehqOjQvnQRCUK0GN0P21mOTV8JKJhndSeRtSKD6c0LfGAL6_b4E6HhGACmXqIjVNb39dxDEUI5gL0y-TN8pKhexZ2mgDGPuzYIAqM7qEQiT32kQBPIY6cVAyT=w1529-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/814#issuecomment-30246

## [v.3.26.0707.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32607070-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng lấy trạng thái trái tuyến theo Nghị định 188/2025/NĐ-CP và tiếp nhận/hiệu chỉnh người bệnh trái tuyến theo mô tả [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNcSBXWZ3dg2656Gq249HHqzmb740h1CU5Qn_IigaJiIC4UlU6wXs-en8waSq16pUQ4qYXUhFSlyS-PqM_o7uCRhhlv6eiT3MUreN4aYO4Xum1wNhM6Wpz0O-geENTNcqV3s3iA7UG6N8dir5gdlnDd=w1288-h671-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOZL7I9TPczhO9FRTP62veLYEw8xGjTzncFMxiLTWcyZwY3DqeLt9tZ4HFLJcf50R-iI9oeFxZgiFsCBlbFBVdXILOeiCuBHSbwKk9U_9tqysIxBAzLJXQUPpKgX97jNuKFFtQShHWPWvvlY1Wx1Qvn=w1250-h845-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOip8x_oc9_iV8iNXP9L1AeDXO2K3vehqOjQvnQRCUK0GN0P21mOTV8JKJhndSeRtSKD6c0LfGAL6_b4E6HhGACmXqIjVNb39dxDEUI5gL0y-TN8pKhexZ2mgDGPuzYIAqM7qEQiT32kQBPIY6cVAyT=w1529-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/814#issuecomment-30246

## [v.3.26.0619.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Nhận bệnh bằng file excel thêm các thông tin nhập từ file excel và kiểm tra tính hợp lệ trên excel (TTYT Đức Linh) #794(push lại do chưa lấy dll HosReg.Code mới)
- 🐛: Khi CCCD trống thì kiểm tra dữ liệu báo lỗi:
- 🐛: Lỗi dữ liệu khi ngày cấp các loại giấy tờ bị trống:
![](https://i.vgy.me/smDvg7.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/794

## [v.3.26.0618.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Nhận bệnh bằng file excel thêm các thông tin nhập từ file excel và kiểm tra tính hợp lệ trên excel (TTYT Đức Linh) #794
- 🐛: Khi CCCD trống thì kiểm tra dữ liệu báo lỗi:
- 🐛: Lỗi dữ liệu khi ngày cấp các loại giấy tờ bị trống:
![](https://i.vgy.me/smDvg7.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/794

## [v.3.26.0617.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606171-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Nhận bệnh bằng file excel thêm các thông tin nhập từ file excel và kiểm tra tính hợp lệ trên excel (TTYT Đức Linh) #794
- 🐛: File mẫu chưa có cột nhập nội dung tiền sử gia đình, tiền sử bệnh tật, chưa lưu được ngày cấp nơi cấp các loại giấy tờ:
![](https://i.vgy.me/0CuY3M.png)
![](https://i.vgy.me/D2ZZuR.png)
- 🐛: Chưa kiểm tra tính hợp lệ của các loại giấy tờ và số giấy tờ:
![](https://i.vgy.me/jkfqhK.png)
- 🐛: Bổ sung hướng dẫn nhập liệu các trường thông tin dữ liệu trong file excel mẫu. Mục tiêu: khách hàng có thể nhìn vào file excel là có thể nhập các thông tin. Các trường phải có liên quan với các thông tin thể hiện trên form
![](https://i.vgy.me/eKCWAF.png)
![](https://i.vgy.me/5CH6vs.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/794

## [v.3.26.0617.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Nhận bệnh bằng file excel thêm các thông tin nhập từ file excel và kiểm tra tính hợp lệ trên excel (TTYT Đức Linh) #794
- 🐛: File mẫu chưa có cột nhập nội dung tiền sử gia đình, tiền sử bệnh tật, chưa lưu được ngày cấp nơi cấp các loại giấy tờ:
![](https://i.vgy.me/0CuY3M.png)
![](https://i.vgy.me/D2ZZuR.png)
- 🐛: Chưa kiểm tra tính hợp lệ của các loại giấy tờ và số giấy tờ:
![](https://i.vgy.me/jkfqhK.png)
- 🐛: Bổ sung hướng dẫn nhập liệu các trường thông tin dữ liệu trong file excel mẫu. Mục tiêu: khách hàng có thể nhìn vào file excel là có thể nhập các thông tin. Các trường phải có liên quan với các thông tin thể hiện trên form
![](https://i.vgy.me/eKCWAF.png)
![](https://i.vgy.me/wg6zg0.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/794

## [v.3.26.0616.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Nhận bệnh bằng file excel thêm các thông tin nhập từ file excel và kiểm tra tính hợp lệ trên excel (TTYT Đức Linh) #794
- ✨: Bổ sung file excel mẫu
![](https://i.vgy.me/8WiLMt.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/794

## [v.3.26.0615.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Nhận bệnh bằng file excel thêm các thông tin nhập từ file excel và kiểm tra tính hợp lệ trên excel (TTYT Đức Linh) #794
- ✨: Bổ sung file excel mẫu
![](https://i.vgy.me/8WiLMt.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/794

## [v.3.26.0612.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606121-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Nhận bệnh bằng file excel thêm các thông tin nhập từ file excel và kiểm tra tính hợp lệ trên excel (TTYT Đức Linh) #794
- 🐛: ![](https://i.vgy.me/EH7odP.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/794

## [v.3.26.0612.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606120-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chặn không cho lưu CLS khi đã có ghi nhận ngày in phiếu.
![](https://lh3.googleusercontent.com/pw/AP1GczPPZBGjHCBeRNPsq-4DC_HxLgcC9K3mV-RSXBuBXo_OCPZxmaRXTfc9A82IMmA75pM5xyV257bsPmikip5_PYtFvh90aMGgY9CkBdSE3aFW-cIiJ3BHH2IOaBsVoLbsdUYOd7pa8oCHOGLmwVcWr0su=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/797#issuecomment-29378

## [v.3.26.0610.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Register: Lỗi khi nhận bệnh bằng file excel đăng ký KSK hợp đồng (TTYT Đức Linh) #885
- 🐛: Phần mềm còn lỗi khi ngày sinh có khoản cách ở giữa (ví dụ: 20/ 1/2020)
- 🐛: Kiểm tra Số điện thoại và lưu số điện thoại thì bỏ tất cả khoản trắng và giới hạn số ký tự từ 10-15 ký tự (theo QĐ 1551)
- 🐛: Đề xuất có hiện nhiều lỗi trên file excel cùng lúc
![](https://i.vgy.me/PYGtBy.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/885

## [v.3.26.0608.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606081-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung tự động tính chỉ số BMI trên form thông tin sinh hiệu theo mô tả: [THONG-TIN-BENH-NHAN/Chi-so-BMI.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Chi-so-BMI.md). Chỉ số BMI tự thay đổi khi cân nặng hoặc chiều cao thay đổi giá trị.
![](https://lh3.googleusercontent.com/pw/AP1GczMWvFz_QB4ROT0SBx8vmT1nTNClnpbiBMPGZ6yqt23DxHTA6BOUXuWMDn4LJxNI_YXIi-rl3SJMxEu3WwcYtMZQUbkdvBaYW2evI4kfCDFHbyC7SKhYoooUHtDaLm8Sb6jC_x_K2_2EFC3aZF8pfkXb=w1250-h841-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMrHKEMwwLlzH9w1_JJA7uQwjhWEojRRdy1d2OjhNZBaoggxDx1Hi7sjYfW9eieRnNxUyazia6ZJ6ErPb7W-g9agMUZS4E4etwWpKYuV1S4crFeaz4LU3BUUYXkhc4_PAo1Ra5dr9Vmk5o19GNPGDGp=w1250-h845-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMl--1-LU72qnHbph7myHC8YppEWot2j2owxL2s_8tAfLfH43sVD2EZFj0LNC2PaYetVmL0LgjeYtWM8a3uofawN2UF-QJpXPhUKWe907pYNcGn5HV9Kbw_C8QZcozhSLdp3TYJ89TcTh5V-5lW0gOi=w1529-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/777#issuecomment-29272

## [v.3.26.0608.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Lỗi khi nhận bệnh bằng file excel đăng ký KSK hợp đồng (TTYT Đức Linh) #885
![](https://i.vgy.me/EooU8n.png)
![](https://i.vgy.me/poZNvu.png)
![](https://i.vgy.me/fNqlBa.png)
![](https://i.vgy.me/zRj43J.png)
![](https://i.vgy.me/IMilHg.png)
![](https://i.vgy.me/77RaDA.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/885

## [v.3.26.0605.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606051-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung tự động tính chỉ số BMI trên form thông tin sinh hiệu.
![](https://lh3.googleusercontent.com/pw/AP1GczMWvFz_QB4ROT0SBx8vmT1nTNClnpbiBMPGZ6yqt23DxHTA6BOUXuWMDn4LJxNI_YXIi-rl3SJMxEu3WwcYtMZQUbkdvBaYW2evI4kfCDFHbyC7SKhYoooUHtDaLm8Sb6jC_x_K2_2EFC3aZF8pfkXb=w1250-h841-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMrHKEMwwLlzH9w1_JJA7uQwjhWEojRRdy1d2OjhNZBaoggxDx1Hi7sjYfW9eieRnNxUyazia6ZJ6ErPb7W-g9agMUZS4E4etwWpKYuV1S4crFeaz4LU3BUUYXkhc4_PAo1Ra5dr9Vmk5o19GNPGDGp=w1250-h845-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMl--1-LU72qnHbph7myHC8YppEWot2j2owxL2s_8tAfLfH43sVD2EZFj0LNC2PaYetVmL0LgjeYtWM8a3uofawN2UF-QJpXPhUKWe907pYNcGn5HV9Kbw_C8QZcozhSLdp3TYJ89TcTh5V-5lW0gOi=w1529-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/777#issuecomment-28830

## [v.3.26.0605.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606050-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng `Kiểm tra trùng thẻ` form `Hiệu chỉnh thông tin`.
![](https://lh3.googleusercontent.com/pw/AP1GczPYrFiBEtDgCx5cfSDpHegjsMuw6sCMSlE-EIVs2qmmLvPRVkCxwmV_iDrWhC_eL2-gK_JdXTp8H6UUUuajJzAStp0Vv6ijj3Gq5CZhxUaQGEhwfadxbMPan8n5k9VMeM3B_TT58ho2G_HOibv1XGlS=w1575-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/879#issuecomment-29051

## [v.3.26.0603.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606032-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606032-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606032-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register khi in thẻ khám bệnh #880
![](https://i.vgy.me/ZjhXPY.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/880

## [v.3.26.0603.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606031-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Tính tỉ lệ % tiền công khám trong ngày theo mã thẻ BHYT #779
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/779

## [v.3.26.0603.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32606030-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register khi in thẻ khám bệnh #880
![](https://i.vgy.me/18Kk84.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/880

## [v.3.26.0526.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605261-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin tự chỉnh lại mã quyền lợi và hạn dùng thẻ BHYT #867
- 🐛: Phần mềm vẫn còn lỗi khi chọn đối tượng từ danh sách, nếu chọn đối tượng BHYT khác thì mất thông tin thẻ, nếu chọn đúng đối tượng đang có thì mất thông tin thẻ và khóa ô nhập thông tin thẻ:
![](https://i.vgy.me/SLy9oX.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/867

## [v.3.26.0526.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin tự chỉnh lại mã quyền lợi và hạn dùng thẻ BHYT #867
- 🐛: Khi chọn đối tượng BHYT khác thì phần mềm tự cập nhật lại hạn dùng thẻ, mất thông tin thẻ, khóa nhập thông tin thẻ:
![](https://i.vgy.me/ELKL3p.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/867

## [v.3.26.0522.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin tự chỉnh lại mã quyền lợi và hạn dùng thẻ BHYT #867
![](https://i.vgy.me/ad32ts.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/867

## [v.3.26.0520.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Chức năng nhận bệnh bằng excel lỗi kiểm tra dữ liệu mã xã không tồn tại, đăng ký khám báo lỗi #857
- 🐛: Lỗi mã xã không tồn tại trên danh mục xã phần mềm vẫn cho đăng ký:
![](https://i.vgy.me/8XdiLi.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/857

## [v.3.26.0518.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605181-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Chức năng nhận bệnh bằng excel lỗi kiểm tra dữ liệu mã xã không tồn tại, đăng ký khám báo lỗi #857
![](https://i.vgy.me/FkdFc7.png)
![](https://i.vgy.me/gcwRR4.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/857

## [v.3.26.0518.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: BANT tái khám ghi nhận sai tuyenxml = 1 khi tham số thetrongtinh =3 (TYT Nhơn Ái) #852
![](https://i.vgy.me/PCDMvl.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/852

## [v.3.26.0515.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605150-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chuẩn hóa dữ liệu Unicode (NFC) trước khi lưu: Họ tên, địa chỉ, nơi công tác.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/851#issuecomment-27893

## [v.3.26.0514.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605143-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605143-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605143-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register, Prescription: Phiếu nghỉ ốm có thêm chữ ký số của bác sĩ và người đại diện đơn vị #744
- 🐛: Register, Prescription khi tài khoản người đại diện không có chữ ký số nhưng tài khoản bác sĩ có chữ ký số thì phần mềm báo cả 2 tài khoản không có chữ ký số và không in được CKS
![](https://i.vgy.me/8erx58.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/744

## [v.3.26.0514.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605142-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription, Register mở rộng chức năng Khám sức khỏe hợp đồng cho các đơn vị cấp theo key chức năng riêng #771
![](https://i.vgy.me/uhHKd9.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/771
- 📕: Bổ sung thêm key `khamsuckhoe_hopdong` hỗ trợ chức năng khám sức khỏe hợp đồng.

## [v.3.26.0514.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605141-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: BANT tái khám ghi nhận sai tuyenxml = 1 khi tham số thetrongtinh =3 (TYT Nhơn Ái) #852
![](https://i.vgy.me/ULlptm.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/852

## [v.3.26.0514.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register, Prescription: Phiếu nghỉ ốm có thêm chữ ký số của bác sĩ và người đại diện đơn vị #744
![](https://i.vgy.me/VAciWX.png)
![](https://i.vgy.me/2T2Tov.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/744

## [v.3.26.0513.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register chức năng đăng ký tái khám bệnh án ngoại trú ngày cho phép chỉnh phường xã trống (BV Ô Môn) #848
- 🐛: Lỗi - Register Register chức năng tái khám bant khi chỉnh phường xã phần mềm ghi nhận sai mã xã.
![](https://i.vgy.me/2CHCyp.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/848

## [v.3.26.0512.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register chức năng đăng ký tái khám bệnh án ngoại trú ngày cho phép chỉnh phường xã trống (BV Ô Môn) #848
![](https://i.vgy.me/KaQHEh.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/848

## [v.3.26.0511.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32605110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register, Prescription: Phiếu nghỉ ốm có thêm chữ ký số của bác sĩ và người đại diện đơn vị #744
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/744
- 📗: Trêm form phiếu nghỉ ốm bổ sung thêm nút `In - Ký Số`
- 📗: Bổ sung thêm 2 params `manv_bacsi` và `manv_nguoidaidien` chứa giá trị mã nhân viên của bác sĩ và người đại diện để xác định chữ ký trên phiếu nghỉ ốm.
![](https://i.vgy.me/XYILSo.png)
![](https://i.vgy.me/P3EQZs.png)
![](https://i.vgy.me/i1MlZa.png)

## [v.3.26.0428.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32604280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32604280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32604280-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  GIẤY NGHỈ ỐM - Parameter.ngayky_ngaylap hiển thị không đúng ngày khi cấp Lần 2 trở đi- LỖI
- 🐛:  ***Chỉnh lỗi lấy sai ngày lập khi lập nhiều phiếu nghỉ ốm.***
- 📗: Nguyên nhân lỗi: code chưa xử lý lấy ngày lập theo `iddienbien`, chỉ lấy theo `mabn` và `makb` nên không xử lý được khi cùng `makb` có nhiều phiếu nghỉ ốm.
- 📗: Thêm điều kiện `iddienbien` khi lấy thông tin ngày lập, khi in phiếu nghỉ ốm. ![](https://images-worker.tlt36.workers.dev/i/019dd2cd-d5fc-7a4b-b758-3bdfef2d92e8)
![](https://images-worker.tlt32.workers.dev/i/019dd2c7-7fb7-7afe-920f-ee4006f5c601)
![](https://images-worker.tlt08.workers.dev/i/019dd2c6-cff5-7094-8c12-919ab14bf5fb)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/836

## [v.3.26.0420.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32604200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32604200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32604200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register chức năng đăng ký tái khám BANT nhiều lần trong ngày #816
![](https://i.vgy.me/OX2jn5.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/816

## [v.3.26.0406.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32604060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32604060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32604060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Ghi nhận các thông tin khi kiểm tra thông tuyến #133
- ✨: Ghi nhận thông tin `current.psdangky.tongtienbn_luyke` theo mô tả.
https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-thuc-hien-chuc-nang-ghi-nhan-cac-thong-tin-kiem-tra-thong-tuyen.md
- ✨: Ghi nhận lịch sử thông tin tra cứu thông tuyến
![](https://files.catbox.moe/t23ghs.gif)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/133

## [v.3.26.0327.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603270-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - Form cấp Giấy nghỉ ốm Bổ sung nút cho Thêm Tên đơn vị công ty #686
- ✨: Chức năng import Công ty vào Danh mục bổ sung Lọc tên CTY và CÔNG TY, không hiển thị khi trùng.
![](https://files.catbox.moe/f1f0l1.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/686

## [v.3.26.0323.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603230-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - Form cấp Giấy nghỉ ốm Bổ sung nút cho Thêm Tên đơn vị công ty #686
![](https://files.catbox.moe/nnkmus.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/686

## [v.3.26.0313.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung hàm chung để kiểm tra dữ liệu trước khi lưu dữ liệu, bổ sung trên các phân hệ có chức năng nhập thông tin này.
	+ Cập nhật:
		- Bổ sung hàm kiểm tra chiều cao và cân nặng

		![](https://files.catbox.moe/h1swxw.gif)
		![](https://i.vgy.me/bXz3tu.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/771

## [v.3.26.0310.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603100-NasDHSolutions.json)</sup></sup></sub>
- ✨: `---- ✨: Bổ sung hàm chung để kiểm tra dữ liệu trước khi lưu dữ liệu, bổ sung trên các phân hệ có chức năng nhập thông tin này.
	+ Cập nhật:
		- Bổ sung hàm kiểm tra chiều cao và cân nặng

		![](https://i.vgy.me/k9f733.png)
		![](https://i.vgy.me/DVgDJe.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/771

## [v.3.26.0305.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung hàm chung để kiểm tra dữ liệu trước khi lưu dữ liệu, bổ sung trên các phân hệ có chức năng nhập thông tin này.
	+ Cập nhật:
		- Bổ sung hàm kiểm tra chiều cao và cân nặng

		![](https://i.vgy.me/N6lKBu.png)
		![](https://i.vgy.me/OpWyJY.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/771

## [v.3.26.0303.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32603030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register,Reports: Thống kê bệnh nhân đăng ký khám bệnh qua KIOS #472
	- Cập nhật Register: Fix lỗi lệch dữ liệu
		
		![](https://i.vgy.me/kyMLJb.png)
		![](https://i.vgy.me/26fT4L.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/472

## [v.3.26.0227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register,Reports: Thống kê bệnh nhân đăng ký khám bệnh qua KIOS #472
	- Cập nhật Register:
		
		![](https://i.vgy.me/Iu8KBT.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/472

## [v.3.26.0226.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602261-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi
1. In phiếu chỉ định CLS chung nhiều loại CLS còn hiển thị tiêu đề CÔNG KHÁM:
![](https://lh3.googleusercontent.com/pw/AP1GczOyKAvUM3DowlFRYg8hWbsnnJ9bvs7uyclqM63wn-WsWIEE57GuBq5QG_d3HcWMILsS9AUzBSykCm7z9YyxBKrrxqlWLZojbNxhxq4umdksa70UQDvv4YtrtdkU1vozTi0JxOPlLiyxkCQ_72ylu9qY=w1654-h879-s-no-gm?authuser=0)
2. Bệnh nhân cấp cứu không hiển thị chữ KHẨN và không check Cấp cứu ở tất cả các mẫu nội bộ, mẫu chuẩn:
![](https://lh3.googleusercontent.com/pw/AP1GczOsYri8MZ4yZiPOmgZnYwHgtRSLrJakh-MwepT4VzilG8T2lQsCVn_EAgJBKx95dGKEXiq2CLQmTKQEQ7B4PLTSkQtKQ54jvviNnSiVpidnU41xDwFchuVfbemEps3nvcAsJt6SmPlHKjtiHuqCi_Qu=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOLYJe5n3SbLjlP3dQkYM6XxaAoqSNN0bg36UucnXgGRyRnizJ8IFrV-CTayI5zAF9moeSrQKhCOIuwfwNPAztCg4vVLm_iWfw2TpVyM0srNGpkXGc5aZBeDrQocO1dd3Jag8zIXDerHGbSs6UKQugT=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/672

## [v.3.26.0226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602260-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi
1. In phiếu chỉ định CLS chung nhiều loại CLS còn hiển thị tiêu đề CÔNG KHÁM:
![](https://lh3.googleusercontent.com/pw/AP1GczOyKAvUM3DowlFRYg8hWbsnnJ9bvs7uyclqM63wn-WsWIEE57GuBq5QG_d3HcWMILsS9AUzBSykCm7z9YyxBKrrxqlWLZojbNxhxq4umdksa70UQDvv4YtrtdkU1vozTi0JxOPlLiyxkCQ_72ylu9qY=w1654-h879-s-no-gm?authuser=0)
2. Bệnh nhân cấp cứu không hiển thị chữ KHẨN và không check Cấp cứu ở tất cả các mẫu nội bộ, mẫu chuẩn:
![](https://lh3.googleusercontent.com/pw/AP1GczOsYri8MZ4yZiPOmgZnYwHgtRSLrJakh-MwepT4VzilG8T2lQsCVn_EAgJBKx95dGKEXiq2CLQmTKQEQ7B4PLTSkQtKQ54jvviNnSiVpidnU41xDwFchuVfbemEps3nvcAsJt6SmPlHKjtiHuqCi_Qu=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOLYJe5n3SbLjlP3dQkYM6XxaAoqSNN0bg36UucnXgGRyRnizJ8IFrV-CTayI5zAF9moeSrQKhCOIuwfwNPAztCg4vVLm_iWfw2TpVyM0srNGpkXGc5aZBeDrQocO1dd3Jag8zIXDerHGbSs6UKQugT=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/672

## [v.3.26.0225.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602251-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register phiếu chỉ định cls tự do khi in báo lỗi (BV Thạnh Trị) #757
![](https://i.vgy.me/RIWCK8.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/757

## [v.3.26.0225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng nhận bệnh báo lỗi `dmthebhyt` violates foreign key constraint `dmthebhyt_fk1`
- 📕: Trước khi insert hoặc update bảng dmthebhyt, kiểm tra lại `mabvkb` một lần nữa, nếu null thì add lại `mabvkb`.
![](https://i.vgy.me/YQ7vLd.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/753

## [v.3.26.0224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602241-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Register In toa thuốc lỗi 'lieu_dung'
![](https://i.vgy.me/bQ9DUf.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/733

## [v.3.26.0224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Giấy Nghỉ ốm Mẫu 07 không hiển thị cột `BENHICD10` và `TENBENHICD10`.
![](https://lh3.googleusercontent.com/pw/AP1GczNoG-RwMGqm_SZuxSLlo4We5byrtfQtCYXwsLJTQxH0bzVbDDzn7m41cddDP3U8QrvmwN-05LhwGv8Zln4k7tD2SBswdbv_dxoCQz-1Sn_piVtYG1VC96_V4Y9EwOEhmAsGWJHfCN9FUlKhmhljBTjE=w1585-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/746

## [v.3.26.0223.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602232-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Bổ sung chức năng SMS BV Da Liễu TPCT #683
- ✨: Mở khóa chức năng theo key `sms`
![](https://i.vgy.me/lKMRKI.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/683

## [v.3.26.0223.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602231-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Xem hoặc in toa thuốc lấy sai thông tin para taikhamngaykhi, thiếu thông tin liều dùng, lỗi tachtoa #733
![](https://i.vgy.me/lCArsu.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/733

## [v.3.26.0223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Xem hoặc in toa thuốc lấy sai thông tin para taikhamngaykhi, thiếu thông tin liều dùng, lỗi tachtoa #733
![](https://i.vgy.me/lCArsu.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/733

## [v.3.26.0213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602130-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602130-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Phiếu chỉ định nội bộ của Register hiển thị sai chữ KHẨN tất cả các mẫu:
![](https://lh3.googleusercontent.com/pw/AP1GczNmZxCjsMDMRXC5kjOUCSLG_D4VQnl4e4QPVgvwGkVcZVQj8cjSEuq6Mk0tTieB-pKE2JPneTDvMuXgo3aPNpChkc6Q6BfZb_nau_z1z8Hxq0G5S6hb4PBcCkRYga3h5gDS3InIahFOrYHWCx2Kmdvy=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/672

## [v.3.26.0211.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602111-NasDHSolutions.json)</sup></sup></sub>

- ✨: Điều chỉnh
1. Cập nhật tiêu đề tên loại (điều chỉnh size) mẫu chỉ định xét nghiệm chung (MS: 16/BV-02) thông tư 32.
![](https://lh3.googleusercontent.com/pw/AP1GczOW8Vd-8noSy9hH65tuVYfeEEcNNJd3OqTTKbY2nlurOsmId0YsKyiNuKN6X8be8NQ52pSj60r107_XrZdQgs-pmKsLjACgizfKtVpE_Km6nz5bHo02cwx7mdrhm4HuzYxlTo6FYEcje24PJ4qLSfxf=w1654-h879-s-no-gm?authuser=0)

2. Sửa lỗi mẫu không gom phiếu khi chọn cấu hình gom phiếu theo chi phí đối tượng
![](https://lh3.googleusercontent.com/pw/AP1GczPn6GxFdtlTSG1ylkdnCol-ssVvOq62yDbvfkz0BUx8zGQ-w47XVpE4iD0o0jvR_Pk87S5d6CNgWQhBmtwf6kD9uCHLveB-zKUV35Dlbit8_aXQ9hn3MwvRFJvQTO1Jgh-CLlOi_-G9V90XemVn3HS5=w1654-h879-s-no-gm?authuser=0)

3. Gom phiếu chỉ định nội bộ các kho ngoài TT32 (khi chọn cấu hình phiếu chỉ định TT32).
![](https://lh3.googleusercontent.com/pw/AP1GczMbJlExOPyEsKUgy6nV5JaC_99lfcugOMj8H2rdy4qLi-ewktZH_R3d21wrrWk5s0oWOC_wmGyaseU0lkAAJA9d5YsFiYptFfmRq8V61hU9nTzM0MeM_hBor5zoNLuDNjk5VdEtoTwOCnpa9QyOQiSs=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/672

## [v.3.26.0211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602110-NasDHSolutions.json)</sup></sup></sub>

- ✨: Điều chỉnh
1. Cập nhật tiêu đề tên loại (điều chỉnh size) mẫu chỉ định xét nghiệm chung (MS: 16/BV-02) thông tư 32.
![](https://lh3.googleusercontent.com/pw/AP1GczOW8Vd-8noSy9hH65tuVYfeEEcNNJd3OqTTKbY2nlurOsmId0YsKyiNuKN6X8be8NQ52pSj60r107_XrZdQgs-pmKsLjACgizfKtVpE_Km6nz5bHo02cwx7mdrhm4HuzYxlTo6FYEcje24PJ4qLSfxf=w1654-h879-s-no-gm?authuser=0)

2. Sửa lỗi mẫu không gom phiếu khi chọn cấu hình gom phiếu theo chi phí đối tượng
![](https://lh3.googleusercontent.com/pw/AP1GczPn6GxFdtlTSG1ylkdnCol-ssVvOq62yDbvfkz0BUx8zGQ-w47XVpE4iD0o0jvR_Pk87S5d6CNgWQhBmtwf6kD9uCHLveB-zKUV35Dlbit8_aXQ9hn3MwvRFJvQTO1Jgh-CLlOi_-G9V90XemVn3HS5=w1654-h879-s-no-gm?authuser=0)

3. Gom phiếu chỉ định nội bộ các kho ngoài TT32 (khi chọn cấu hình phiếu chỉ định TT32).
![](https://lh3.googleusercontent.com/pw/AP1GczMbJlExOPyEsKUgy6nV5JaC_99lfcugOMj8H2rdy4qLi-ewktZH_R3d21wrrWk5s0oWOC_wmGyaseU0lkAAJA9d5YsFiYptFfmRq8V61hU9nTzM0MeM_hBor5zoNLuDNjk5VdEtoTwOCnpa9QyOQiSs=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/672

## [v.3.26.0209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602090-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung/cập nhật mẫu chỉ định cận lâm sàng theo Mô tả: [PHIEU-CHIDINH-KETQUA-CLS/Phieu-chi-dinh-can-lam-sang-Thong-tu-32.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PHIEU-CHIDINH-KETQUA-CLS/Phieu-chi-dinh-can-lam-sang-Thong-tu-32.md)
![](https://lh3.googleusercontent.com/pw/AP1GczNfNy_EOav_Z0EQb5WdrU3mhtrtHdLi92LegbJBqgg2E2yhIp0VnBw0BHa2wKWt2TQypTTLbmcYKop4mQfYX4qtaSV5SXwMwFulPHpBrPsvSPIfPhPyJeoHfqGRZrUZzbomokAeWJfGcOi43jxVMXUL=w1271-h804-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPMJC3IAolD_XaQjoIzo5M8Dl4BgAAJk40HnIqq9RnYt86cywpJeJTWRYlsNm8Qjl3VaWRDC0kUnl0V1DTP4zOHeyNEprDKADifIKQhqlQucp4Oka2osK9_R0TLgQz8q_ErZefEskSwm2ytWQSL3z7v=w1279-h440-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/672

## [v.3.26.0205.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602051-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi không tách được phiếu xét nghiệm đối với xét nghiệm không cấu hình mẫu chuẩn.
![](https://lh3.googleusercontent.com/pw/AP1GczP5taRTc2hOlQARwY0cUg2QZuiX99TqsQ8oeBIguYvWhAdepnlTNC1gNRdHA9jlUzzNrcg-lNGD6VYSOItQznUf8QV1WPfb14dJoUYKa6d9-nmsx3oNbD-4E-un6Y1Rhz_s8e5eRebOoK300R9AlqAU=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMI9CcEXB1YH4phpGDwDtnQkynKZ9A-cevyobwl0XKq6piNxRGlAE1Rh2SBjWRLWzRiNG0Rf8riAJfMBlbfY2ujfQynugGBgmIpOnyFjJEeAJvfGU1cZydKE1BkcI6IbyHxijIt_BqBN74lC0XbRZz7=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMXh_TfX9OPvlETA-UWCiFOy2lXim4B4QxgDCZRx5W_RGb3wSmxsHwXPdyXRR5IfJSO0rZubXSuz2pxufeSkAzyxxg5SiKXqrQ2o0xxfRmlynrI6qn4vaom2OiciJUxuHuuUzt4ma_PG0O-jhbmC2DA=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.26.0205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Xem hoặc in toa thuốc lấy sai thông tin para taikhamngaykhi, thiếu thông tin liều dùng, lỗi tachtoa #733
![](https://i.vgy.me/kutMu3.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/733

## [v.3.26.0204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32602040-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Fix lỗi xét nghiệm TT32 chưa cấu hình mẫu chuẩn không hiển thị mẫu chung theo loại.
![](https://lh3.googleusercontent.com/pw/AP1GczPbwWIFA3zPCsmHw_128tRhpntl1iMwMN-gqZf6asAqVNKTKT1oCVx4p2BUKPD48F2TFrODMVowgN8EYJo8cEI96nxuBvwKP0Vmc8J08fcnaZ0ipKXBTSA4ivQRa53KAX246LNa6FdRBtYAKSZqjlG3=w1663-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.26.0129.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601291-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cải tiến/cập nhật các phiếu chỉ định cận lâm sàng TT32 và bổ sung mẫu TT32 đối với các cận lâm sàng BHYT không thanh/thu phí:
![](https://lh3.googleusercontent.com/pw/AP1GczOvlHjqkFNCcts8Qtq-DeiI1A4bhaQmEoTO_oPMCm5Kwm6r7bztfS7YeT5i2IszciOUxJlpZ8Eq1IlTT3iyLBIllgbrsOGVPDNCtGb48HRsDIkKGnmsZ49FfMvyuEqkFwRVYpkXM0Avsl1xPGcInZMl=w603-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczM8ajEOqf2HXHEYnnR5kvBQH3efqb8EtqCD9F3QeFr5uvtYqq2_0K5k3_93B54dPAYnI3gnHWQfhFREOZfwOzPFobdKx9-Q7O3zjOIWrhw57JAjM6tyncf6ercHxZFQQ5YKLyBR0_vP8cVvhcYm2393=w603-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOfLIAm_i3ewW4uIKNKxgeSSVmdDZw6m9jDRNMrWvhcN7GRaFssDpc3L8xp_Ee-HYK-a19c7BMGcGZ7j8lKdR4645gvHDVPisGmqrDG3FtywIh4moCYw-O8j3H-hgWlJX27U640zU6sC5AVXRxMQt7e=w603-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPLjMPMYGvz2HY63Sswt_1sKYbnN-H9GZLwBSLMo7QT4t3F1PqoyGNMYkkeg2IA6o62989_XbzvmPMoEC8gFV8dPM0LRt-Mx5qc3o51lpS7fxPgG5nJkpLN0sNGFcMKVIYxOO8zBqLM_OwkGvEm67Mt=w603-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOXByP5Jm3XsoM68Zx1H0DTc2SaiuDF955JE5609dwU-7o20hdwmw2VtX27EfoPYGtKzwm_HX6zSxu97mH7FjWtsDGMUuDkH8GWvutwTG8JueV0KN2wLwp7mkdWF5Ettx7kPRZ9YNKfnnLWmq9AYhuZ=w603-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMru23ijDbzrEDhhoemErzREx5NyAB2Yb8uEYYXdFXMau_mtIR_6fc4Lwd2JzDdsqcZqXX-CWTVKzqnkXvoF5MHUrVHBBKU9QWgrH3eoAjf_M9-vcuEvbLZGlc6QAxnrPZs_eNj8xax_jXF5R1qF5a3=w603-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.26.0129.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601290-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cải tiến/cập nhật các phiếu chỉ định cận lâm sàng TT32 và bổ sung mẫu TT32 đối với các cận lâm sàng BHYT không thanh/thu phí:
![](https://lh3.googleusercontent.com/pw/AP1GczOvlHjqkFNCcts8Qtq-DeiI1A4bhaQmEoTO_oPMCm5Kwm6r7bztfS7YeT5i2IszciOUxJlpZ8Eq1IlTT3iyLBIllgbrsOGVPDNCtGb48HRsDIkKGnmsZ49FfMvyuEqkFwRVYpkXM0Avsl1xPGcInZMl=w603-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczM8ajEOqf2HXHEYnnR5kvBQH3efqb8EtqCD9F3QeFr5uvtYqq2_0K5k3_93B54dPAYnI3gnHWQfhFREOZfwOzPFobdKx9-Q7O3zjOIWrhw57JAjM6tyncf6ercHxZFQQ5YKLyBR0_vP8cVvhcYm2393=w603-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOfLIAm_i3ewW4uIKNKxgeSSVmdDZw6m9jDRNMrWvhcN7GRaFssDpc3L8xp_Ee-HYK-a19c7BMGcGZ7j8lKdR4645gvHDVPisGmqrDG3FtywIh4moCYw-O8j3H-hgWlJX27U640zU6sC5AVXRxMQt7e=w603-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPLjMPMYGvz2HY63Sswt_1sKYbnN-H9GZLwBSLMo7QT4t3F1PqoyGNMYkkeg2IA6o62989_XbzvmPMoEC8gFV8dPM0LRt-Mx5qc3o51lpS7fxPgG5nJkpLN0sNGFcMKVIYxOO8zBqLM_OwkGvEm67Mt=w603-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOXByP5Jm3XsoM68Zx1H0DTc2SaiuDF955JE5609dwU-7o20hdwmw2VtX27EfoPYGtKzwm_HX6zSxu97mH7FjWtsDGMUuDkH8GWvutwTG8JueV0KN2wLwp7mkdWF5Ettx7kPRZ9YNKfnnLWmq9AYhuZ=w603-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMru23ijDbzrEDhhoemErzREx5NyAB2Yb8uEYYXdFXMau_mtIR_6fc4Lwd2JzDdsqcZqXX-CWTVKzqnkXvoF5MHUrVHBBKU9QWgrH3eoAjf_M9-vcuEvbLZGlc6QAxnrPZs_eNj8xax_jXF5R1qF5a3=w603-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.26.0127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601270-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register/Prescription: Tỉ lệ tiền công khám khi đăng ký nhận bệnh
![](https://i.vgy.me/MdkrOA.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/716

## [v.3.26.0126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Hiệu chỉnh thông tin cảnh báo thiếu sinh hiệu nhưng nhập vào không lưu được #714
![](https://i.vgy.me/u3ZqgS.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/714

## [v.3.26.0124.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601240-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Tổng hợp sửa lỗi mẫu tự thiết kế chỉ định cận lâm sàng Thông tư 32.

1. Phiếu XN nước dịch:
![](https://lh3.googleusercontent.com/pw/AP1GczNBczYbF2p96jMkRcbcAKsq6Ca00jAOyjBeXF7SPwzZ8i1H_bV9DjhgMnIX51zmJ-aXVRmgPr9ODck_Hdyxca9NOVRa7vKj5xDDoTbStvHcmtzoAHngKDWocaeMP-mQjlOPuAbLUDdyNoYn0tF5dW4M=w603-h879-s-no-gm?authuser=0)

2. Phiếu huyết học:
![](https://lh3.googleusercontent.com/pw/AP1GczOturNFTg0pIJ3-nLx89Tu_rYnlWhRKUuoBQQTUKextELL9-MX786jTv_GQCbgM8rCBHlJBnZ_bSLboz8c-yJJA9Iub9VaAhU__fkgGISjP-4eFw3SlgSj5kZcpYacXUcjuezDcdDhlUO9UBoMF3kTn=w603-h879-s-no-gm?authuser=0)

3. Phiếu hóa sinh nước tiểu:
![](https://lh3.googleusercontent.com/pw/AP1GczNb1c1OqQBZs0kd5pa2Yvzys3_11mol6IFlyg8WGDsXrB8muIL4oBfb-0Q4tg5BFVoarLd2SCvXUuFFLfDVnpt3G4y9xpQyI06novj0LqXLCmHP5P98XSMqlb66AkoSyE8W5ylcQutkVe97tB7K3e-8=w603-h879-s-no-gm?authuser=0)

4. Phiếu Vi sinh:
![](https://lh3.googleusercontent.com/pw/AP1GczNp-K3niG7_nV_slXJbK-QLlFt6HfSTvjaZYv2vQ7owqslMaFsHxehsMA0MfCU2sWrS-lM5wuEFpxz8HlBc6XM-Gi7plDp8u38iVU4JEkFwYSRJQCM3FPhn_FNISbN7Oey0KYXXO8hkxwKwjB2vQGyy=w603-h879-s-no-gm?authuser=0)

5. Phiếu hóa sinh máu:
![](https://lh3.googleusercontent.com/pw/AP1GczP8idQ49BnJ_db8gu8e2_1i9G879sHzJqjdjAVqOaRIGh69PBB6_44P0h8bj8aD8sOFVXNg2C8xBlJkP9iMbtau0Z39LyOJPORV44W7cIy0-jHvMHUgiVn7wbCE0UvCuNgdMtjNCYr57h6SjGefu9UY=w603-h879-s-no-gm?authuser=0)

6. Phiếu Rối loạn đông cầm máu:
![](https://lh3.googleusercontent.com/pw/AP1GczNy0xb651HlQw2aHa8PHuMGzmBdDQrxAtKJ601TyByOX5Jx_--c0EX4OKbPJQR9QshDfj2HQP20XrPt6vD9cHX1FyD4QFGcwtwQBlZKJVtLR5Kr_AXXS9BdsVgvqvQdLwQoBw1Hq6UdI5pkd8qwY36i=w603-h879-s-no-gm?authuser=0)

7. Siêu âm:
![](https://lh3.googleusercontent.com/pw/AP1GczOYTrEdm1tB3hvn_A21AoXsVYzfQh0grmykJ64EuXLG6wvOwEfxkvV-dEO4Rlv4LSt2n_fbso8GfBjicRWkHVZUBqYZAILFh0P1IjtvD8NjTjy5LQqtmOunebcG7KBtinCac6XoPUbgCfBQ3B5nZbR5=w603-h879-s-no-gm?authuser=0)

8. Nọi soi:
![](https://lh3.googleusercontent.com/pw/AP1GczN6nuy6PCeoICF92UjrOu8O7C-CPCGbLB-Evke9_XRh-zX4ACmVqpVF-hugqZl7DKg8nFnKOmIVBYeSU0pywz8hd3FtQf0MBX4WEhf9ERi_yRFoaVVbae_HSp1wSaru9i2rb9qifWdQeiBvI_WLxd2a=w603-h879-s-no-gm?authuser=0)

9. Xquang:
![](https://lh3.googleusercontent.com/pw/AP1GczORVLwURg4ent3I7GA_600-5pWFdzODIiaVYL4X7IAVS8NLcUpJkB8SdmvjH-8VKPu1IwYHdy6NvYarHS4UwQmqTh7ZkDuiWJlxyBOig_p2qhU-bq01HuUbahoi6uO3kvn-ZWGDkF58FvORAhE0xm8O=w603-h879-s-no-gm?authuser=0)

10. Chức năng hô hấp:
![](https://lh3.googleusercontent.com/pw/AP1GczPZW8Oj-C-ttHbcClWtYoddqUTz0hullnHZ0PsaDn-kvDTi-q1bh8Nyxneowx1gCi-YjcbYrgddFb0cFt0JeDMl92cTK-sg9HrGoBxJCH92PegNPSUa2HZOvxbx04cI-w0DSPFZn7nBpbINKjvMWdAk=w1240-h879-s-no-gm?authuser=0)

11. Điện não:
![](https://lh3.googleusercontent.com/pw/AP1GczP71JmDb6VITYGrqcqaTo7mqpwt5BA9gayUEEV4k_78bGFvWfGWLnI3HghYD5UKJXD6TGNKPGVX_ILFtGESPVFAb7awUOpKFF_cz61gXl_pzdintdRlu50h5ccmmJnxyOUaJ7b0EMzGHGXDVJmRuE9X=w603-h879-s-no-gm?authuser=0)

12. Điện tim:
![](https://lh3.googleusercontent.com/pw/AP1GczPqCb5OhDJbg2DeEGCqI5fvuvkKOFha3mRBuDbA3NKQNbIAugZSIn2qEKE-D8VbYiNsVxYc_04iSQceXB40gGQ-NqqMENysUij8bVJef9fDlfpMTQBXtkb5pOT4IRHcmknVRIzE1JCwreVVbkUm73Qg=w603-h879-s-no-gm?authuser=0)

13. Bổ sung phiếu chỉ định TT/PT:
![](https://lh3.googleusercontent.com/pw/AP1GczPyJub0QRdlZvsy0KO368IBQhP_QNyLUPXiCFDPbUsfkeXo3_mcIzdFpLT3y4YayJAyCBPATlrsBs7bPYIU5AtMkh0q1qg5KyQ1s_OR3MrPSxtGBn17U2aab1JcdUnlUqd2JeEPUe_P6zjD6uVbhCg7=w1211-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOmwTm1qgDId3SdTuSOm9lN32N0FcZGVQnr5tbLkb_Lzbhev1FGbSwsUz673kKS6_ZDMujE51Qm4QyFh6RnRdoKGdOSGHYVOcqK-i9gJj9DO9-kOOXA4i6zDfCSe_f1Q_-SyRgWi-RneuWUJQh7xEXA=w603-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMqvkOVl3d2iUH0X0y2BHDHCoQXstaNQlnA9BAyEDHVoenFbPRmscU9SHng4ZKo7wc7pPimYDF_6d-pjZEFTe2VAA2QLZtGH-4UZ2zvZq2x7owdqyeHw-iJKv9c0eM6nRxMPpjo0P1DNSc6WZ1iIfeE=w603-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.26.0123.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register/Prescription: Khi in phiếu 01 không cho chỉnh phiếu nghỉ ốm #711
	- Cập nhật: khi đã in phiếu 01, không cho cập nhật phiếu nghỉ ốm

	![](https://i.vgy.me/UOnZSB.png)
	![](https://i.vgy.me/MYiVAD.png)

	- Khi cần cập nhật: mới khóa phiếu 01

	![](https://i.vgy.me/xcLddj.png)
	![](https://i.vgy.me/idITxX.png)
	
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/711

## [v.3.26.0122.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601221-NasDHSolutions.json)</sup></sup></sub>

- ✨: Tắt parameters panel XtraReport.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/105

## [v.3.26.0122.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Hiệu chỉnh thông tin bệnh nhân có BANT không chỉnh được thông tin lãnh thuốc Lao, thông tin chuyển viện #710
![](https://i.vgy.me/44GRcO.png)
![](https://i.vgy.me/8Swtms.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/710

## [v.3.26.0121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601210-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Bổ sung khi gọi số thứ lớn hơn 1000
![](https://i.vgy.me/0gxKce.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/652

## [v.3.26.0120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601200-NasDHSolutions.json)</sup></sup></sub>

- ✨: Tắt parameters panel các mẫu trang in tự thiết kế.
![](https://lh3.googleusercontent.com/pw/AP1GczOWPu_6cQEZEOjzPngk2d_ExK1nsFofUcjX_cC-RdY57H-LIWXsTcrEsESkK6tjLbyc8W6AzbIC3vo0bE9hTjEtVeKoOA7j2M14HQgBS44xtZkzwOiwmNWnDz9eTKYusYU5fvKGPY5ZDI4z2p9Zo9pR=w1353-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/105
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.26.0116.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601164-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601164-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601164-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi in phiếu chỉ định CLS TT32.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/105
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.26.0116.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601163-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601163-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601163-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi in phiếu chỉ định CLS TT32.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/105
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.26.0116.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601162-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601162-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601162-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Prescription : Lưu nhận bệnh báo lỗi cho tất cả các đối tượng - LOI - dh-issue- #696
- 🐛:  ***Chỉnh lỗi lưu khi nhận bệnh (Lỗi kiểm tra có điều trị BANT để cảnh báo).***![](https://images-worker.tlt41.workers.dev/i/019bc5b5-afcf-7ad4-a84f-d01badf166ad)
- ⚠️: ***Chức năng ảnh hưởng: kiểm tra bệnh nhân có điều trị BANT để cảnh báo theo tham số: `bant.dangkykcb`***
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/696

## [v.3.26.0116.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601161-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - Register/Prescription Bổ sung nút load danh sách tab Danh sách bệnh nhân đăng ký
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/651
- 📕: Thêm nút làm mới danh sách bệnh nhân đăng ký trong ngày

![](https://i.vgy.me/SnAANl.png)

## [v.3.26.0116.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601160-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung Phiếu chỉ định xét nghiệm TT32 lấy cấu hình khi tham số `xn.sudungmauchuan = 8`.
![](https://lh3.googleusercontent.com/pw/AP1GczMbh7HLtrzEIuY4wDKmHT_lCCpvVe5DQKk5MCC0hQHzo3Ye5RnvozgyBbae1EP0VS_zmbLyTC--qKyJtUJTGUFvCeKdRox7B0DmRvFORVGVBMtMBxO-iDwB6OShK7r5W_T0leY-yPF7UKEVJkKzk16m=w605-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNS7w7ORM-uPaM2g4KwostgI7O64Wb72-9ePGsUyE2g61-MbftFk__g126vqhea2cROHyQ4G56cS7L30zKosIXaZal_2DVgPRbsbeTHIKxpW7gArebqYtg9zsa0srVVyqs7QxGsGcQqCMC5ED8Lkosq=w1025-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPHj2Ax5RfxoEcItyMVnd2GQjHYcmlWLlNS1WwLfGXw9-Njlyc-b8SRor9psOBXI-IrejDv51GYiWEYNj9yVcG6aZ3iJyum5lRj3prfHP1bG1mpRaMbpSzaME13dVMF2BsAeIZK2N7kBKDC0YFzgdkO=w775-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOzfyhtvb_bUM4eCCV0XKc-4SdULjvzhJl5zM-YRHgWnD5GDrM5syoqP5A_N6HP7_EgbLIL1D-5ILbfYXRjqiNz0mSducX811B7Hw8oAmUDf-RaeLs_ZcHJ0cCPeZB4RVIcxKsl3U13OZKFKYV-K9LV=w721-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczONBp7OmzBrC2rOpTkOM_4fmUThVHuPUecFEhbh0CsLTP1TgAcUnvxV-fn6RAlGA8H3M-a9unu6Od7l8q23Xg1rTf8XepAejcqX8xxcLeRJALzM44hzYGRcK5r6WaHxuMMoupev_g84pxcLLrcaXBi8=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPonj25XHKnGcW17VaJ1F2aWzQjwPQejZ4R79VMg1NvishOb4TKwGes5lALSdNClWVZEpfad6PzFfuWrXLl4toSJpI_T2r6ljBj9-eQnwby6pX0tpAK6p2By73WQmdc1_1BkbK6nL7pgryE_xvxKGQ-=w1406-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOe9vGLR6BUFRDkH0ilD5gL5SVLTsHJ6g0H4uYcXuWOd3GzI4vDvxO9IlQ9MQT0IqWLW2_-DfS96oWUuzjF_ZVb8ODaWLScKW7v3PeXe0RPW5omhNEjNCfpCB69kSPesL2O5vkviBGBq2KDcwvuH8Bd=w1655-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMclSfZF6ljuOKB7AjsSDuzFliDCyMXxefz9eIK1shuM756Q7f7GqwxkrEYjbKxsxFCJ87jCQaz-eJP41KXN6_xhgYxaNWE89jwYA0bRfYzB0HYGZbvLhyulyQe5HoNtrags2pBG-SXkMTQY0kXfy7U=w1864-h875-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMPDXaJuoS10VACb4KqGycXcLQ8oIRbUdIKJrFQ4C9u8GIrboHSi5Ch-hnGBSKLOCIyoTH5tSck5OCYYPlKlbvfwLoa9QFbe8mtqamRXDZwXY69X8QnfVzoYBAgGvfVgiL_BCScV6cCOdsGe0OKC-25=w1655-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.26.0115.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601154-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601154-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601154-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung Phiếu chỉ định xét nghiệm TT32 lấy cấu hình khi tham số `xn.sudungmauchuan = 8`.
![](https://lh3.googleusercontent.com/pw/AP1GczMbh7HLtrzEIuY4wDKmHT_lCCpvVe5DQKk5MCC0hQHzo3Ye5RnvozgyBbae1EP0VS_zmbLyTC--qKyJtUJTGUFvCeKdRox7B0DmRvFORVGVBMtMBxO-iDwB6OShK7r5W_T0leY-yPF7UKEVJkKzk16m=w605-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNS7w7ORM-uPaM2g4KwostgI7O64Wb72-9ePGsUyE2g61-MbftFk__g126vqhea2cROHyQ4G56cS7L30zKosIXaZal_2DVgPRbsbeTHIKxpW7gArebqYtg9zsa0srVVyqs7QxGsGcQqCMC5ED8Lkosq=w1025-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPHj2Ax5RfxoEcItyMVnd2GQjHYcmlWLlNS1WwLfGXw9-Njlyc-b8SRor9psOBXI-IrejDv51GYiWEYNj9yVcG6aZ3iJyum5lRj3prfHP1bG1mpRaMbpSzaME13dVMF2BsAeIZK2N7kBKDC0YFzgdkO=w775-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOzfyhtvb_bUM4eCCV0XKc-4SdULjvzhJl5zM-YRHgWnD5GDrM5syoqP5A_N6HP7_EgbLIL1D-5ILbfYXRjqiNz0mSducX811B7Hw8oAmUDf-RaeLs_ZcHJ0cCPeZB4RVIcxKsl3U13OZKFKYV-K9LV=w721-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczONBp7OmzBrC2rOpTkOM_4fmUThVHuPUecFEhbh0CsLTP1TgAcUnvxV-fn6RAlGA8H3M-a9unu6Od7l8q23Xg1rTf8XepAejcqX8xxcLeRJALzM44hzYGRcK5r6WaHxuMMoupev_g84pxcLLrcaXBi8=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPonj25XHKnGcW17VaJ1F2aWzQjwPQejZ4R79VMg1NvishOb4TKwGes5lALSdNClWVZEpfad6PzFfuWrXLl4toSJpI_T2r6ljBj9-eQnwby6pX0tpAK6p2By73WQmdc1_1BkbK6nL7pgryE_xvxKGQ-=w1406-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOe9vGLR6BUFRDkH0ilD5gL5SVLTsHJ6g0H4uYcXuWOd3GzI4vDvxO9IlQ9MQT0IqWLW2_-DfS96oWUuzjF_ZVb8ODaWLScKW7v3PeXe0RPW5omhNEjNCfpCB69kSPesL2O5vkviBGBq2KDcwvuH8Bd=w1655-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMclSfZF6ljuOKB7AjsSDuzFliDCyMXxefz9eIK1shuM756Q7f7GqwxkrEYjbKxsxFCJ87jCQaz-eJP41KXN6_xhgYxaNWE89jwYA0bRfYzB0HYGZbvLhyulyQe5HoNtrags2pBG-SXkMTQY0kXfy7U=w1864-h875-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMPDXaJuoS10VACb4KqGycXcLQ8oIRbUdIKJrFQ4C9u8GIrboHSi5Ch-hnGBSKLOCIyoTH5tSck5OCYYPlKlbvfwLoa9QFbe8mtqamRXDZwXY69X8QnfVzoYBAgGvfVgiL_BCScV6cCOdsGe0OKC-25=w1655-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.26.0115.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601153-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601153-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601153-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register,Prescription: Bổ sung chức năng lập giấy báo tử, bệnh nhân tử vong ngoại viện #427
	- Cập nhật:
		- Cập nhật cấu trúc:

		![](https://i.vgy.me/445VJH.png)

		```sql
			ALTER TABLE current.psdangky
			  ADD COLUMN IF NOT EXISTS ngaytv TIMESTAMP(0) WITHOUT TIME ZONE,
			  ADD COLUMN IF NOT EXISTS matttv VARCHAR(20),
			  ADD COLUMN IF NOT EXISTS matgtv VARCHAR(20),
			  ADD COLUMN IF NOT EXISTS nguyennhantv VARCHAR(500),
			  ADD COLUMN IF NOT EXISTS maicdgp VARCHAR(20),
			  ADD COLUMN IF NOT EXISTS kqcdoangp VARCHAR(500),
			  ADD COLUMN IF NOT EXISTS maicdtv VARCHAR(20),
			  ADD COLUMN IF NOT EXISTS khamnghiemtt NUMERIC(1,0),
			  ADD COLUMN IF NOT EXISTS tvtruoc24h VARCHAR,
			  ADD COLUMN IF NOT EXISTS quyen VARCHAR(20),
			  ADD COLUMN IF NOT EXISTS so VARCHAR(20),
			  ADD COLUMN IF NOT EXISTS tvtdcapcuu NUMERIC(1,0) DEFAULT 0;
		```

		- Module Register:

		![](https://i.vgy.me/IfsGBx.png)

		- In giấy báo tử theo TT25:

		![](https://i.vgy.me/avNqb9.png)

		- In giấy báo tử theo TT24:

		![](https://i.vgy.me/qdK1DC.png)
		![](https://i.vgy.me/sGEXVM.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/427

## [v.3.26.0115.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601152-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register,Prescription: Bổ sung chức năng lập giấy báo tử, bệnh nhân tử vong ngoại viện #427
	- Cập nhật:
		- Cập nhật cấu trúc:

		![](https://i.vgy.me/445VJH.png)

		```sql
			ALTER TABLE current.psdangky
			  ADD COLUMN IF NOT EXISTS ngaytv TIMESTAMP(0) WITHOUT TIME ZONE,
			  ADD COLUMN IF NOT EXISTS matttv VARCHAR(20),
			  ADD COLUMN IF NOT EXISTS matgtv VARCHAR(20),
			  ADD COLUMN IF NOT EXISTS nguyennhantv VARCHAR(500),
			  ADD COLUMN IF NOT EXISTS maicdgp VARCHAR(20),
			  ADD COLUMN IF NOT EXISTS kqcdoangp VARCHAR(500),
			  ADD COLUMN IF NOT EXISTS maicdtv VARCHAR(20),
			  ADD COLUMN IF NOT EXISTS khamnghiemtt NUMERIC(1,0),
			  ADD COLUMN IF NOT EXISTS tvtruoc24h VARCHAR,
			  ADD COLUMN IF NOT EXISTS quyen VARCHAR(20),
			  ADD COLUMN IF NOT EXISTS so VARCHAR(20),
			  ADD COLUMN IF NOT EXISTS tvtdcapcuu NUMERIC(1,0) DEFAULT 0;
		```

		- Module Register:

		![](https://i.vgy.me/IfsGBx.png)

		- In giấy báo tử theo TT25:

		![](https://i.vgy.me/avNqb9.png)

		- In giấy báo tử theo TT24:

		![](https://i.vgy.me/qdK1DC.png)
		![](https://i.vgy.me/sGEXVM.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/427

## [v.3.26.0115.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601151-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng in toa khi toa thuốc có thuốc nghiện/hướng thần.
![](https://lh3.googleusercontent.com/pw/AP1GczNU7DOItniNXQkDCO6M-Ud6lX4c4W58tcfdbAv_yyJHYkAg5_lQPRjLH8_j6Hirgs1OfxixEhXUHbvO8q2HO90YB3dsVClVnAxiuCmV2zyEvQBPnf34ol8A3aQaTeBiqoxiU8y5dx9lnLB0W2ESs6Uw=w610-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN3acmuJ1TWc-VkAr6g_LiPwqJhnbfg2vx9UncW3UcyAyHUYO3nDytbAniIDtj03qzJuowVBpPZ3FpOIZAHoM7tn_M_FbeO40471S5mMrnUrVP8xkN6GetHrkdXUPOp7BC9XCUP9GFSLkL6CVqi0Wrt=w610-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/595

## [v.3.26.0115.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Prescription: - Hiệu chỉnh thông tin không chỉnh được đối tượng #693
![](https://i.vgy.me/ypxs26.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/693

## [v.3.26.0114.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601141-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cải tiến Register, Prescription - Không sử dụng SELECT * #102
[Mô tả chỉnh sửa](https://github.com/dhhiswork/Mo-ta-he-thong/edit/main/Thong-mo-ta-cai-tien-prescription-va-register-select_*.md)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/102

## [v.3.26.0114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Cập nhật thư viện fix lỗi báo cáo Lượt khám theo BS, Sổ PT/TT
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/683

![](https://files.catbox.moe/c986x8.png)

![](https://files.catbox.moe/onsgbu.png)

![](https://files.catbox.moe/9m5adz.png)

## [v.3.26.0113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Lệch số liệu báo cáo lượt khám bệnh theo bác sĩ giữa các module (BV QDY CT)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/683

![](https://files.catbox.moe/xqnk7d.png)

![](https://files.catbox.moe/8hb1e0.png)

## [v.3.26.0112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cải tiến Prescription, Register
- ✨: Không dùng upper, lower đối với mabn, makb, maba để tận dụng index.
[Mô tả chỉnh sửa](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-cai-tien-prescription-va-register.md)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/99

## [v.3.26.0111.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601110-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Thuốc không cấu hình loại toa bị in 2 toa khác nhau.
![](https://lh3.googleusercontent.com/pw/AP1GczOYDhrhpSa_sxUL0BZ90OilAjTibgkIgXMf8mgTsPEMNMhHtIhkWmsORpo72l5HnVJzDCh4I8PTA3CHhaCZwK4-hhd7Y9achfake3PlqOe1lgIUODaAkS61NoGOu1b8M_kCCcHEJ30XhFAZgIGGlzu7=w1059-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczM6AEuJqUaLfPL6Ux9Jy-pm4Pk4F1qIRHdoR5rHmJQEyVCx9eP7s-TLz8FKIYlS5wQlEZtgYubLwHxmNapp-7uKUGnaOX4hrcYra_liYp7EBT8T2r5ZNXovgntO7EZF3KdnuAeIQp9YyJrpTU9oDZ0Q=w1050-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/595

## [v.3.26.0110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601100-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung toa thuốc ARV theo mô tả [ARV/Thuoc-ARV-quy-toan-cau.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/ARV/Thuoc-ARV-quy-toan-cau.md).
![](https://lh3.googleusercontent.com/pw/AP1GczOBgjFNRPsWvJP_HrM2K85UeBul88IlJ2wGBH5jN4adwP1NmiA4w2YwOX2tAg7sk1BAEzHXx2Ki8UJs83XOzkxuOl2ikKGiuTqnFMHpO1fNuQusDMcT-4euRGBdm89WqvbQH9FXaA9yqRFiRWTtNxSZ=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPwWjgU5MfqCXeVdrAjrL-IgrISTzl8UkZQYXZpr3k1h3C1KIDAxOyWnn1T6NZPPYriBGVjGZqCQcmFweW3ph0Mbb4MDZNJ4ohaGO_dpcKz187Fs9uII4hjTJ69ke8UMVZFsgOKYqotKg-zvK7t0Ibn=w610-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/595

## [v.3.26.0109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Load tự động mẫu số khi lập phiếu nghỉ ốm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/635

![](https://files.catbox.moe/nwmjs0.gif)

![](https://files.catbox.moe/66g35b.png)

## [v.3.26.0107.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601072-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601072-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601072-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Điều chỉnh lỗi sử dụng mẫu mặc định trên Prescription thì Treatment in lỗi và ngược lại.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.26.0107.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601071-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cảnh báo khi có thông tin CCCD nhưng chưa chọn loại giấy tờ.
![](https://lh3.googleusercontent.com/pw/AP1GczMXYTWQn21hdOyGPkFUjyFkQLx3a-Uym5UL9eu4LiGjM-vxc4uFRTvf_vOlVtTjJ1xSn0DgELZacADDXTgjLjvckb56w7TUst_CEpAn8sad6GKs_0X-Fr7yJHl-2DKQ0ySk14iCsOLo4lFh8XKXHR6g=w1265-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOw-yRQ6XthOH94rh6ONWTaX3ak78YqdFyKGOr-aO0jfUNQE5KZ-DC_iUWf8dPWZCyycx3jhe8wmr5kNULSSHV2-1KjQXG1Z0aAIotAGpbeaWmoxzP6F9x0Ue38aEeHSY5d5uUfdlfgffT1x-x38lu8=w832-h831-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNcw1h-ul4GZI729z2E3Rr6Vp0jUvBXvnIQn3lK3y4FN33rn64t4sbzPwNgExg3fJnxhN97prRUKu3Z6RpTEDgze6G6emltmRS2tYimpBtgj63_HeKVj-ZQ2Jf9GHkFxzkxAIsj4RivR_wpW8xyZwyq=w832-h831-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/634

## [v.3.26.0107.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601070-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cảnh báo khi có thông tin CCCD nhưng chưa chọn loại giấy tờ.
![](https://lh3.googleusercontent.com/pw/AP1GczOoglb-2m_W3a4kMeRB_aL1SqCQSkrSeEflSNoXerZJbQcbqx6jL3Ww-poFRvmGX7eqOjNQ-2XuwyWKrNTd7-SQbOXMbBgcMRkzzQ1jkBt5R-AV_tgCtfKgsfn5XLMeFWn7-4s75G3DhXN3-tnRMCpW=w1233-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNI-MKXOKSKZCtsW864krx6a6osZmxgME80HMmlOW18Vi72XjMqbOYC_0KdztE1O7EZpV-bzKjtu3if--b2SyCdTBp0PnWI3fjnRBDT4Pt1vkPqBF_FZOrGeI4DkxmPm1nN3GuUg5FXRKaxuQ1KuvGY=w832-h831-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP0rbrgql7EgUCaF7aR_GM-3yYlQ6IzhhMN3TZie-cRwK-dyUBT0DjEmj52ULcfI8gP-Ztfw5qPv5vHF-qlMBMy-H0QygbRzkrQ-y3_Yvuiwq83CYkT-6csSxsQVvfL7lUh8dC9OpF5hitXHbE0Empx=w832-h831-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/634

## [v.3.26.0105.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601051-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung mẫu chỉ định cận lâm sàng tự thiết kế theo Thông tư 32 theo mô tả [PHIEU-CHIDINH-KETQUA-CLS/Phieu-chi-dinh-can-lam-sang-Thong-tu-32.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PHIEU-CHIDINH-KETQUA-CLS/Phieu-chi-dinh-can-lam-sang-Thong-tu-32.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMkoWRsx-pxONVA6MChKL1KLT8T1xtsHPm-chB9pItg_hi3HpsTQc2l7qwL5METnx6fLeSoc5FeRNFsvq_WvtRZSIoPhNkb8ugG7YjqWIFSjkW5YrYwAa809h7ZkAg0NfUMb8Hzj6YgN5QaFR1Od23g=w869-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNIFFOgh0OJf7p6BWceVSUW-gT-Zb49ONlyIwCDojmLLl_MBAJU8vC-z1AJWP_bPtGgwmoIvPpzVVDNU53ymOVu-op6oeHSHzyB9OeDPBd4leG3UYgI6thZ6VSIG61_4MAsZWbtN2-LZQLkdAWbU8lU=w869-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP-2bRZQTZLR1zcwq7MGafQNW-43m07yDt1x9wclms4rRHbCj5VI9EYFAv3V6N9mCIOtg7p0rt06bby-hwrafRP-b9T8hmcgnuTefBuDDqtW1d9cqDpdMRYCLCllIlDNVwNLn-s_7ywEEhpODj507OX=w869-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNVg3nIHDBjAiyibsDhSSodRCg3fC8ulLbCTTfo-6d_pgG5MYGsbY6QVwccMb0Jx-hbC59JeNy93WsXpOX_jkrL3oIQtepCsuKkmTobss485x02nCAQdxTnXByuo0Kr2bQsD7q8YjI2XU5lg4zT-Lj2=w873-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPHKCrkWcegGKl9ZhdwHKrexHneHk0LQ242sLL4A1ayATDqeyskjsDn_h1Tz4AaQ3Crynh9q1rDmhlQELFiSXQcGzmcOK2kAz6Jz6aCaFceOvYdDD0fgAgBP4OMc0wd5tbVFqs3BCnniLA1N-WnaVZC=w871-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNWjuSj_wEJ3xakRIT34E_1fK0rcc_Q74YTXIEZaho7sQOtQAZd8N7-H8-b64n_3G3k_Aj8V10hS342Wsv8uUnG_r3Q1Mi105Vq2mG3-Rdy0F8qgDTx-Se3h-c9wrK6lV3bDReHXjWKO8HdCqM3QyZ0=w869-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNo9xjoacS4jT39Ci6vMSOihrR9X6Bbn8e1hsmBREp0goX_V7N1h4zBEl2ivbHy4Lj6PuUeJwJyIG-LFkxqcpMafHhbaBv7p6OwQ4oGqNXmdMUnSpL8eQ82xhVZcBUpcF-NZ5ZZOtCnAx3lHP073-r9=w869-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczO0jZfzs3b8ltHWOwUaegD_QTLJAMhA2fZQDeL8Z0oAL-RZnextMG8gqGXEKRrPQHSWUhAwufhJJ4XJMQjm1LFrYPxIxEQiev3CqwYBu_4brbzhmAkz5U57vC0Wr7ktNbqj4KD8JBxwSjpAH0PsDvKk=w866-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMic2VLvrPW5962W9z9K9EfTniEIp68kxaz0QeNJ8z7iMGvYPR-SOwbno01x7ouJBYB5yN-48Ts-ox9w7dxu3_C7QfKjA-ifIUg_JkG0TC-7YNJX9_O3bleTTq53qjB0Lus6tANkgervxzzmDe0fA8b=w871-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPRfkKggPWo3iYckm9zTOicU-bY6r_iVFxwcThB8OfudDwx_bzEZok6KNVriHt_e1XCY_DwtCuJE0BeL78_Q0TqzwkFv6jlrU2M464NZ7fILK4XuiAwmVy6cCGPTdm7mBoxGMVYCyUlx6ZTcJ5FWj0C=w879-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.26.0105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32601050-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung mẫu chỉ định cận lâm sàng tự thiết kế theo Thông tư 32 theo mô tả [PHIEU-CHIDINH-KETQUA-CLS/Phieu-chi-dinh-can-lam-sang-Thong-tu-32.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PHIEU-CHIDINH-KETQUA-CLS/Phieu-chi-dinh-can-lam-sang-Thong-tu-32.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMkoWRsx-pxONVA6MChKL1KLT8T1xtsHPm-chB9pItg_hi3HpsTQc2l7qwL5METnx6fLeSoc5FeRNFsvq_WvtRZSIoPhNkb8ugG7YjqWIFSjkW5YrYwAa809h7ZkAg0NfUMb8Hzj6YgN5QaFR1Od23g=w869-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNIFFOgh0OJf7p6BWceVSUW-gT-Zb49ONlyIwCDojmLLl_MBAJU8vC-z1AJWP_bPtGgwmoIvPpzVVDNU53ymOVu-op6oeHSHzyB9OeDPBd4leG3UYgI6thZ6VSIG61_4MAsZWbtN2-LZQLkdAWbU8lU=w869-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP-2bRZQTZLR1zcwq7MGafQNW-43m07yDt1x9wclms4rRHbCj5VI9EYFAv3V6N9mCIOtg7p0rt06bby-hwrafRP-b9T8hmcgnuTefBuDDqtW1d9cqDpdMRYCLCllIlDNVwNLn-s_7ywEEhpODj507OX=w869-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNVg3nIHDBjAiyibsDhSSodRCg3fC8ulLbCTTfo-6d_pgG5MYGsbY6QVwccMb0Jx-hbC59JeNy93WsXpOX_jkrL3oIQtepCsuKkmTobss485x02nCAQdxTnXByuo0Kr2bQsD7q8YjI2XU5lg4zT-Lj2=w873-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPHKCrkWcegGKl9ZhdwHKrexHneHk0LQ242sLL4A1ayATDqeyskjsDn_h1Tz4AaQ3Crynh9q1rDmhlQELFiSXQcGzmcOK2kAz6Jz6aCaFceOvYdDD0fgAgBP4OMc0wd5tbVFqs3BCnniLA1N-WnaVZC=w871-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNWjuSj_wEJ3xakRIT34E_1fK0rcc_Q74YTXIEZaho7sQOtQAZd8N7-H8-b64n_3G3k_Aj8V10hS342Wsv8uUnG_r3Q1Mi105Vq2mG3-Rdy0F8qgDTx-Se3h-c9wrK6lV3bDReHXjWKO8HdCqM3QyZ0=w869-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNo9xjoacS4jT39Ci6vMSOihrR9X6Bbn8e1hsmBREp0goX_V7N1h4zBEl2ivbHy4Lj6PuUeJwJyIG-LFkxqcpMafHhbaBv7p6OwQ4oGqNXmdMUnSpL8eQ82xhVZcBUpcF-NZ5ZZOtCnAx3lHP073-r9=w869-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczO0jZfzs3b8ltHWOwUaegD_QTLJAMhA2fZQDeL8Z0oAL-RZnextMG8gqGXEKRrPQHSWUhAwufhJJ4XJMQjm1LFrYPxIxEQiev3CqwYBu_4brbzhmAkz5U57vC0Wr7ktNbqj4KD8JBxwSjpAH0PsDvKk=w866-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMic2VLvrPW5962W9z9K9EfTniEIp68kxaz0QeNJ8z7iMGvYPR-SOwbno01x7ouJBYB5yN-48Ts-ox9w7dxu3_C7QfKjA-ifIUg_JkG0TC-7YNJX9_O3bleTTq53qjB0Lus6tANkgervxzzmDe0fA8b=w871-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPRfkKggPWo3iYckm9zTOicU-bY6r_iVFxwcThB8OfudDwx_bzEZok6KNVriHt_e1XCY_DwtCuJE0BeL78_Q0TqzwkFv6jlrU2M464NZ7fILK4XuiAwmVy6cCGPTdm7mBoxGMVYCyUlx6ZTcJ5FWj0C=w879-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/620

## [v.3.25.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512240-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng Ràng buộc kiểm tra thông tin và cập nhật CCCD khi lập phiếu nghỉ ốm theo mô tả [BHXH/Giai-nghi-om.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Giai-nghi-om.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNF7dGKMliNv0L0o5rj6dynhe8HlTGbMUCv6UEsY7AeqoFwQOIGbI0pnRws3qpk_ldfVy-qkiMMUFYgMY90DJaDoJrHoIdJCjeGWLgHtbg5pKtERhicm5tuH_f-JR6lh8zYjvI6wnefwuQp4-m7PtoB=w832-h831-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNqQt-QgZjdasY5ztq0l47gliG2RdK8v9mCImnRCblBJQsMGV_abhIQnV5XFJHIbCoPJluxRie2vByw4RrugFd2-RSM9ThqcQCu2mGzdNDhdymXVPlWB03CsfheIpJPyU0lww420XX20XJuqQVFTSzD=w832-h831-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN09TvfC6CRiWf8Y5DUtTJYfEocfP6Ygb6NTGmIfjSQl-iQgtvi_jX3jlKD7LeADoqMBcq8DVZQrz0T_Xiux171dvaggWdiFdGNklQx9RFLrhkSnvg3lxD_PzpVZ7ZZLeCAYL7ky2vIH2mceDgWhN_A=w832-h831-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNjYCFIuv37yScMpZfi7YNuzFQ93HjMunf49GuCXM8lcfwLFfZQsmimbB-r6PG2brgBge6TWB3VFeoutXP6qpdMX5_2Nky_ylxHSG11NQRvIPBs2FnVECITS-YaqrG0mv8s-wRmNaWqyOhyEvvaiYYm=w1571-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/619

## [v.3.25.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512180-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Phiếu nghỉ ốm => Bỏ mặc định giá trị của mẫu số.
![](https://lh3.googleusercontent.com/pw/AP1GczMflF5q8mEvIqSZO3JTso-LpJlOKTMK5V2Zn3Hdzg-JaDSRMvCz8hrDQejWlMT5rQZSkm75LHkZBDaMdx2OwvJ9JQnRITQ5WdD1cV34emcdUwnyVZcRHaXQRUpISuTeQBG5ICPBnnodz5T3U9ifEnuo=w832-h831-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/603

## [v.3.25.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512170-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung ghi nhận Mẫu số theo mô tả [BHXH/Cong-van-3220-BHXH-CNTT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Cong-van-3220-BHXH-CNTT.md) khi lập phiếu nghỉ ốm.
![](https://lh3.googleusercontent.com/pw/AP1GczPBbGEj7HWz-7IGM2hy3apjfFYYpLX3WzgwkFjdL34mzjLbByQstJu3uymS80aK3pQqYWkzzdxZWKXcJnzBahwSUFrZJj2NcCicafdTIKMrJ-2klIISDi-QjNqZll4MtBxPPC_Vtvx9DWlLBimg9sFP=w832-h831-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMs6IAUe2X-G9lyiv5CzNPWlqSivJtEJ4n_k6Bzicm7vBrs9YOiCCp9m8xpeQng8RGEytpQqjwpw6J5lFatD_MibbvRiCWaKpdaZpgQnUOZORuhj1nQIRjtElDvPajd6wGEsaaRkrb4FtBXck1fiDcf=w1528-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/603

## [v.3.25.1211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung tham số hệ thống cảnh báo hoặc chặn bệnh nhân có BANT ngày đăng ký KCB #591
- 🐛: Fix - Chưa bắt theo tác vụ thứ 2 (chuỗi cấu hình sau dấu ';' )
![](https://i.vgy.me/EOwKUI.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/591

## [v.3.25.1209.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512091-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Chỉnh thời gian token (phiên làm việc giá trị 10 phút, tự động lấy lại token mới khi hết hạn).*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-14h09p11.227.png) ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-13h45p09.655.png)
- ✨: ***Thêm chi tiết cảnh báo từ cổng giám định nếu thực hiện kiểm tra thông tuyến không được.*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-14h06p04.834.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549#issuecomment-20300

## [v.3.25.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512090-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Chỉnh thời gian token (phiên làm việc giá trị 10 phút, tự động lấy lại token mới khi hết hạn).*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-14h09p11.227.png) ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-13h45p09.655.png)
- ✨: ***Thêm chi tiết cảnh báo từ cổng giám định nếu thực hiện kiểm tra thông tuyến không được.*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-14h06p04.834.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549#issuecomment-20300

## [v.3.25.1208.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512084-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512084-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512084-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung tham số hệ thống cảnh báo hoặc chặn bệnh nhân có BANT ngày đăng ký KCB #591
![](https://i.vgy.me/8gzAO1.png)
![](https://i.vgy.me/JLMaul.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-DH.UpModuleToDrive-2025-12-08-15h24p05.958.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/591

## [v.3.25.1208.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512083-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512083-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512083-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung tham số hệ thống cảnh báo hoặc chặn bệnh nhân có BANT ngày đăng ký KCB #591
![](https://i.vgy.me/O5CcOl.png)
![](https://i.vgy.me/TpmX7x.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-DH.UpModuleToDrive-2025-12-08-15h24p05.958.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/591

## [v.3.25.1208.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512082-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512082-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512082-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Cập nhật chức năng lấy thêm thông tin lịch sử KCB theo công văn mới trường hợp cổng không trả về, theo tài liệu: api/egw/Lskcb2025.*** 
- ✨:  ***Xử lý gom chung logic kiểm tra thẻ giữa các phân hệ và Ordinal (theo tham số: kios.taikhoanthongtuyen)***
- ✨:  ***Cải tiến kiểm thông tuyến, lưu phiên làm việc 50 phút để sử dụng cho lần sau, trên cùng phân hệ.***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-explorer-2025-12-08-13h19p29.752.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-explorer-2025-12-08-11h41p42.454.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549

## [v.3.25.1208.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512081-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Cập nhật chức năng lấy thêm thông tin lịch sử KCB theo công văn mới trường hợp cổng không trả về, theo tài liệu: api/egw/Lskcb2025.*** 
- ✨:  ***Xử lý gom chung logic kiểm tra thẻ giữa các phân hệ và Ordinal (theo tham số: kios.taikhoanthongtuyen)***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-explorer-2025-12-08-13h19p29.752.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549

## [v.3.25.1208.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512080-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Cập nhật chức năng lấy thêm thông tin lịch sử KCB theo công văn mới trường hợp cổng không trả về, theo tài liệu: api/egw/Lskcb2025.*** 
- ✨:  ***Xử lý gom chung logic kiểm tra thẻ giữa các phân hệ và Ordinal (theo tham số: kios.taikhoanthongtuyen)***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-explorer-2025-12-08-11h41p42.454.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549

## [v.3.25.1202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32512020-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Đăng ký KSK HD chưa hiển thị nút Chỉ định CLS tự do.
![](https://i.vgy.me/miwK4C.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/651

## [v.3.25.1128.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511281-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register, Prescription: Load thông tin bệnh nhân theo CCCD khi nhận bệnh
- ✨: Yêu cầu bổ sung thêm, khi nhập số CCCD cũng sẽ load lại thông tin bệnh nhân (nếu có) tương tự như quét mã bệnh nhân.
![](https://i.vgy.me/KriLUT.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/582

## [v.3.25.1128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register, Prescription: Load thông tin bệnh nhân theo CCCD khi nhận bệnh
- ✨: Yêu cầu bổ sung thêm, khi nhập số CCCD cũng sẽ load lại thông tin bệnh nhân (nếu có) tương tự như quét mã bệnh nhân.
![](https://i.vgy.me/KriLUT.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/582

## [v.3.25.1124.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi khi tiếp nhận bệnh, nhấn F2 để lấy thông tin thông tuyến hiển thị sai loại giấy tờ.
![](https://lh3.googleusercontent.com/pw/AP1GczPBsHDxqwxtG21moN4gTG5fhtM81EmxLoLB2nemoHSOEESgxlPjDucOK88bthdFBdrIzoiEgoD3Q-ttHLAIOGUj2mNVplmQaDvci_7tS-FitCOO8TZgTVIEkEvyUO-LPjZ0UqkSTcjUKeIa7G28yI7z=w1819-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/630

## [v.3.25.1121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi trường hợp đăng ký tại kioks -> nếu họ tên bệnh nhân đang trống thì cho chỉnh sửa
![](https://i.vgy.me/1fHRxC.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/628

## [v.3.25.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Bệnh nhân đăng ký tại Kiot khi vào Register đăng ký báo lỗi (BV Ô Môn)
![](https://i.vgy.me/Hyp1Mr.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/628

## [v.3.25.1118.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511181-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register chức năng đăng ký tái khám bant cho chọn khoa - phòng tái khám (BV ĐKTP CT)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/567

- 📕: Điều chỉnh lại cách chọn phòng khám khi đăng ký BANT

![](https://files.catbox.moe/23bocp.png)

## [v.3.25.1118.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511180-NasDHSolutions.json)</sup></sup></sub>
Yêu cầu - Register chức năng đăng ký tái khám bant cho chọn khoa - phòng tái khám (BV ĐKTP CT)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/567

![](https://files.catbox.moe/idlzog.png)

## [v.3.25.1117.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register, Prescription chức năng đăng ký khám chữa bệnh báo lỗi (BV Cái Răng)
![](https://i.vgy.me/6GBalG.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/622

## [v.3.25.1113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin bệnh nhân ngoại trú không load được thông tin bệnh nhân (BV Ô Môn ) #542(tt)
![](https://i.vgy.me/DOGHQo.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/619

## [v.3.25.1112.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511124-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511124-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511124-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Khi refresh lại thì không cập nhật lại thông tin viết tắt
![](https://i.vgy.me/oABY8w.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/548

## [v.3.25.1112.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511123-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511123-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511123-NasDHSolutions.json)</sup></sup></sub>

- ✨: Tại form tiếp nhận: Nếu `dmbenhnhan.cmnd` người dùng để trống thì mặc định để `loai_giayto = 0`.
![](https://lh3.googleusercontent.com/pw/AP1GczOasJTa4TmmUImHI5fyJxh3cm4IokH9IcmXMkkpr3k6iVAYYorLYmd8e5BzLXVeeIxpoEq0bJYS8-HphcfWG2-Z34iAMBNzAsnYF6xH616Zxh9vmsmHfTsBD6-ZQg6CT01GpOsJpituzZEjIfzgx6iH=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPj6cGDn-KZNsZBT2jeCpD1s6xIrkKXAHOqfsaKkxboEN4oOkv0zHa7J64exZMGEQ7Wkppn6giNIUMvFGu3Ih3AsqKhQB-2X_6Sc8onMalkcaEKD-C5laRrQF7_ctUtCNEBPhyoNd8Afv8lK_liSqPV=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/522
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/552

## [v.3.25.1112.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511122-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511122-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511122-NasDHSolutions.json)</sup></sup></sub>

- ✨: Tại form tiếp nhận: Nếu `dmbenhnhan.cmnd` người dùng để trống thì mặc định để `loai_giayto = 0`.
![](https://lh3.googleusercontent.com/pw/AP1GczOasJTa4TmmUImHI5fyJxh3cm4IokH9IcmXMkkpr3k6iVAYYorLYmd8e5BzLXVeeIxpoEq0bJYS8-HphcfWG2-Z34iAMBNzAsnYF6xH616Zxh9vmsmHfTsBD6-ZQg6CT01GpOsJpituzZEjIfzgx6iH=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/522
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/552

## [v.3.25.1112.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511121-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Chưa load được tên bệnh viện đăng ký ban đầu đối với các ca bắt số thứ tự từ kios
- 🐛: Khi refresh lại thì mất thông tin địa chỉ 2 cấp viết tắt, số CCCD, ngày cấp
![](https://i.vgy.me/dY1mcx.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/548

## [v.3.25.1112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register bổ sung chức năng cảnh báo khi đăng ký tái khám BANT (BV Thốt Nốt)
![](https://i.vgy.me/nSjUwI.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/563

## [v.3.25.1110.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511101-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: BV Da Liễu bổ sung thêm thông tin khi quét CCCD tại KIOS lấy số thứ tự lại quầy tiếp nhận 
- 🐛: Fix lỗi không lấy được ngày cấp cccd đối với trường hợp bệnh nhân đã từng khám tại bệnh viện - bắt số thứ tự tại kios
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/548

## [v.3.25.1110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: BV Da Liễu bổ sung thêm thông tin khi quét CCCD tại KIOS lấy số thứ tự lại quầy tiếp nhận 
- 🐛: Fix lỗi không lấy được ngày cấp cccd đối với trường hợp bệnh nhân bắt số thứ tự tại kios
![](https://i.vgy.me/E0ZFBh.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/548

## [v.3.25.1109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511090-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - Đăng ký nhận bệnh tìm kiếm tên địa phương - chọn tên đia phương có trùng tên viết tắt thì lỗi khi Chọn - LOI - dh-issue- #455
- 🐛:  ***Chỉnh lỗi khi chọn Xã, lại thể hiện sai thông tin.*** 
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/09/DESKTOP-2FLMTI6-explorer-2025-11-09-16h39p42.227.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/09/DESKTOP-2FLMTI6-explorer-2025-11-09-16h35p08.076.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/455

## [v.3.25.1108.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511081-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Register chỉ định CLS tự do - sử dụng phím tắt ALT+L không lưu được các giá trị trên lưới. - LOI - dh-issue- #613
- 🐛:  ***Cập nhật lỗi khi sử dụng phím tắt không lưu được các trạng thái trên lưới cận lâm sàng.***
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/08/DESKTOP-2FLMTI6-explorer-2025-11-08-10h41p06.160.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/08/DESKTOP-2FLMTI6-%pn-2025-11-08-10h38p09.699.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/613

## [v.3.25.1108.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ xuất loại giấy tờ theo mô tả [THONG-TIN-BENH-NHAN/Xuat-Excel-Tom-tat-ho-so-benh-an.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Xuat-Excel-Tom-tat-ho-so-benh-an.md).

![](https://lh3.googleusercontent.com/pw/AP1GczMKfrawPDMA-_xVXd43_jgaEyplmlspa1aR_rrRbqX3coVrBXafDrs4PsUOjAxnv_7c0hoONxWuy1gBRVd3oeAo-7zNBOys3nFwDxbK1V2G-dkZo51b3MjGdXypuyuzf1iUi8TZULqmeINCREq1-5wv=w1311-h220-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMGuP0ZFtbfBGNzFkakIY9ZbPG6oASHOHsm0C0WvjKdr_vjWjcApgSCha_wtDAT2-S8ONnoqLM8m3VXrMZ1AEMjvv9HiDGB9fbr4vDyynlRN2fIyccexcYMkTc2Dyfbo17y3oEQScp-gp1yBQWDc1Lw=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/552
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/522

## [v.3.25.1107.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511074-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511074-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511074-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ cảnh báo loại giấy tờ theo mô tả [THONG-TIN-BENH-NHAN/Xuat-Excel-Tom-tat-ho-so-benh-an.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Xuat-Excel-Tom-tat-ho-so-benh-an.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPhY3Zw2V8AxaP5bPZTqHMB6BY4ZfP42-faGdC8sPZmsCKcCJ3pVa5B2Jczl0xV_9hipf8ztxyvt7haQdW7_hhSoqz6tiHNgcis1aNlLZbGzc67Gl8VbPICJjCyat9W90F6ieM8IsSx-xT9nzbOOQZW=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNyAEQfBjGbPKTogNpoo_S2kUOHi08ugB5RHQ656D6o_QW2BjXa2pu296UG-XH3fkaebW91kItMJ0Oc7hdEHd-hkDdU7b9RxW12aCwELBGUGlhAdZzOsX3VFBxSjE02y_BjCkd5kIj7MDMfQR2izz8i=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOpCSoo48Jl2K9UeBBlLExRE9kDxGgWCpXzEYp7pahkHoeCNsNCSAhahfk8lbTs2yayU_doMOal-fKUrfenjN7NJeK2NfVReWJcRt1V3lpmVdi_Y_9VsS7cDXpUcPvf5FEZRm32LpiJGVyG-7G7fMcX=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMTrWMTCqxfhSct1k_EO6Ex-zcd0MF2TnMzFFYA1OOquk1wOw7S7rRwAZDCAXj3nBdcmeng6_I3GG33ouIuSuf84CY_3ygyJGzDpz6Ll__qozrO8UmlnffXzxhx8H5GHEjipkhFojksJxgba4aj_X-g=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/552

## [v.3.25.1107.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511073-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511073-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511073-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ cảnh báo loại giấy tờ theo mô tả [THONG-TIN-BENH-NHAN/Xuat-Excel-Tom-tat-ho-so-benh-an.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Xuat-Excel-Tom-tat-ho-so-benh-an.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPhY3Zw2V8AxaP5bPZTqHMB6BY4ZfP42-faGdC8sPZmsCKcCJ3pVa5B2Jczl0xV_9hipf8ztxyvt7haQdW7_hhSoqz6tiHNgcis1aNlLZbGzc67Gl8VbPICJjCyat9W90F6ieM8IsSx-xT9nzbOOQZW=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNyAEQfBjGbPKTogNpoo_S2kUOHi08ugB5RHQ656D6o_QW2BjXa2pu296UG-XH3fkaebW91kItMJ0Oc7hdEHd-hkDdU7b9RxW12aCwELBGUGlhAdZzOsX3VFBxSjE02y_BjCkd5kIj7MDMfQR2izz8i=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOpCSoo48Jl2K9UeBBlLExRE9kDxGgWCpXzEYp7pahkHoeCNsNCSAhahfk8lbTs2yayU_doMOal-fKUrfenjN7NJeK2NfVReWJcRt1V3lpmVdi_Y_9VsS7cDXpUcPvf5FEZRm32LpiJGVyG-7G7fMcX=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMTrWMTCqxfhSct1k_EO6Ex-zcd0MF2TnMzFFYA1OOquk1wOw7S7rRwAZDCAXj3nBdcmeng6_I3GG33ouIuSuf84CY_3ygyJGzDpz6Ll__qozrO8UmlnffXzxhx8H5GHEjipkhFojksJxgba4aj_X-g=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/552

## [v.3.25.1107.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511072-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511072-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511072-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: BV Da Liễu bổ sung thêm thông tin khi quét CCCD tại KIOS lấy số thứ tự lại quầy tiếp nhận 
![](https://i.vgy.me/CZBiWU.png);
![](https://i.vgy.me/iZaNUc.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/548

## [v.3.25.1107.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511071-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin ngoại trú và BANT
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/542
- 📕: Cập nhật thư viện chỉnh thông tin bệnh nhân ngoại trú.

![](https://files.catbox.moe/2tn8u0.png)

## [v.3.25.1107.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register, Spaeker: Bổ sung tùy chọn nhập số quầy
![](https://i.vgy.me/zKg0j0.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/545

## [v.3.25.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32511040-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi `MA_DOITUONG_KCB = 1.3`: psdangky.trangthaichuyentuyen=2 -> mã 1.3 nhưng phần mềm xuất mã khác.
![](https://lh3.googleusercontent.com/pw/AP1GczM-wVtPzqsiA6dPz1NmR36ddrJr9UJbrfWGZC6o8mWKNG29FORdmpaNfmJ2mXf62kn5kU1QTyUlBzwolkGdOaRxZLGJ3h9TwF8Nx48G-kEOSWzddSKUT988HLbd_lHdE1Olz4wNOexV8Umm-O7HFFYo=w909-h319-s-no-gm?authuser=0)

- 🐛: Cập nhật Mô tả: [XML130/QD4570/ma_doituong_kcb_qd3276.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md). Chi tiết tại tại sheet `[MA_DOITUONG_KCB_3276]` của [Google Sheet: MA_DOITUONG_KCB_3276](https://docs.google.com/spreadsheets/d/1BJ-fbwLxY8W1kzgqmW-xd6CwgVw1g28TUTcZxblSans/edit?pli=1&gid=1845462824#gid=1845462824). Gồm:
1. Tại `MA_DOITUONG_KCB = 1.18`: Thêm điều kiện của ngoại trú `&& system.tuyenbv = 3`
![](https://lh3.googleusercontent.com/pw/AP1GczNvX7qZxsC5btnpJNggc1WqF9pTulC15OANKj0lSJm-GV2lqvzxJaqncr9sTphOM38iNKKOZ83N7cqfVCGEHaKklggV-vh6zPCtRg7MIn3UoB65Byl7k7dkHBBOZ3dYpswo5rzHIGMq6q38LNQq8xoj=w1239-h210-s-no-gm?authuser=0)
2. Tại `MA_DOITUONG_KCB = 3.2`: Điều chỉnh điều kiện của nội trú `system.tuyenbv = 3`
![](https://lh3.googleusercontent.com/pw/AP1GczM00wHVkCVMbD3l3d05KKfvXfI3EyqWMbIGgWIrclUEZ9qaKxi-WN_xU9KpLFEAj81GRUTgm0asyBHq3EFWQsn0ezb-xQ7vUT4I5TlQ0e4TpJZRL6nzGMbWT1YJYOcHKeEMaAoNyCoIMX7p-99h5ziO=w1299-h127-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/537

## [v.3.25.1026.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register Chưa ký số được phiếu chỉ định cận lâm sàng tự do - LOI - dh-issue- #592
- 🐛: ***Bổ sung chức năng ký số trên chức năng chỉ định CLS tự do.*** ![](https://i.vgy.me/Nn5TbQ.png)
- ✨: ***Cải tiến toàn bộ chức năng in tự thiết kê trên chức năng chỉ định CLS tự do***
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/592#issuecomment-17695

## [v.3.25.1024.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510241-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ chức năng cấp thẻ tạm theo địa phương 2 cấp BV Thạnh trị #525

- Cập nhật: Register

![](https://i.vgy.me/BjIona.png)
![](https://i.vgy.me/fynL5q.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/525

## [v.3.25.1024.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510240-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Cập nhật chức năng xuất excel mẫu 07 gửi cổng BHXH báo cáo phiếu nghĩ ốm (BV Thạnh Trị) - YEUCAU - dh-issue- #533
- ✨:  ***Chỉnh lỗi sai thứ tự `loai_giayto` và `so_cccd`, áp dụng đối với phiếu nghỉ ốm và dưỡng thai*** ![](https://i.vgy.me/FWSn9D.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-24-08h07p51.743.png)
- ✨: ***Mặc định xuất Excel bằng `xlsx` trên phiếu nghỉ ốm***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/533

## [v.3.25.1023.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510230-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Cập nhật chức năng xuất excel mẫu 07 gửi cổng BHXH báo cáo phiếu nghĩ ốm (BV Thạnh Trị) - YEUCAU - dh-issue- #533
- ✨:  ***Chỉnh lỗi sai thứ tự `loai_giayto` và `so_cccd`.*** ![](https://i.vgy.me/FWSn9D.png)
- ✨: ***Mặc định xuất Excel bằng `xlsx`***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/533

## [v.3.25.1021.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510210-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Register: Hiển thị danh sách địa phương 2 cấp tại mục Đăng ký KSK HĐ - YEUCAU - dh-issue- #532
- ✨:  ***Thêm địa chỉ theo địa phương 2 cấp, theo tham số áp dụng.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-21-09h38p06.208.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-21-09h39p51.314.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/532#issuecomment-17335

## [v.3.25.1020.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510200-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - LOAI_GIAYTO tự động lọc theo điều kiện (Các mẫu xuất file gửi cổng: Giấy nghỉ ốm - Giấy nghỉ dưỡng thai, Giấy ra viện) - YEUCAU - dh-issue- #522
- ✨:  ***Chỉnh LOAI_GIAYTO theo và phân loại theo độ dài `cmnd`, nếu rỗng sẽ là 0.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-%25pn-2025-10-20-14h53p15.379.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-%25pn-2025-10-20-14h32p53.501.png)
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-20-14h47p19.121.png) 
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-20-14h52p04.450.png)
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-20-14h41p05.087.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/522

## [v.3.25.1016.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510160-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Mẫu số 06 Nghỉ dưỡng thai - Bổ sung trường dữ liệu xuất excel gửi cổng BH - YEUCAU - dh-issue- #506
- ✨:  YÊU CẦU - Mẫu số 07 Nghỉ ốm - Bổ sung trường dữ liệu xuất excel gửi cổng BH - YEUCAU - dh-issue- #504
- ✨:  ***Đổi tên trường TENBENHICD10 thành TENBENICD10.***
- ✨: Lấy chẩn đoán phụ vào TENBENICD10 (maicd giữ nguyên) ![](https://i.vgy.me/E1xKZ3.png) ![](https://i.vgy.me/F9YBoS.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/506
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/504

## [v.3.25.1015.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510154-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510154-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510154-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng kiểm tra hạn dùng thẻ BHYT (BV Thạnh Trị) #517
![](https://files.catbox.moe/by41m5.png)
![](https://files.catbox.moe/4vc2zu.png)
![](https://files.catbox.moe/ws32ah.png)
![](https://files.catbox.moe/ca5cg8.png)
https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-tham-so-kiem-tra-han-dung-the.md
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/517

## [v.3.25.1015.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510153-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510153-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510153-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng kiểm tra hạn dùng thẻ BHYT (BV Thạnh Trị)
![](https://files.catbox.moe/hgjtkh.png)
![](https://files.catbox.moe/xjnnhg.png)
![](https://files.catbox.moe/f0vikm.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/517

## [v.3.25.1015.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510152-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng kiểm tra hạn dùng thẻ BHYT (BV Thạnh Trị)
![](https://files.catbox.moe/hgjtkh.png)
![](https://files.catbox.moe/xjnnhg.png)
![](https://files.catbox.moe/f0vikm.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/517

## [v.3.25.1015.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xử lý bỏ cảnh báo mã thẻ đã tồn tại. #514
![](https://files.catbox.moe/ivutdk.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/514

## [v.3.25.1015.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510150-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Mẫu số 07 Nghỉ ốm - Bổ sung trường dữ liệu xuất excel gửi cổng BH - YEUCAU - dh-issue- #504
- ✨:  ***Chỉnh lỗi lấy ICD theo thông tin khám bệnh (chưa in phiếu 01 vẫn có, chỉnh lỗi manv trong phiếu nghỉ ốm khác với manv thực hiện khám bệnh).*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-15-09h43p02.272.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/504#issuecomment-16849

## [v.3.25.1014.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510141-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Mẫu số 07 Nghỉ ốm - Bổ sung trường dữ liệu xuất excel gửi cổng BH - YEUCAU - dh-issue- #504
- ✨:  ***Chỉnh lỗi lấy ICD theo thông tin khám bệnh (chưa in phiếu 01 vẫn có).*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-14-19h23p50.808.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/504#issuecomment-16849

## [v.3.25.1014.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510140-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Chức năng đăng ký bệnh nhân không lưu được phường xã (BV Thạnh Trị) - LOI - dh-issue- #568
- 🐛:  ***Xử lý chọn Địa chỉ đầu tiên nếu người dùng không chọn chính xác địa chỉ (chỉ gõ chữ viết tắt, rồi Enter hoặc Tab).*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-Zalo-2025-10-14-09h22p50.460.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/568

## [v.3.25.1013.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510130-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Chức năng đăng ký bệnh nhân không lưu được phường xã (BV Thạnh Trị) - LOI - dh-issue- #568
- 🐛:  ***Chỉnh lỗi khi rời khỏi ô Viết tắt, không lấy được địa chỉ, mã xã.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-13-18h49p46.789.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/568

## [v.3.25.1011.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510110-NasDHSolutions.json)</sup></sup></sub>
- ✨: 🛣️SMS báo tái khám (VNPT): Bổ sung chức năng theo private code (https://discord.com/channels/1413367974555025512/1423289077553299598)

## [v.3.25.1010.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510102-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510102-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510102-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Chức năng đăng ký bệnh nhân không lưu được phường xã (BV Thạnh Trị) - LOI - dh-issue- #568
- 🐛:  ***Kiểm tra Phường xã rỗng khi lưu.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-10-14h07p24.913.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/568

## [v.3.25.1010.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510101-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Chức năng đăng ký bệnh nhân không lưu được phường xã (BV Thạnh Trị) - LOI - dh-issue- #568
- 🐛:  ***Kiểm tra Phường xã rỗng khi lưu.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-10-14h07p24.913.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/568

## [v.3.25.1010.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510100-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Register: BV Ô Môn: Đăng ký tái khám BANT không lấy được ngày 5 năm - LOI - dh-issue- #541
- 🐛:  ***Ghi nhận thêm giá trị của `ngay5nam` khi đăng ký BANT.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-10-13h35p32.487.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/541

## [v.3.25.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510080-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Mẫu số 07 Nghỉ ốm - Bổ sung trường dữ liệu xuất excel gửi cổng BH - YEUCAU - dh-issue- #504
- ✨:  ***Bổ sung các trường dữ liệu theo Yêu cầu, LOAI_GIAYTO=1 (lấy theo thông tin loại giấy báo tử).***![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-08-10h31p22.539.png)![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-08-10h31p28.646.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/504

## [v.3.25.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32510070-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung chức năng kiểm tra bệnh nhân thiếu mã phường xã khi đăng ký tái khám bant (BV Thạnh Trị) - YEUCAU - dh-issue- #501
- ✨:  ***Bổ sung chức năng kiểm tra địa chỉ trước khi đăng ký tái khám BANT.***  ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-07-11h21p21.262.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/501

## [v.3.25.0925.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32509250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32509250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32509250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register In phiếu chỉ định cận lâm sàng tự do có sử dụng chữ ký số Bác sĩ báo lỗi #533
![](https://i.vgy.me/lQGNyO.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/533

## [v.3.25.0923.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32509230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32509230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32509230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Không in được phiếu nghỉ dưỡng thai #511
	- Cập nhật:
	![](https://i.vgy.me/t31Ijh.png)
	![](https://i.vgy.me/Xn8bGG.png)
	![](https://i.vgy.me/o4MiPN.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/511

## [v.3.25.0922.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32509220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32509220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32509220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - PK Đông Tây: Nhận bệnh không lấy được thông tin bệnh nhân cũ và không cảnh báo bệnh nhân chưa ký phiếu thanh toán
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/520

![](https://i.vgy.me/EZy74p.gif)

## [v.3.25.0904.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32509040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32509040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32509040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Không cập nhật lại chỉ số sinh hiệu
![](https://i.vgy.me/UnUPYO.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/501

## [v.3.25.0829.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508290-NasDHSolutions.json)</sup></sup></sub>
- ✨: LỖI - Đăng ký nhận bệnh tìm kiếm tên địa phương, chọn tên đia phương có trùng tên viết tắt thì lỗi khi Chọn
![](https://i.vgy.me/rSfExH.gif)
- 🐛: https://i.dh-his.com/hdhiswork/LOI/issues/455

## [v.3.25.0820.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508201-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Công khám hiệu chỉnh thông tin bệnh án ngoại trú thanh toán ngày (BV Ô Môn)
- 🐛: Khi hiệu chỉnh chọn công khám thu phí CO19 không thanh BHYT -> Phần mềm ghi nhận được thanh bhyt
![](https://i.vgy.me/SDoNFx.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/439

## [v.3.25.0820.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Công khám hiệu chỉnh thông tin bệnh án ngoại trú thanh toán ngày (BV Ô Môn) 
- 🐛: Lỗi - Hiệu chỉnh thông tin chọn lại công khám Register lưu báo lỗ
![](https://i.vgy.me/uWApxr.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/439

## [v.3.25.0819.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508192-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508192-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508192-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Công khám hiệu chỉnh thông tin bệnh án ngoại trú thanh toán ngày (BV Ô Môn)
![](https://i.vgy.me/jYdsKt.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/439

## [v.3.25.0819.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508191-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Bổ sung chức năng điều chỉnh địa chỉ đối với form tái khám BANT
![](https://i.vgy.me/UnWbAU.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/406

## [v.3.25.0819.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: Bổ sung chức năng điều chỉnh địa chỉ đối với form tái khám BANT
![](https://i.vgy.me/UnWbAU.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/406

## [v.3.25.0808.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508082-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508082-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508082-NasDHSolutions.json)</sup></sup></sub>
- 🐛: YÊU CẦU - Tham số dmdiaphuong = 1 Chặn địa chỉ 3 cấp khi đăng ký bằng mã BN cũ
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/401

## [v.3.25.0808.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508081-NasDHSolutions.json)</sup></sup></sub>
- 🐛: YÊU CẦU - Tham số dmdiaphuong = 1 Chặn địa chỉ 3 cấp khi đăng ký bằng mã BN cũ
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/401

## [v.3.25.0808.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: YÊU CẦU - Tham số dmdiaphuong = 1 Chặn địa chỉ 3 cấp khi đăng ký bằng mã BN cũ
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/401

## [v.3.25.0806.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32508060-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Phụ Sản: Báo cáo lượt đăng ký theo địa phương không thống kê được số liệu - LOI - dh-issue- #425
- 🐛:  ***Chỉnh lỗi lấy danh sách chi tiết theo số lượng theo danh mục địa phương 2 cấp.*** ![](https://live.staticflickr.com/65535/54702059257_a30f48946f_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/425

## [v.3.25.0731.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507310-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Phụ Sản: Báo cáo lượt đăng ký theo địa phương không thống kê được số liệu - LOI - dh-issue- #425
- 🐛:  ***Xử lý lấy thông tin báo cáo theo danh mục địa phương 4750.*** ![](https://live.staticflickr.com/65535/54690443524_ddfcc23af4_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/425

## [v.3.25.0724.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507241-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register Chức năng đăng ký khám chữa bệnh (BV Ung Bướu)
- 🐛: Trường hợp 2 máy tính sử dụng module Register cùng lúc lick chọn chức năng ĐĂNG KÝ phần mềm hiển thị thông báo lỗi
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/407

## [v.3.25.0724.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật không cho tùy chỉnh Từ ngày trong Phiếu nghỉ ốm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/365

## [v.3.25.0721.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507210-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Register: Bổ sung thông tin khi tiếp nhận Đăng ký online. - YEUCAU - dh-issue- #316
- ✨:  ***Thêm thông tin số tiền và trạng thái thanh toán trên danh sách WEB.***![](https://staging-jubilee.flickr.com/65535/54668227226_1dbbbde014_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/316

## [v.3.25.0720.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507200-NasDHSolutions.json)</sup></sup></sub>
- ✨:Cập nhật không cho tùy chỉnh Từ ngày trong Phiếu nghỉ ốm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/365

## [v.3.25.0717.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507171-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Tim Mạch CT: Đề nghị phần mềm bổ sung tính năng Hỗ trợ KCB theo thông tư 01/2025
- 🐛: Phần mềm vẫn còn lỗi: Khi phần mềm hỏi bệnh nhân trái tuyến có giấy chuyển viện không lần 2 thì phần mềm thông báo Mã nơi cấp thẻ không phù hợp.
![](https://i.vgy.me/mDEaaU.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/122

## [v.3.25.0717.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ giấy nghỉ ốm theo thông tư 25/2025/TT-BYT (Fix lỗi thiếu ngày khám liên 2)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/347

## [v.3.25.0713.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507130-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Bổ sung Danh mục địa phương theo Công văn số 1027/CTK-CSCL (gọi tắt Danh mục theo CV 915/CTK-CSCL) - YEUCAU - dh-issue- #346
- ✨:  ***Cập nhật thêm danh mục địa phương 2 cấp theo mô tả [CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md).*** 
![](https://live.staticflickr.com/65535/54648168298_dc3fc712b5_b.jpg)![](https://live.staticflickr.com/65535/54648169428_cfb509811c_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/346

## [v.3.25.0712.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507121-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ giấy nghỉ ốm theo thông tư 25/2025/TT-BYT (Cập nhật DLL)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/347

## [v.3.25.0712.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ giấy nghỉ ốm theo thông tư 25/2025/TT-BYT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/347

## [v.3.25.0711.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507110-NasDHSolutions.json)</sup></sup></sub>

- ✨:  YÊU CẦU - Bổ sung Danh mục địa phương theo Công văn số 1027/CTK-CSCL (gọi tắt Danh mục theo CV 915/CTK-CSCL) - YEUCAU - dh-issue- #346
- ✨:  ***Cập nhật thêm danh mục địa phương 2 cấp theo mô tả [CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md).*** 
![](https://live.staticflickr.com/65535/54648168298_dc3fc712b5_b.jpg)![](https://live.staticflickr.com/65535/54648169428_cfb509811c_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/346

## [v.3.25.0704.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32507041-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Sau khi nhận bệnh 1 bệnh nhân cùng tuyến có chẩn đoán tuyến dưới hỗ trợ cấp chuyên môn thì các bệnh nhân sau không nhập chẩn đoán tuyến dưới vẫn nhận bệnh cùng tuyến (phải tắt form nhận bệnh mở lại)
- 🐛: Khi chỉnh thông tin đăng ký và xóa chẩn đoán tuyến dưới có hỗ trợ cấp chuyên môn rồi lưu lại thì phần mềm vẫn ghi nhận trạng thái cùng tuyến
- 🐛: Khi phần mềm hỏi bệnh nhân trái tuyến có giấy chuyển viện không lần 2 thì phần mềm thông báo Mã nơi cấp thẻ không phù hợp.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/122

## [v.3.25.0704.0]()
- 🐛: Sau khi nhận bệnh 1 bệnh nhân cùng tuyến có chẩn đoán tuyến dưới hỗ trợ cấp chuyên môn thì các bệnh nhân sau không nhập chẩn đoán tuyến dưới vẫn nhận bệnh cùng tuyến (phải tắt form nhận bệnh mở lại)
- 🐛: Khi chỉnh thông tin đăng ký và xóa chẩn đoán tuyến dưới có hỗ trợ cấp chuyên môn rồi lưu lại thì phần mềm vẫn ghi nhận trạng thái cùng tuyến
- 🐛: Khi phần mềm hỏi bệnh nhân trái tuyến có giấy chuyển viện không lần 2 thì phần mềm thông báo "Mã nơi cấp thẻ không phù hợp.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/122

## [v.3.25.0630.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506300-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - Mở mã bv 95006 để Đăng ký KCB xác thực CCCD gắn chip bằng thiết bị FPT-IDReader
![](https://i.vgy.me/ncCX1F.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/342

## [v.3.25.0624.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Bổ sung hàm xử lý hóa đơn điện tử VIETTEL
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/282
- 📕: Thay đổi truy vấn lấy thêm thông tin để kiểm tra bệnh nhân có phiếu thu theo tham số ngoaitru.phieuthu để cảnh báo người dùng

- Fix lỗi không thông báo cập nhật hoá đơn khi đã mở khoá thay thế
[BO_SUNG_CHINH_VA_THAY_THE_HDDT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/BO_SUNG_CHINH_VA_THAY_THE_HDDT.md)
![](https://live.staticflickr.com/65535/54610869684_30f8e1cb1f_b.jpg)

## [v.3.25.0623.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506231-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thay đổi màu đối với cls đã thực hiện (BV Tim Mạch CT)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/265

- Bổ sung màu cho Cận lâm sàng đã thực hiện, đã lập phiếu Phẩu thuật/Thủ thuật form Chỉ định CLS tự do
- Theo mô tả : [REGISTER_BO_SUNG_BANG_MAU_CHI_DINH_CLS_TU_DO](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHAMBENH/REGISTER_BO_SUNG_BANG_MAU_CHI_DINH_CLS_TU_DO.md)
![](https://live.staticflickr.com/65535/54608406336_e14d449bec_b.jpg)
![](https://live.staticflickr.com/65535/54608419246_2f292db09a_b.jpg)

## [v.3.25.0623.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Khi đăng ký từ kiosHDBank thì không in số thứ tự tại quầy tiếp nhận nữa

## [v.3.25.0618.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Bổ sung hàm xử lý hóa đơn điện tử VIETTEL
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/282

- Cập nhật chức năng kiểm tra phiếu thu theo tham số ngoaitru.phieuthu, cập nhật lại trạng thái thuchi.hddt_thaythe cho các phiếu thu đã lập HDDT khi hoàn thành chỉnh thông tin bệnh nhân tại Form
- Ghi nhật ký thêm thông tin chỉnh thông tin khi bệnh nhân đã có phiếu thu.
- Theo mô tả [BO_SUNG_CHINH_VA_THAY_THE_HDDT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/BO_SUNG_CHINH_VA_THAY_THE_HDDT.md)
![](https://live.staticflickr.com/65535/54597836325_5e5083b489_b.jpg)
![](https://live.staticflickr.com/65535/54597240866_7948983461_b.jpg)

## [v.3.25.0617.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506171-NasDHSolutions.json)</sup></sup></sub>
- 🐛: fix lỗi bệnh nhân đăng ký khám từ KiosHDBANK không load được mã viết tắt

## [v.3.25.0617.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506170-NasDHSolutions.json)</sup></sup></sub>

- 🐛:Lỗi - Register: Cho phép bệnh nhân đang điều trị nội trú đăng ký khám chữa bệnh
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/266

## [v.3.25.0616.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Tim Mạch CT: Đề nghị phần mềm bổ sung tính năng Hỗ trợ KCB theo thông tư 01/2025
- ✨: Tại form đăng ký/Hiệu chỉnh thông tin bệnh nhân: Nếu các tham số `tuyenbv = 3`, `cap >= 2` và người dùng ghi nhận `psdangky.maicdtd` được xác định tại `dmicd.capchuyenmon = 1` (tham chiếu `psdangky.maicdtd = dmicd.maicd`) thì ghi nhận `psdangky.tuyen = 0` và `psdangky.tuyenxml = 0`
![](https://i.vgy.me/bXwYau.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/122

## [v.3.25.0613.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506133-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506133-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506133-NasDHSolutions.json)</sup></sup></sub>
﻿- ✨: Sổ khám bệnh (TT29) thể hiện cột triệu chứng đối với BANT tái khám.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/322

## [v.3.25.0613.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506132-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506132-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506132-NasDHSolutions.json)</sup></sup></sub>
- ✨: Sổ khám bệnh (TT29) thể hiện cột triệu chứng đối với BANT tái khám.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/322

## [v.3.25.0613.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506131-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hủy chuyển phòng bệnh nhân ngoại trú (BV Thanh Bình)
- 🐛: Thông báo và chặn trường hợp chỉnh sửa thông tin bệnh nhân tại form tiếp nhận khi đã chuyển phòng.
![](https://i.vgy.me/9l742X.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/342

## [v.3.25.0613.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Sổ khám bệnh (TT29) thể hiện cột triệu chứng đối với BANT tái khám.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/322

## [v.3.25.0606.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng đổi mã bệnh án ngoại trú thanh toán theo ngày (BV Thốt Nốt)
- 🐛: Chức năng đổi mã bệnh án ngoại trú theo ngày chưa cập nhật được thuốc.
![](https://i.vgy.me/AevAnv.png)
![](https://i.vgy.me/7VzMXM.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/346

## [v.3.25.0605.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32506050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng đổi mã bệnh án ngoại trú thanh toán theo ngày (BV Thốt Nốt)
![](https://img.upanh.tv/2025/06/05/HospitalRegister_wsA9v833bS.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/346

## [v.3.25.0529.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505290-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phiếu nghĩ dưỡng thai bị khuất nút đóng
![](https://i.ibb.co/m5cL80Zh/Hospital-Register-b-S9-Drbi-HML.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/316

## [v.3.25.0527.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505270-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: In phiếu chỉ định CLS báo lỗi khi tham số phieuycchuan = 0 hoặc 1
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/308

![](https://i.ibb.co/ccmgVpdB/Hospital-Register-Au-C3-APYjpz.png)

## [v.3.25.0526.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register, Prescription: Báo cáo tiền công khám không lấy được danh sách bệnh nhân
![](https://i.ibb.co/svYpxjPB/Hospital-Register-Gt-VH3-AUMWZ.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/316

## [v.3.25.0522.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Form nhận bệnh không lấy đúng chỉ số sinh hiệu Hb, FiO2
![](https://i.postimg.cc/xCnLFqWj/Hospital-Register-i-Feo7h-ZQt-U.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/313

## [v.3.25.0507.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505072-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505072-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505072-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Cho phép đăng ký KSK HĐ với mã đối tượng đã ngưng sử dụng
![](https://i.imgur.com/a8PtiWC.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/282

## [v.3.25.0507.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505071-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Cho phép đăng ký KSK HĐ với mã đối tượng đã ngưng sử dụng
![](https://i.imgur.com/a8PtiWC.gif)
- ☑: http://i.dh-his.com/hdhiswork/LOI/issues/282

## [v.3.25.0507.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505070-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Cho phép đăng ký KSK HĐ với mã đối tượng đã ngưng sử dụng
![](https://i.imgur.com/a8PtiWC.gif)
- ☑: http://i.dh-his.com/hdhiswork/LOI/issues/282

## [v.3.25.0506.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505061-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register & Prescription: Lỗi khi đăng ký bệnh nhân khám lao
![](https://i.imgur.com/oVjpZID.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/275

## [v.3.25.0506.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng phục vụ cho việc đăng ký online.
- ✨: Thể hiện thêm cột tên đối tương trên danh sách bệnh nhân đăng ký web
- ✨: Phân biệt bệnh nhân đăng ký online đã được tiếp nhận vào HIS thành công
- ✨: Phân biệt bệnh nhân đăng ký online để hỗ trợ thống kê báo cáo.
- ✨: Bổ sung para tendoituong trên phiếu stt vào phòng khám
![](https://i.imgur.com/9IOoNct.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/177

## [v.3.25.0505.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32505050-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - SẢN NHI TRÀ VINH - Đăng ký nhận bệnh BHYT có mã nơi ĐKBĐ 84001 thì mặc định Đúng Tuyến
- ✨: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Tiep-nhan-benh-dung-tuyen-BV-tuyen-tinh.md
- ✨: ![](https://i.imgur.com/jF3XNjp.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/107

## [v.3.25.0429.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504291-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Cho phép bệnh nhân đang điều trị nội trú đăng ký khám chữa bệnh
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/266

![](https://i.imgur.com/1mRPMFF.gif)

## [v.3.25.0429.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504290-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Cho phép bệnh nhân đang điều trị nội trú đăng ký khám chữa bệnh
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/266

![](https://i.imgur.com/1mRPMFF.gif)

## [v.3.25.0428.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Tích hợp chức năng ký số lên phiếu chỉ định cận lâm sàng, phiếu kết quả cận lâm sàng
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/66

![](https://i.imgur.com/0spYNwp.gif)

## [v.3.25.0425.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung tiêu chí khi xem lịch sử khám bệnh
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/169

![](https://i.imgur.com/nXJohiM.gif)

## [v.3.25.0422.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504220-NasDHSolutions.json)</sup></sup></sub>

- ✨:  TK - Triển khai 12 trạm xã Châu Thành - Đồng Tháp - TRIENKHAI - dh-issue- #12
- ✨:  ***Bổ sung key bản quyền theo danh sách.***
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/12

## [v.3.25.0417.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504171-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - PK Minh Quang: Lỗi khi lập phiếu nghỉ ốm số phiếu có 12 ký tự #246
	+ Cập nhật:
	![](https://i.imgur.com/XjMgLGa.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/246

## [v.3.25.0417.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Fix chức năng gọi bệnh nhân (BV Tim Mạch)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/238

## [v.3.25.0415.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504152-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sổ phẫu thuật/Sổ thủ thuật: sắp xếp theo ngày giờ phẫu thuật.
![](https://i.imgur.com/ZPcYrhY.png)
![](https://i.imgur.com/Saj1bM1.png)
![](https://i.imgur.com/FfwCp9l.png)
![](https://i.imgur.com/dy8LijF.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/172

## [v.3.25.0415.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuyển thiết kế thống kê bệnh nhân có dấu hiệu té ngã (BV Phụ Sản)

## [v.3.25.0415.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504150-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sổ phẫu thuật/Sổ thủ thuật: sắp xếp theo ngày giờ phẫu thuật.
![](https://i.imgur.com/j9QgkSp.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/172

## [v.3.25.0411.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504114-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504114-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504114-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Cấp trùng số thứ tự đăng ký danh sách bệnh nhân Web (BV YHCT CT)
![](https://i.imgur.com/Q4PYDTH.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/220

## [v.3.25.0411.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504113-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504113-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504113-NasDHSolutions.json)</sup></sup></sub>

- ✨: Điều chỉnh khi tiếp nhận bệnh và hiệu chỉnh thông tin bệnh nhân trong tỉnh đối với tham số `tuyenbv <= 2` và `mabvdk` có `tuyencmkt <= 2`.
![](https://i.imgur.com/bjOr1zv.png)
![](https://i.imgur.com/gkAmNlh.png)
![](https://i.imgur.com/iuBFLDw.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/146

## [v.3.25.0411.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504112-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504112-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504112-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Register mới khi đăng ký KCB bình thường lấy thông tin cũ thì không lấy được mã đối tượng
- 🐛: Register mới khi đăng ký KCB qua Web thì lấy sai nơi đăng ký KCB ban đầu nên không có thông báo bệnh nhân trái tuyến có giấy chuyển không
![](https://i.imgur.com/5ryrJmI.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/214

## [v.3.25.0411.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504111-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Tim Mạch CT: Register mới Đăng ký KCB qua Web không lấy được thông tin bệnh nhân cũ (đã có thông tin thẻ KCB tại BV)
- 🐛: Đăng ký bệnh nhân khám DV thu phí không có BHYT phần mềm vẫn thông báo bệnh nhân trái tuyến có giấy chuyển viện hay không -> tắt thông báo đó
       Bệnh nhân mới đăng ký khám BH lần đầu thông tin đăng ký Web không có nơi đăng ký KCB ban đầu thì BV yêu cầu tắt thông báo bệnh nhân trái tuyến có giấy chuyển viện không như ở phần mềm Register cũ
![](https://i.imgur.com/KkcmTjg.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/214

## [v.3.25.0411.0]()
- 🐛: Lỗi - BV Tim Mạch CT: Register mới Đăng ký KCB qua Web không lấy được thông tin bệnh nhân cũ (đã có thông tin thẻ KCB tại BV)
- 🐛: Đăng ký bệnh nhân khám DV thu phí không có BHYT phần mềm vẫn thông báo "bệnh nhân trái tuyến có giấy chuyển viện hay không" -> tắt thông báo đó
       Bệnh nhân mới đăng ký khám BH lần đầu thông tin đăng ký Web không có nơi đăng ký KCB ban đầu thì BV yêu cầu tắt thông báo "bệnh nhân trái tuyến có giấy chuyển viện không" như ở phần mềm Register cũ
![](https://i.imgur.com/KkcmTjg.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/214

## [v.3.25.0409.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Tim Mạch CT: Register mới Đăng ký KCB qua Web không lấy được thông tin bệnh nhân cũ (đã có thông tin thẻ KCB tại BV)
![](https://i.imgur.com/oVbkBRo.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/214

## [v.3.25.0407.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504070-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hiển thị kết quả `Phiếu XQ, Phiếu chụp CT` bổ sung `QRCode` từ `link viewer` ca chụp từ hệ thống PACS (Bệnh viện Tâm Phúc).
Phiếu X-Quang:
![](https://i.imgur.com/HryxIMU.png)

Phiếu Chụp CT:
![](https://i.imgur.com/21cOI3I.png)
![](https://i.imgur.com/CHwE19J.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/156

## [v.3.25.0406.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504060-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hiển thị kết quả `Phiếu XQ, Phiếu chụp CT` bổ sung `QRCode` từ `link viewer` ca chụp từ hệ thống PACS (Bệnh viện Tâm Phúc).
Phiếu X-Quang:
![](https://i.imgur.com/6DbvFE8.png)

Phiếu Chụp CT:
![](https://i.imgur.com/21cOI3I.png)
![](https://i.imgur.com/CHwE19J.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/156

## [v.3.25.0402.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504020-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Tim Mạch: Khi đăng ký khám bệnh cho bệnh nhân đăng ký KCB qua Web Register báo lỗi
![](https://i.imgur.com/UMpiyBV.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/204

## [v.3.25.0401.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32504010-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Chức năng Hiệu chỉnh thông tin bệnh nhân hiển thị đầy đủ thông tin thẻ BHYT
![](https://i.imgur.com/ODow8tW.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/148

## [v.3.25.0326.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503261-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register chức năng Đăng ký KCB tab Danh sách bệnh nhân WEB (BV Phụ Sản)
![](https://i.imgur.com/r0W4gKA.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/173

## [v.3.25.0326.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503260-NasDHSolutions.json)</sup></sup></sub>

- ✨: Thay đổi qui trình kiểm tra xóa cận lâm sàng kết nối PACS Bệnh viện Nhi Đồng. Chi tiết theo mô tả: [CHUC-NANG-RIENG/PACs-BV-Nhi-Dong/PACs-BV-Nhi-Dong-Can-Tho.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/PACs-BV-Nhi-Dong/PACs-BV-Nhi-Dong-Can-Tho.md)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/145

## [v.3.25.0325.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi khi nhận bệnh bệnh nhân đăng ký online không đổi được mã phòng - BV YHCT

## [v.3.25.0324.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503240-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng đổi mã bệnh án trong Hiệu chỉnh thông tin không cập nhật lại mã bệnh án bảng chuyenphong
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/154

## [v.3.25.0319.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503191-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Thạnh Trị: Lỗi số phiếu nghỉ ốm
![](https://i.imgur.com/mKd3Q48.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/89

## [v.3.25.0319.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503190-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Thạnh Trị: Lỗi số phiếu nghỉ ốm
![](https://i.imgur.com/2n3qecn.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/89

## [v.3.25.0318.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Khi thêm phiếu nghỉ -> xóa phiếu nghỉ đó -> thêm phiếu nghỉ mới -> chỉnh phiếu nghỉ mới lưu lại thì phần mềm không báo lỗi nữa mà cập nhật trong dữ liệu thông tin phiếu nghỉ ốm đã xóa giống với phiếu nghỉ hiện tại kể cả số phiếu đã xóa cũng cập nhật lại giống số phiếu hiện tại.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/89

## [v.3.25.0314.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503141-NasDHSolutions.json)</sup></sup></sub>
- ✨: KIOS - Bệnh viện Y học cổ truyền Cần Thơ
- 🐛: Lỗi - Load thiếu thông tin bệnh nhân
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/9

## [v.3.25.0314.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Thạnh Trị: Lỗi số phiếu nghỉ ốm
1. Khi thêm phiếu nghỉ -> xóa phiếu nghỉ đó -> thêm phiếu nghỉ mới -> chỉnh phiếu nghỉ mới lưu lại thì phần mềm báo lỗi -> đóng lỗi, bấm bỏ qua -> bấm chỉnh tiếp rồi lưu lại thì phần mềm không báo lỗi nữa mà cập nhật trong dữ liệu thông tin phiếu nghỉ ốm đã xóa giống với phiếu nghỉ hiện tại kể cả số phiếu đã xóa cũng cập nhật lại giống số phiếu hiện tại.
2. Tham số nghiom.sudung = 1 (được sử dụng lại số phiếu đã xóa). Khi đó phần mềm cho phép người dùng tự nhập số phiếu vào khi đó người dùng có thể nhập số lớn hơn số hiện tại quyển đang cấp và mấy bệnh nhân sau sẽ cấp số tiếp làm mất sự liên tục của số phiếu -> nên có ràng buộc không cho nhập số phiếu lớn số phiếu hiện tại quyển đang cấp để tránh sai sót.
3. Tham số nghiom.sudung = 1 (được sử dụng lại số phiếu đã xóa). Khi chỉnh phiếu nghỉ ốm đang có thì không cho chỉnh số phiếu -> để tránh người dùng nhập sai số phiếu và để lưu vết số phiếu cũ đã cấp (muốn lấy số mới thì phải xóa phiếu cũ để lập lại)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/89

## [v.3.25.0313.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bắt buộc nhập CCCD đối với đối tượng Khám sức khỏe (BV Thanh Bình)
- Cập nhật theo mô tả
![](https://i.imgur.com/LmAEkAd.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/82

## [v.3.25.0312.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503121-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - Bắt buộc nhập CCCD đối với đối tượng Khám sức khỏe (BV Thanh Bình)
- Cập nhật theo mô tả: Khi Click Lưu, dựa vào madt kiểm tra bảng current.dmdoituong.
	Nếu `current.dmdoituong.cccd_required == 0 `=> Cho phép lưu lại bình thường
	Nếu `current.dmdoituong.cccd_required == 1 ` và `txtCMND.text == ''` => Cảnh báo bắt buộc nhập căn cước công dân, không cho lưu lại.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/82

## [v.3.25.0312.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register mất chức năng ViettinBank (BV Trà Cú) 
![](https://i.imgur.com/922qf6A.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/150

## [v.3.25.0303.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32503030-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Load sai đối tượng đăng ký online
![](https://i.imgur.com/Vrz651O.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/106

## [v.3.25.0228.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502282-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Thạnh Trị: Lỗi số phiếu nghỉ ốm
- 🐛: Fix - Đối với tham số `nghiom.sudung = 1` Khi chỉnh phiếu nghỉ ốm người dùng gõ lại số phiếu đang sử dụng cho bệnh nhân khác thì phần mềm không có cảnh báo 
- 🐛: Fix - Đối với tham số `nghiom.sudung = 0` Khi xóa phiếu sau đó lập phiếu phiếu nghỉ ốm vẫn tự động lấy lại số phiếu vừa xóa.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/89

## [v.3.25.0228.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502281-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Thạnh Trị: Lỗi số phiếu nghỉ ốm
- 🐛: Fix - Đối với tham số `nghiom.sudung = 1` Khi chỉnh phiếu nghỉ ốm người dùng gõ lại số phiếu đang sử dụng cho bệnh nhân khác thì phần mềm không có cảnh báo 
- 🐛: Fix - Đối với tham số `nghiom.sudung = 0` Khi xóa phiếu sau đó lập phiếu phiếu nghỉ ốm vẫn tự động lấy lại số phiếu vừa xóa.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/89

## [v.3.25.0228.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ràng buộc số điện thoại bệnh nhân tại Form Nhận bệnh - Hiệu chỉnh thông tin
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/74

![](https://i.imgur.com/bKokVal.png)
![](https://i.imgur.com/lONMXwJ.png)

## [v.3.25.0227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Register Đăng ký tái khám BANT theo ngày hỗ trợ nhập trạng thái chuyển tuyến
![](https://i.imgur.com/68unyFc.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/63

## [v.3.25.0226.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502261-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Phần mềm thông báo lỗi kiểm tra thông tuyến khi thông tin bệnh nhân đúng - LOI - dh-issue- #101
- 🐛:  ***Bỏ qua thông báo khi kết quả thông tuyến 000.*** ![](https://i.imgur.com/tKJTkr9.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/101#issuecomment-2610

## [v.3.25.0226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Bổ sung params `uutien` cho trang in Phiếu khám bệnh để hiển thị bệnh nhân ưu tiên
![](https://i.imgur.com/ewEUJWB.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/38

## [v.3.25.0225.14]()
- 🐛: Lỗi: Khi nhận bệnh xuất hiện thông báo "Mã thẻ BHYT đã tồn tại"
- Khi quét thẻ bhyt, lúc load dữ liệu thêm điều kiện lấy theo current.dmthebhyt.ngaycuoi lớn nhất.
- Khi lưu nhận bệnh, lúc kiểm tra thẻ bhyt, thêm điều kiện current.dmthebhyt.ngaycuoi lớn nhất.
![](https://i.imgur.com/eHvZ5NA.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/88

## [v.3.25.0225.13]()
push lại
- 🐛: Lỗi: Khi nhận bệnh xuất hiện thông báo "Mã thẻ BHYT đã tồn tại"
- Khi quét thẻ bhyt, lúc load dữ liệu thêm điều kiện lấy theo current.dmthebhyt.ngaycuoi lớn nhất.
- Khi lưu nhận bệnh, lúc kiểm tra thẻ bhyt, thêm điều kiện current.dmthebhyt.ngaycuoi lớn nhất.
![](https://i.imgur.com/eHvZ5NA.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/88

## [v.3.25.0225.12]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F325022512-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F325022512-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F325022512-NasDHSolutions.json)</sup></sup></sub>
- 🐛: push test
![](https://i.imgur.com/eHvZ5NA.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/88

## [v.3.25.0225.11]()
- 🐛: Lỗi: Khi nhận bệnh xuất hiện thông báo "Mã thẻ BHYT đã tồn tại"
- Khi quét thẻ bhyt, lúc load dữ liệu thêm điều kiện lấy theo current.dmthebhyt.ngaycuoi lớn nhất.
- Khi lưu nhận bệnh, lúc kiểm tra thẻ bhyt, thêm điều kiện current.dmthebhyt.ngaycuoi lớn nhất.
![](https://i.imgur.com/eHvZ5NA.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/88

## [v.3.25.0225.10]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F325022510-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F325022510-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F325022510-NasDHSolutions.json)</sup></sup></sub>
- push test lỗi lần 3

## [v.3.25.0225.9]()
🐛: Lỗi: Nhận bệnh thông báo "Mã thẻ BHYT đã tồn tại"
Khi quét thẻ bhyt, lúc load dữ liệu thêm điều kiện lấy theo current.dmthebhyt.ngaycuoi lớn nhất.
Khi lưu nhận bệnh, lúc kiểm tra thẻ bhyt, thêm điều kiện current.dmthebhyt.ngaycuoi lớn nhất.
![](https://i.imgur.com/eHvZ5NA.gif)
☑: https://i.dh-his.com/hdhiswork/LOI/issues/88

## [v.3.25.0225.8]()
- 🐛: Lỗi: Nhận bệnh thông báo "Mã thẻ BHYT đã tồn tại"
- Khi quét thẻ bhyt, lúc load dữ liệu thêm điều kiện lấy theo current.dmthebhyt.ngaycuoi lớn nhất.
- Khi lưu nhận bệnh, lúc kiểm tra thẻ bhyt, thêm điều kiện current.dmthebhyt.ngaycuoi lớn nhất.
![](https://i.imgur.com/eHvZ5NA.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/88

## [v.3.25.0225.7]()
- 🐛: Lỗi - Register: Nhận bệnh thông báo "Mã thẻ BHYT đã tồn tại"
- Khi quét thẻ bhyt, lúc load dữ liệu thêm điều kiện lấy theo current.dmthebhyt.ngaycuoi lớn nhất.
- Khi lưu nhận bệnh, lúc kiểm tra thẻ bhyt, thêm điều kiện current.dmthebhyt.ngaycuoi lớn nhất.
![](https://i.imgur.com/eHvZ5NA.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/88

## [v.3.25.0225.6]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502256-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502256-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502256-NasDHSolutions.json)</sup></sup></sub>
push test 2

## [v.3.25.0225.5]()
- 🐛: Lỗi - Register: Nhận bệnh thông báo "Mã thẻ BHYT đã tồn tại"
- Khi quét thẻ bhyt, lúc load dữ liệu thêm điều kiện lấy theo `current.dmthebhyt.ngaycuoi` lớn nhất.
- Khi lưu nhận bệnh, lúc kiểm tra thẻ bhyt, thêm điều kiện `current.dmthebhyt.ngaycuoi` lớn nhất.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/88

## [v.3.25.0225.4]()
- 🐛: Lỗi - Register: Nhận bệnh thông báo "Mã thẻ BHYT đã tồn tại"
- Khi quét thẻ bhyt, lúc load dữ liệu thêm điều kiện lấy theo `current.dmthebhyt.ngaycuoi` lớn nhất.
- Khi lưu nhận bệnh, lúc kiểm tra thẻ bhyt, thêm điều kiện `current.dmthebhyt.ngaycuoi` lớn nhất.
![](https://i.imgur.com/eHvZ5NA.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/88

## [v.3.25.0225.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502253-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502253-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502253-NasDHSolutions.json)</sup></sup></sub>
push test

## [v.3.25.0225.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502252-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Nhận bệnh thông báo "Mã thẻ BHYT đã tồn tại"
- 📕: Khi quét thẻ bhyt, lúc load dữ liệu thêm điều kiện lấy theo `current.dmthebhyt.ngaycuoi` lớn nhất.
- 📕: Khi lưu nhận bệnh, lúc kiểm tra thẻ bhyt, thêm điều kiện `current.dmthebhyt.ngaycuoi` lớn nhất.
![](https://i.imgur.com/eHvZ5NA.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/88

## [v.3.25.0225.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502251-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register: Nhận bệnh thông báo "Mã thẻ BHYT đã tồn tại"
- 📕: Khi quét thẻ bhyt, lúc load dữ liệu thêm điều kiện lấy theo `current.dmthebhyt.ngaycuoi` lớn nhất.
- 📕: Khi lưu nhận bệnh, lúc kiểm tra thẻ bhyt, thêm điều kiện `current.dmthebhyt.ngaycuoi` lớn nhất.
![](https://i.imgur.com/eHvZ5NA.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/88

## [v.3.25.0225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register - Đăng ký online tự xuất hiện form chọn nới ĐKBĐ cho đối tượng thu phí khi ấn đăng ký
![](https://i.imgur.com/pt9zbJS.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/86

## [v.3.25.0224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật theo mô tả
![](https://i.imgur.com/sxCEjlJ.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.25.0217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật theo mô tả 
![](https://imgur.com/1Wz1nB3)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.25.0214.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502141-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - đăng ký bệnh nhân web báo lỗi khi lưu lại.
![](https://i.imgur.com/WUIEKie.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/71

## [v.3.25.0214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Set tôn giáo và chức vụ mặc định khy đăng ký BN đăng ký từ Web
![](https://i.imgur.com/U0T3N8j.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/71

## [v.3.25.0213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register - Không load được dữ liệu dăng ký online qua Medpro.
![](https://i.imgur.com/6awQH2H.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/71

## [v.3.25.0212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BC chỉ định cls dịch vụ lệch số lượng giữa danh sách chi tiết và số lượng tổng hợp (BV Ô Môn)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/64

![](https://i.imgur.com/OePAQS5.gif)

## [v.3.25.0211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502110-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng [gửi/hủy PACS] khi thực hiện chỉ định/xóa cận lâm sàng. Kết nối PACS (Vĩnh Phát), Bệnh viện Nhi Đồng Cần Thơ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/41

## [v.3.25.0206.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Nhận BN trái tuyến ở BV tuyến tỉnh.
- 🐛: Lỗi - chưa ghi nhận được `psdangky.tuyen = 0` khi `tuyenbv = 3`, `cap >= 2` và người dùng ghi nhận `psdangky.maicdtd` được xác định tại `dmicd.capchuyenmon = 1` (tham chiếu `psdangky.maicdtd = maicd.maicd`)
![](https://i.imgur.com/gXtVHrm.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/19

## [v.3.25.0206.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Nhận BN trái tuyến ở BV tuyến tỉnh.
- 🐛: Lỗi - chưa ghi nhận được `psdangky.tuyen = 0` khi `tuyenbv = 3`, `cap >= 2` và người dùng ghi nhận `psdangky.maicdtd` được xác định tại `dmicd.capchuyenmon = 1` (tham chiếu `psdangky.maicdtd = maicd.maicd`)
![](https://i.imgur.com/gXtVHrm.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/19

## [v.3.25.0205.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502051-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Khi vào form load danh sách BN web thì báo lỗi
![](https://i.imgur.com/fGdrbNg.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/26

## [v.3.25.0205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Khi vào form load danh sách BN web thì báo lỗi
![](https://i.imgur.com/QY9WYk9.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/26

## [v.3.25.0204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32502040-NasDHSolutions.json)</sup></sup></sub>
Push lại do thiếu dll
✨: Yêu cầu: - Mở chức năng lấy số thứ tự từ Kios cho Trung tâm y tế huyện Hồng Dân
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/31

## [v.3.25.0123.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501232-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thực hiện chuyển nhà cung cấp dịch vụ SMS cho khách hàng (PK Phương Nam, PK Nam Phương) từ Viettel - VNPT - (dh-issue/YEUCAU/#34)
- ✨: Hỗ trợ Giữ nguyên họ tên có dấu Tiếng Việt
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/34

## [v.3.25.0123.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501231-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thực hiện chuyển nhà cung cấp dịch vụ SMS cho khách hàng (PK Phương Nam, PK Nam Phương) từ Viettel - VNPT - (dh-issue/YEUCAU/#34)
- ✨: Chỉnh lỗi bị thiếu thư viện ![](https://i.imgur.com/TElVzmD.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/34

## [v.3.25.0123.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thực hiện chuyển nhà cung cấp dịch vụ SMS cho khách hàng (PK Phương Nam, PK Nam Phương) từ Viettel - VNPT - (dh-issue/YEUCAU/#34) 
- ✨: Bổ sung chức năng tích hợp gửi SMS đối với API của VINAPHONE ![](https://i.imgur.com/Oorj0on.png) ![](https://i.imgur.com/wjo9pLQ.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/34

## [v.3.25.0122.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501221-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - PK Đông Tây: Mất ngày cấp và nơi cấp CCCD khi đăng ký bệnh nhân cũ
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/52

![](https://i.imgur.com/GF1VZ8i.gif)

## [v.3.25.0122.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: - Mở chức năng lấy số thứ tự từ Kios cho Trung tâm y tế huyện Hồng Dân
- ✨: Sử dụng chức năng kiểm tra chức năng riêng để mở chức năng theo yêu cầu: `OTH.Adapter.Common.HisPrivateCode.MabvIsUsePrivateCodeBy` với key là `dhkios`
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/31

## [v.3.25.0115.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501151-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Tại form đăng ký: Nếu các tham số `tuyenbv = 3`, `cap >= 2` và người dùng ghi nhận `psdangky.maicdtd` được xác định tại `dmicd.capchuyenmon = 1` (tham chiếu psdangky.maicdtd = maicd.maicd) thì ghi nhận `psdangky.tuyen = 0` và psdangky.tuyenxml = 0`
![](https://i.imgur.com/ITdjtRs.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/20

## [v.3.25.0115.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Thới Lai: Kết nối máy xác thực CCCD gắn chip FPT Citizen Identity Card Reader– F.IDR01 vào phần mềm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/4

## [v.3.25.0114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Hiệu chỉnh thông tin bệnh nhân Lãnh thuốc Lao phần mềm bắt nhập giấy chuyển tuyến
- 🐛: Hiệu chỉnh thông tin bệnh nhân không bỏ được giấy chuyển nhập sai
- 🐛: Hiệu chỉnh thông tin check cấp cứu không cập nhật trạng thái tuyến XML =0
- 🐛: Hiệu chỉnh thông tin bệnh nhân bình thường check cấp cứu rồi bỏ qua form thông tin vẫn check cấp cứu, khi chọn bệnh nhân khác vẫn check cấp cứu nếu bấm chỉnh bệnh nhân khác sẽ lỗi check cấp cứu, phải đóng form mở lại
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/11

## [v.3.25.0113.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501131-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Điều chỉnh chức năng nhập bệnh đối với trường hợp chỉ lấy STT tại KIOS
- 🐛: Khi bấm Đăng ký thì đơn vị tuổi mặc định là Tuổi, nhưng khi bấm gọi STT của BN thì đơn vị tuổi tự chuyển qua là Ngày=> Khi người dùng nhập tuổi vào ô Tuổi thì phải chọn lại đơn vị tuổi đối với người lớn
![](https://i.imgur.com/T329wgP.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/7

## [v.3.25.0113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Register mở chức năng Đăng ký khám Online cho BV ĐKTP Cần Thơ và BV Ô Môn
- ✨: Sử dụng hàm `OTH.Adapter.Common.HisPrivateCode.MabvIsUsePrivateCodeBy()`, tham số truyền vào `OTH.Entity.Common.PrivateCodeKind` để áp dụng việc bắt key triển khai chức năng riêng. Với chức năng này là `dangkyonline`
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/26

## [v.3.25.0110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Test: Printer, Prescription và Treatment : Bảng kê 6556 bệnh nhân có giấy chuyển tuyến là trái tuyến
- 🐛: Phần mềm chưa cập nhật trường hợp bệnh nhân nhận thuốc Lao (trangthaichuyentuyen = 6)
- 🐛: Hiệu chỉnh thông tin chưa hỗ trợ cập nhật trạng thái theo mô tả như cấp cứu, giấy chuyển,... Không xóa được giấy chuyển đã nhập
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/11

## [v.3.25.0109.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501091-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Điều chỉnh chức năng nhập bệnh đối với trường hợp chỉ lấy STT tại KIOS
![](https://i.imgur.com/5W13wuk.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/7

## [v.3.25.0109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Test: Printer, Prescription và Treatment : Bảng kê 6556 bệnh nhân có giấy chuyển tuyến là trái tuyến
![](https://i.imgur.com/5gf5vqK.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/11

## [v.3.25.0108.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Register : Bảng kê 6556 bệnh nhân có giấy chuyển tuyến là trái tuyến #11
	- Cập nhật:
		![](https://i.imgur.com/f0zHWtb.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/11

## [v.3.25.0107.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Register: Bảng kê 6556 bệnh nhân có giấy chuyển tuyến là trái tuyến #11
	- Cập nhật:
		![](https://i.imgur.com/Ntct7Rh.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/11

## [v.3.25.0106.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501062-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501062-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501062-NasDHSolutions.json)</sup></sup></sub>
- ✨: Register: Bảng kê 6556 bệnh nhân có giấy chuyển tuyến là trái tuyến #11
	- Cập nhật:
		![](https://i.imgur.com/Ntct7Rh.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/11

## [v.3.25.0106.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Register: cập nhật form đăng ký theo mô tả mới (Bảng kê 6556 bệnh nhân có giấy chuyển tuyến là trái tuyến #11)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/11

## [v.3.25.0106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Register: cập nhật form đăng ký theo mô tả mới (Bảng kê 6556 bệnh nhân có giấy chuyển tuyến là trái tuyến #11)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/11

## [v.3.25.0105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501050-NasDHSolutions.json)</sup></sup></sub>
- ✨: DUAN - Phân luồng Bệnh Viện Phụ Sản Cần Thơ
- ✨: Tại form đăng ký [Tiếp nhận bệnh]: Sau khi hoàn tất thông tin đăng ký, tại sự kiện của nút [Lưu], thêm dữ liệu vào table current.psphanluong
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.25.0104.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501041-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng cấu hình khu vực.
![](https://i.imgur.com/n1pkAed.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.25.0104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501040-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng cấu hình khu vực.
![](https://i.imgur.com/n1pkAed.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.25.0103.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501031-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - PK Đông Tây: Nhận bệnh hiện thông báo bệnh nhân có giấy chuyển tuyến không khi nhận bệnh trái tuyến
![](https://i.imgur.com/krUCKL3.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/3

## [v.3.25.0103.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - PK Đông Tây: Nhận bệnh hiện thông báo bệnh nhân có giấy chuyển tuyến không khi nhận bệnh trái tuyến
![](https://i.imgur.com/krUCKL3.gif)
- ☑: https://i.imgur.com/krUCKL3.gif

## [v.3.25.0102.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501021-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Hiệu chỉnh thông tin - Giữ nguyên tuyenxml khi chỉnh cấp cứu như Nhận bệnh
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/3

## [v.3.25.0102.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32501020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Khi Xác thực CCCD bằng Thiết bị xác thực Căn cước gắn chíp HN-212 - Truyền số CCCD vào ô F2
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/5
=======

## [v.3.24.1230.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412302-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412302-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412302-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412302-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412302-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412302-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xem kết quả XN bệnh nhân tháng cũ.
![](https://i.imgur.com/lGhAgCv.png)
![](https://i.imgur.com/HFqi717.png)
- ☑: https://i.dh-his.com/test/LOI/issues/9

## [v.3.24.1230.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412301-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phần mềm vẫn còn ghi nhận sai trạng thái cùng tuyến, trái tuyến khi chọn có giấy chuyển tuyến

## [v.3.24.1230.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412300-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Khi Xác thực CCCD bằng Thiết bị xác thực Căn cước gắn chíp HN-212 - Truyền số CCCD vào ô F2
<<<<<<< HEAD

## [v.3.24.1230.0]()
- ✨: Yêu cầu - Khi Xác thực CCCD bằng Thiết bị xác thực Căn cước gắn chíp HN-212 - Truyền số CCCD vào ô F2
=======

## [v.3.24.1229.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412292-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412292-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412292-NasDHSolutions.json)</sup></sup></sub>
- ✨: Fix chức năng hỗ trợ tiếp nhận bệnh nhân trong tỉnh PK Nam Phương và PK Phương Nam.

## [v.3.24.1229.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412291-NasDHSolutions.json)</sup></sup></sub>
- ✨: Fix lỗi form theo dõi tin nhắn không hiển thị.

## [v.3.24.1229.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412290-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Chức năng trả kết quả xét nghiệm ung thư tế bào tử cung chưa thu vẫn trả kết quả được.
![image](/attachments/39748712-d41a-409b-b318-de8352cc3caf)
- ☑: https://i.dh-his.com/test/LOI/issues/12

## [v.3.24.1227.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412271-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1227.0]()
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phần mềm vẫn còn ghi nhận sai trạng thái cùng tuyến, trái tuyến khi chọn có giấy chuyển tuyến

## [v.3.24.1223.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412232-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - ĐĂNG KÝ TÁI KHÁM BANT CHECK LÃNH THUỐC LAO LỖI 
![](https://i.imgur.com/0oY15iH.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/99

## [v.3.24.1223.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412231-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - PK Đông Tây: Nhận bệnh hiện thông báo bệnh nhân có giấy chuyển tuyến không khi nhận bệnh trái tuyến
- 🐛: Register có hiện cảnh báo bệnh nhân trái tuyến, có giấy chuyển viện không? nhưng khi chọn không phần mềm vẫn ghi nhận bệnh nhân cùng tuyến, bấm chỉnh chọn có giấy chuyển thì phần mềm chuyển qua trái tuyến
- 🐛: Phần mềm ghi nhận sai phiên bản, báo chưa cập nhật phần mềm mới (phần mềm không có trên NAS, tải từ googlestorage
- ☑: https://github.com/dhhiswork/YeuCau/issues/61

## [v.3.24.1222.2]()

- ✨: Bổ sung chức năng trả kết quả xét nghiệm ung thư tế bào tử cung.
![image](https://github.com/user-attachments/assets/2dbb5f3e-e315-40e5-ae60-7a089e6c84ce)
![image](https://github.com/user-attachments/assets/2b972a7e-049a-4c2e-9b2a-7c186d1aacf9)
- ☑: https://github.com/dhhiswork/YeuCau/issues/37

## [v.3.24.1222.1]()

- ✨: Bổ sung chức năng trả kết quả xét nghiệm ung thư tế bào tử cung.
![image](https://github.com/user-attachments/assets/2dbb5f3e-e315-40e5-ae60-7a089e6c84ce)
![image](https://github.com/user-attachments/assets/2b972a7e-049a-4c2e-9b2a-7c186d1aacf9)
- ☑: https://github.com/dhhiswork/YeuCau/issues/37
<<<<<<< HEAD

## [v.3.24.1222.0]()

- ✨: Bổ sung chức năng trả kết quả xét nghiệm ung thư tế bào tử cung.
![image](https://github.com/user-attachments/assets/2dbb5f3e-e315-40e5-ae60-7a089e6c84ce)
![image](https://github.com/user-attachments/assets/2b972a7e-049a-4c2e-9b2a-7c186d1aacf9)
- ☑: https://github.com/dhhiswork/YeuCau/issues/37
=======

## [v.3.24.1220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã tạm 96151 Phòng khám đa khoa Sài Gòn Y Đức ·
- ☑: https://github.com/dhhiswork/YeuCau/issues/60

## [v.3.24.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412180-NasDHSolutions.json)</sup></sup></sub>
✨: Yêu cầu - Triển khai Kios TTYT quận Cái Răng
✨: Mở chức năng gọi bệnh trên Register với mabvbh = 92006
☑: https://github.com/dhhiswork/YeuCau/issues/42

## [v.3.24.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng tìm kiếm khi đăng ký bệnh án ngoại trú (BV Tâm Phúc)
![](https://i.imgur.com/7sB3GHn.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/47

## [v.3.24.1216.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register, Prescription hỗ trợ In thông tin kiểm tra thông tuyến 
- ✨: ***Bổ sung chức năng in thông tin Thông tuyến BHXH*** ![](https://i.imgur.com/DdTOUDF.png) ![](https://i.imgur.com/xH1GXt7.png) ![](https://i.imgur.com/UuEGDdG.png) ![](https://i.imgur.com/vywyZ7E.png)
- ✨: Hỗ trợ các para: `ngaygioin` `DATESYS` `hoten_taikhoanlv` `taikhoanlv`
- ☑: https://github.com/dhhiswork/YeuCau/issues/43

## [v.3.24.1214.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412141-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register gọi bệnh chưa theo mô tả.
- 🐛: Fix lỗi phần gọi bệnh từ số... đến số....
- ☑: https://github.com/dhhiswork/Loi/issues/83

## [v.3.24.1214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hiệu chỉnh thông kê bệnh nhân có dấu hiệu té ngã

## [v.3.24.1213.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412134-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412134-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412134-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register gọi bệnh chưa theo mô tả
- 📕: Cập nhật gọi bệnh trên Register giống với mô tả https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-cau-hinh-cach-doc-goi-benh-tren-speaker.md
- ☑: https://github.com/dhhiswork/Loi/issues/83

## [v.3.24.1213.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412133-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412133-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412133-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - phần mềm bắt buộc nhập mã bệnh viện Lao (khi đăng ký bant)
![](https://i.imgur.com/MuclybP.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/81

## [v.3.24.1213.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412132-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412132-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412132-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Hiệu chỉnh thông tin chỉnh đối tượng bệnh nhân không lưu được đối tượng cần chỉnh (BV Ung Bướu)
- ✨: Trường hợp `psdangky.dain = 1` thông báo đến người dùng không thể thay đổi đối tượng
![](https://i.imgur.com/aITaIoD.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/68

## [v.3.24.1213.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412131-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Đăng ký bệnh án ngoại trú thanh toán theo ngày không lấy được bệnh nhân vừa đăng ký
- 📕: Xóa mã phòng khám khi người dùng chọn vào bệnh nhân khác, tránh trường hợp người dùng chọn mã phòng trước, rồi chuyển sang khoa khác dẫn đến khi lưu bệnh nhân có mã phòng không thuộc khoa đó nên Pre không load được bệnh nhân lên
![](https://i.imgur.com/AoKOiZs.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/81

## [v.3.24.1213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - REGISTER ĐĂNG KÝ BANT - BỔ SUNG CHỨC NĂNG TAB KHÁM LAO
![](https://i.imgur.com/Fs2xGE1.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/32

## [v.3.24.1212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - ĐĂNG KÝ KCB TAB CHUYỂN TUYẾN - CHẨN ĐOÁN CHO CHỌN NHIỀU ICD
![](https://i.imgur.com/Debo9j3.gif)
- ☑: https://github.com/dhhiswork/YeuCau/issues/21

## [v.3.24.1211.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412111-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng đăng ký BANT quá chậm
![](https://i.imgur.com/fYeU2qm.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/40

## [v.3.24.1211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412110-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin bệnh nhân trên Admin, Register, Prescription, Printer, hiệu chỉnh thông tin BANT không cập nhật lại trạng thái tuyenxml từ 1 thành 0 khi đổi BV cấp thẻ trong psdangky, bnnoitru -> khi in bảng kê bị sai trang thái tuyến (trái tuyến) đúng là thông tuyến.
![](https://i.imgur.com/PCmnZNx.gif)
- ☑: https://github.com/dhhiswork/YeuCau/issues/14

## [v.3.24.1210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật báo cáo nhận diện người bệnh té ngã.

## [v.3.24.1205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Triển khai Kios và phát thuốc hiển thị ra Tivi Bệnh viện Tâm Phúc
- ✨: Mở chức năng gọi bệnh trên Register với `mabvbh = 60152`
- ☑: https://github.com/dhhiswork/YeuCau/issues/34

## [v.3.24.1203.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412031-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - PK Minh Quang: Hỗ trợ trường hợp thẻ BH của quân đội, công an có mã tỉnh đăng ký thẻ và 2 ký tự đầu mã nơi đăng ký ban đầu khác với 2 ký tự đầu mã BV KCB
- ✨: Cập nhật chức năng xuất XML4750.MA_DOITUONG_KCB. theo mô tả [ma_doituong_kcb](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb.md)
- ☑: https://github.com/dhhiswork/YeuCau/issues/14

## [v.3.24.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32412030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hiệu chỉnh thống kê bệnh nhân có dấu hiệu té ngã.

## [v.3.24.1129.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411290-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thêm cách nhập Hộ chiếu mẫu mới gồm 1 chữ cái + 8 số (hiện tại phần mềm chưa cho nhập)
- 🐛: Cho phép nhập thêm dạng hộ chiếu 9 ký tự (1 chữ, 8 số) ![](https://i.imgur.com/FIXDzaJ.png) ![](https://i.imgur.com/PsbqqQY.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/28

## [v.3.24.1128.10]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F324112810-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F324112810-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F324112810-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register khi nhập lại thông tin cũ báo lỗi cấu trúc noicap
- ☑: https://github.com/dhhiswork/Loi/issues/46

## [v.3.24.1128.9]()
- 🐛: Lỗi - Register khi nhập lại thông tin cũ báo lỗi cấu trúc noicap\
![](https://i.imgur.com/iLH6p6z.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/46

## [v.3.24.1128.8]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411288-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411288-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411288-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register khi nhập lại thông tin cũ báo lỗi cấu trúc noicap\
- ☑: https://github.com/dhhiswork/Loi/issues/46

## [v.3.24.1128.7]()
- 🐛: Lỗi - Register khi nhập lại thông tin cũ báo lỗi cấu trúc noicap\
![](https://i.imgur.com/iLH6p6z.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/46

## [v.3.24.1128.6]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411286-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411286-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411286-NasDHSolutions.json)</sup></sup></sub>
push test

## [v.3.24.1128.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411284-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411284-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411284-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register khi nhập lại thông tin cũ báo lỗi cấu trúc noicap\
![](https://i.imgur.com/iLH6p6z.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/46

## [v.3.24.1128.3]()
- 🐛: Lỗi - Register khi nhập lại thông tin cũ báo lỗi cấu trúc noicap\
![](https://i.imgur.com/iLH6p6z.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/46

## [v.3.24.1128.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411282-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register khi nhập lại thông tin cũ báo lỗi cấu trúc noicap
- ☑: https://github.com/dhhiswork/Loi/issues/46

## [v.3.24.1128.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411281-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - NƠI CẤP CỦA CMND TRONG FROM HIỆU CHỈNH THÔNG TIN
- 🐛: Chỉnh lỗi khi không chọn ngày cấp vẫn lưu có giá trị ![](https://i.imgur.com/YrrrAV3.png) ![](https://i.imgur.com/MDrZc69.png)
- ☑: https://github.com/dhhiswork/Loi/issues/52

## [v.3.24.1128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411280-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register, Prescription không nhập được cân nặng với 4 kí tự
- 🐛: Kiểm tra cân nặng vượt quá 200 thì cảnh báo
![](https://i.imgur.com/lVlx9dp.png)
- ☑: https://github.com/dhhiswork/Loi/issues/35

## [v.3.24.1127.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411271-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BỔ SUNG NGÀY CẤP - NƠI CẤP CỦA CMND TRONG FROM HIỆU CHỈNH THÔNG TIN 
![](https://i.imgur.com/pR3bRVS.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/18

## [v.3.24.1127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411270-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register khi nhập lại thông tin cũ báo lỗi cấu trúc noicap
![](https://i.imgur.com/2zhr1tw.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/46

## [v.3.24.1125.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register hỗ trợ báo cáo theo nơi công tác

- ☑: https://github.com/dhhiswork/YeuCau/issues/19

- ![](https://i.imgur.com/YcHaL0J.png)
- ![](https://i.imgur.com/nlyYUek.png)

## [v.3.24.1121.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411211-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Test: Register, Prescription: Nhận bệnh bệnh nhân Lãnh thuốc Lao không ghi nhận được ngày cấp giấy chứng nhận Lao 
![](https://i.imgur.com/FRiR0HC.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/20

## [v.3.24.1121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411210-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - REGISTER VÀ PRECRIPTION BỘ CLS SẮP XẾP MÃ BỘ THEO THỨ TỰ A-Z
![](https://i.imgur.com/khJpSUv.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/6

## [v.3.24.1120.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411203-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411203-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411203-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - cho phép chọn hoặc nhập tay nơi cấp CCCD
![](https://i.imgur.com/cANcQdt.gif)
- ☑: https://github.com/dhhiswork/YeuCau/issues/9

## [v.3.24.1120.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411202-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411202-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411202-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - form đăng ký load thông tin ngày cấp - nơi cấp CCCD đã đăng ký trước đó khi đăng ký lại bằng mabn
![](https://i.imgur.com/QyKA5SJ.gif)
- ☑: https://github.com/dhhiswork/YeuCau/issues/9

## [v.3.24.1120.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411201-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng đăng ký ksk hợp đồng load ds từ file excle không đăng ký được các bệnh có mã xã theo danh mục địa phương 4750
![](https://i.imgur.com/QyKA5SJ.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/9

## [v.3.24.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng đăng ký ksk hợp đồng load ds từ file excle không đăng ký được các bệnh có mã xã theo danh mục địa phương 4750
![](https://i.imgur.com/Da4aMq4.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/10

## [v.3.24.1119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411190-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng đăng ký ksk hợp đồng load ds từ file excle không đăng ký được các bệnh có mã xã theo danh mục địa phương 4750
![](https://i.imgur.com/Da4aMq4.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/10

## [v.3.24.1118.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411181-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - psdangky.tuyenxml lưu chưa đúng mô tả.
- Trường hợp `tuyenbv <= 2` ⇒ Người bệnh ngoài tỉnh: Nếu `psdangky.giayxacnhancutru = 1` thì `[psdangky.tuyen = 0 và psdangky.tuyenxml = 0]`, ngược lại `[psdangky.tuyen = 0 và psdangky.tuyenxml = 1]`.
![](https://i.imgur.com/DbX0EBP.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/37

## [v.3.24.1118.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - psdangky.tuyenxml lưu chưa đúng mô tả.
- Trường hợp `tuyenbv <= 2` ⇒ Người bệnh ngoài tỉnh: Nếu `psdangky.giayxacnhancutru = 1` thì `[psdangky.tuyen = 0 và psdangky.tuyenxml = 0]`, ngược lại `[psdangky.tuyen = 0 và psdangky.tuyenxml = 1]`.
![](https://i.imgur.com/DbX0EBP.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/37
<<<<<<< HEAD

## [v.3.24.1118.0]()
- 🐛: Lỗi - psdangky.tuyenxml lưu chưa đúng mô tả.
- Trường hợp `tuyenbv <= 2` ⇒ Người bệnh ngoài tỉnh: Nếu `psdangky.giayxacnhancutru = 1` thì `[psdangky.tuyen = 0 và psdangky.tuyenxml = 0]`, ngược lại `[psdangky.tuyen = 0 và psdangky.tuyenxml = 1]`.
![](https://i.imgur.com/DbX0EBP.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/37
=======

## [v.3.24.1115.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411152-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật chức năng theo dõi bệnh nhân té ngã.

## [v.3.24.1115.1]()
- ✨: Cập nhật chức năng theo dõi bệnh nhân té ngã.

## [v.3.24.1115.0]()
- ✨: Cập nhật chức năng theo dõi bệnh nhân té ngã.

## [v.3.24.1108.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411080-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411080-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix - Lỗi khi nhận bệnh, ấn nút đăng ký thì checkbox `Điều trị OPC` không tự động uncheck
![](https://i.imgur.com/RqU7PVS.gif)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/662

## [v.3.24.1106.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411060-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411060-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Form KSK không mở được
![](https://i.imgur.com/ROs0pi2.gif)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/36
<<<<<<< HEAD

## [v.3.24.1106.0]()
- 🐛: Lỗi - Form KSK không mở được
![](https://i.imgur.com/ROs0pi2.gif)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/36
=======

## [v.3.24.1105.2]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411052-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411052-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411052-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hiệu chỉnh báo cáo nhận diện người bệnh có nguy cơ té ngã

## [v.3.24.1105.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411051-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411051-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hiệu chỉnh báo cáo nhận diện người bệnh có nguy cơ té ngã

## [v.3.24.1105.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411050-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411050-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi khi đăng ký không nhập ngày chứng nhận lao nhưng vào hiệu chỉnh thông tin lại thấy có ghi nhận
![](https://i.imgur.com/DYTNtEC.gif)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/699

## [v.3.24.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411040-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411040-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - ĐIỀU CHỈNH LẠI THAO TÁC XÁC ĐỊNH CÙNG TUYẾN/TRÁI TUYẾN KHI TIẾP NHẬN/CHỈNH THÔNG TIN
- 🐛: Trường hợp `psdangky.manoigt` khác rỗng và `psdangky.trangthaichuyentuyen IN (2,3,4,5) => `psdangky.tuyen = 0` thì không hiện message xác nhận có giấy chuyển tuyến
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/12

## [v.3.24.1101.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411010-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411010-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32411010-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Hiệu chỉnh thông tin hiển thị sai nội dung tab khám lao
![](https://i.imgur.com/8LQCrii.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/699

## [v.3.24.1031.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410311-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410311-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410311-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Xem kết quả xét nghiệm hiển thị nhiều lần (BV Phụ Sản)
![](https://i.imgur.com/ZCWftIM.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/20

## [v.3.24.1031.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410310-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410310-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410310-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Điều chỉnh lại thao tác xác định cùng tuyến/trái tuyến khi tiếp nhận/chỉnh thông tin
![](https://i.imgur.com/g2CYlyF.png)
![](https://i.imgur.com/35OxSY5.gif)
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/12

## [v.3.24.1030.4]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410304-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410304-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410304-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Có nhập Ngày chứng nhận nhưng psdangky.ngaychungnhan_lao = Null
![](https://i.imgur.com/pVWacvi.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/699

## [v.3.24.1030.3]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410303-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410303-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410303-NasDHSolutions.json)</sup></sup></sub>
Push test 1

## [v.3.24.1030.2]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410302-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410302-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410302-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật hỗ trợ ghi nhận bệnh nhân có dấu hiệu té ngã (test)

## [v.3.24.1030.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410301-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410301-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410301-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật hỗ trợ ghi nhận bệnh nhân có dấu hiệu té ngã

## [v.3.24.1030.0]()
- ✨: Cập nhật hỗ trợ ghi nhận bệnh nhân có dấu hiệu té ngã

## [v.3.24.1029.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410290-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410290-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410290-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ràng buộc dữ liệu khi nhập cân nặng.
![](https://i.imgur.com/xHzAmAE.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/12

## [v.3.24.1028.5]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410285-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410285-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410285-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi đọc CCCD - Websocket

## [v.3.24.1028.4]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410284-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410284-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410284-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi đọc CCCD - Websocket

## [v.3.24.1028.3]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410283-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410283-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F32410283-NasDHSolutions.json)</sup></sup></sub>
- ✨: Push test 2
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/14

## [v.3.24.1028.2]()
- ✨: Push test
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/14

## [v.3.24.1028.1]()
- ✨: Push test

## [v.3.24.1028.0]()
- ✨: - ✨:Cập nhật chức năng đọc CCCD bằng Websocket

## [v.3.24.1022.2]()
- ✨: Cập nhật theo -Sửa đổi Mô tả XML130 - Bổ sung QĐ 4750.md - Trường hợp Đối với psdangky.trangthaichuyentuyen = 5 hoặc 6.
- ✨: Điều chỉnh checkbox `[Bệnh nhân khám lao]` thành radiobutton `[Khám lao]`, tương ứng với `psdangky.trangthaichuyentuyen = 4`.
- ✨: Bổ sung radiobutton `[Lãnh thuốc lao]`, tương ứng với `psdangky.trangthaichuyentuyen = 6`.
![](https://i.imgur.com/39o0KOs.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/699

## [v.3.24.1022.1]()
- ✨: Yêu cầu - ĐIỀU CHỈNH LẠI CÁCH RÀNG BUỘC BỆNH NHÂN CHỈ CÓ PHIẾU THU TẠM ỨNG KHÔNG CHO CHỈNH ĐỐI TƯỢNG
![](https://i.imgur.com/VBXnkbB.gif)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/712

## [v.3.24.1022.0]()
- ✨: Yêu cầu - ĐIỀU CHỈNH LẠI CÁCH RÀNG BUỘC BỆNH NHÂN CHỈ CÓ PHIẾU THU TẠM ỨNG KHÔNG CHO CHỈNH ĐỐI TƯỢNG
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/712

## [v.3.24.1021.1]()
- 🐛: Lỗi - Register và Prescription: Chức năng nhận bệnh không nhập được nơi cấp CCCD (phần mềm đang bị giới hạn 12 ký tự)
![](https://i.imgur.com/XvKtw9s.png)
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/82

## [v.3.24.1021.0]()
- ✨: Khi hiệu chỉnh thông tin, nếu đối tượng là BHYT - kiểm tra chỉ số sinh hiệu theo tham số ktsinhhieu.customize
![](https://i.imgur.com/JY8OrMU.gif)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/700

## [v.3.24.1017.3]()
- 🐛: Fix - Lỗi khi bấm nút đăng ký bệnh nhân
![](https://i.imgur.com/W3Fnljt.gif)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/693

## [v.3.24.1017.2]()
✨: Cập nhât chức năng phân loại bệnh nhân té ngã

## [v.3.24.1017.1]()
- ✨: Cập nhât chức năng phân loại bệnh nhân té ngã
- 📗: https://github.com/dh-hos/Mo-ta-he-thong/blob/main/Bi%20-%20Mo_ta_cap_nhat_Theo_doi_benh_nhan_te_nga.md

## [v.3.24.1017.0]()
- ✨: Cập nhât chức năng phân loại bệnh nhân té ngã
- 📗: https://github.com/dh-hos/Mo-ta-he-thong/blob/main/Bi%20-%20Mo_ta_cap_nhat_Theo_doi_benh_nhan_te_nga.md

## [v.3.24.1016.2]()
- 🐛: Chỉnh lỗi bắt sai trường hợp Hộ chiếu 8 ký tự
![](https://i.imgur.com/O1HaD2r.gif)
![](https://i.imgur.com/C7mw5Qp.gif)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/693

## [v.3.24.1016.1]()
- 🐛: Chỉnh lỗi bắt sai trường hợp Hộ chiếu 8 ký tự
![](https://i.imgur.com/O1HaD2r.gif)
![](https://i.imgur.com/C7mw5Qp.gif)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/663

## [v.3.24.1016.0]()
- ✨: Thực hiện yêu cầu - Tích hợp đầu đọc CCCD
![](https://i.imgur.com/OB27bw0.gif)
https://github.com/dh-hos/Mo-ta-he-thong/blob/main/REGISTER/Tich-hop-cccd-chip/Tich-hop-cccd-jth.md
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/663

## [v.3.24.1015.5]()
- 🐛: Fix lỗi - NGOẠI TRÚ - LƯỢT KHÁM THEO BÁC SĨ THỐNG KÊ THEO GIỜ KHÔNG LOAD SỐ LIỆU.(Build lại do thiếu dll)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/133

## [v.3.24.1015.4]()
- 🐛: fix - Lỗi khi chỉnh thông tin BN mới đăng ký từ danh sách đăng ký
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/81

## [v.3.24.1015.3]()
- 🐛: Lỗi - NGOẠI TRÚ - LƯỢT KHÁM THEO BÁC SĨ THỐNG KÊ THEO GIỜ KHÔNG LOAD SỐ LIỆU
![](https://i.imgur.com/t8sD0Yj.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/133

## [v.3.24.1015.2]()
- ✨: Thực hiện - Điều chỉnh ghi nhận số hộ chiếu.
![](https://i.imgur.com/TGLVXLQ.png)
![](https://i.imgur.com/PURyujH.png)
![](https://i.imgur.com/a0uFl79.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/693

## [v.3.24.1015.1]()
- ✨: Thực hiện - Điều chỉnh ghi nhận số hộ chiếu
![](https://i.imgur.com/TGLVXLQ.png)
![](https://i.imgur.com/PURyujH.png)
![](https://i.imgur.com/a0uFl79.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/693

## [v.3.24.1015.0]()
- ✨: Thực hiện - Điều chỉnh ghi nhận số hộ chiếu (BV Phụ Sản)
![](https://i.imgur.com/TGLVXLQ.png)
![](https://i.imgur.com/PURyujH.png)
![](https://i.imgur.com/a0uFl79.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/693

## [v.3.24.1014.1]()
- ✨: Cập nhật chức năng phân loại bệnh nhân có nguy cơ té ngã

## [v.3.24.1014.0]()
- ✨: Test Merge

## [v.3.24.1013.0]()
- ✨: Thực hiện Yêu cầu - Prescription hỗ trợ thêm trường ngày cấp và nơi cấp Căn cước công dân
- ✨: Bắt buộc nhập ngày cấp và nơi cấp CMND/CCCD theo mô tả
https://github.com/dh-hos/Mo-ta-he-thong/blob/main/Thong-mo-ta-tham-so-bat-buoc-nhap-thong-tin-cccd.md
![](https://i.imgur.com/ikn5Tj4.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/691

## [v.3.24.1010.1]()
- 🐛: Fix - Đối với người bệnh khám lao có giấy chuyển tuyến: psdangky.trangthaichuyentuyen = 4 và psdangky.manoigt <> '' (Chuyển tuyến người bệnh khám và điều trị bệnh lao) thì hỗ trợ check chọn mặc định [Bệnh nhân khám lao] = true tại tab [Khám lao] và psdangky.mabv_dieutri_lao = psdangky.manoigt
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/79

## [v.3.24.1010.0]()
- 🐛: Hiệu chỉnh thông tin - Trường hợp bệnh nhân khám lao có giấy hẹn lãnh thuốc : khi chọn psdangky.trangthaichuyentuyen = 6 (giấy hẹn lãnh thuốc người bệnh lao) thì hỗ trợ check chọn mặc định [Bệnh nhân khám lao] = true đồng thời không bắt buộc phải nhập mã bệnh viện nơi giới thiệu
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/79

## [v.3.24.1009.0]()
- 🐛: Trường hợp bệnh nhân khám lao có giấy hẹn lãnh thuốc : khi chọn `psdangky.trangthaichuyentuyen = 6` (giấy hẹn lãnh thuốc người bệnh lao) thì hỗ trợ check chọn mặc định `[Bệnh nhân khám lao]` = true đồng thời không bắt buộc phải nhập mã bệnh viện nơi giới thiệu
![](https://i.imgur.com/kPLKX2U.png)
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/79`

## [v.3.24.0924.0]()
- 🐛: Khi các Phân khu ngoài Kios chưa phát sinh số thứ tự thì khi người dùng bấm vào nút Next trên Register thì không ghi nhận dữ liệu vào bảng goibenh và monitor.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/649

## [v.3.24.0923.1]()
- 🐛: Fix - Lỗi BV Tim Mạch CT: Chỉ định CLS tự do Thêm CLS lần 2 báo lỗi khi lưu
![](https://i.imgur.com/HPf1MAG.gif)
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/78

## [v.3.24.0923.0]()
- 🐛: Khi các Phân khu ngoài Kios chưa phát sinh số thứ tự thì khi người dùng bấm vào nút Next trên Register thì không ghi nhận dữ liệu vào bảng goibenh và monitor
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/648

## [v.3.24.0921.0]()
- ✨: Mở chức năng gọi bệnh BV Sa Đéc
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/648

## [v.3.24.0920.0]()
- ✨: Mở chức năng gọi bệnh cho BV Thốt Nốt
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/649

## [v.3.24.0919.1]()
- ✨: Mở chức năng gọi bệnh cho BV Sa Đéc
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/648

## [v.3.24.0919.0]()
- 🐛: Fix - lỗi phát sinh khi load danh sách đã đăng ký khám bệnh
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/77

## [v.3.24.0916.0]()
- ✨: Thực hiện thay đổi theo mô tả nhập bệnh nhân lao, bệnh nhân lĩnh thuốc
- ✨: Đối với `psdangky.trangthaichuyentuyen = 5 hoặc 6`, khi đăng ký khám bệnh chỉ ràng buộc mã nơi giới thiệu
![](https://i.imgur.com/XpJA6V8.png)
- ✨: Đối với người bệnh khám lao có giấy chuyển tuyến: `psdangky.trangthaichuyentuyen = 4` và `psdangky.manoigt <> ''` thì hỗ trợ check chọn mặc định `Bệnh nhân khám lao = true` tại tab `khám lao`
![](https://i.imgur.com/tGjtjWT.gif)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/129

## [v.3.24.0913.0]()
- 🐛: Sửa lỗi: Form cập nhật thông tin chỉ định giải phẫu bệnh sinh thiết đã lập, khi đóng form mở lại bị thiếu chẩn đoán.
- ![](https://i.imgur.com/Zj0ODxE.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/629

## [v.3.24.0909.0]()
- 🐛: **💼**: **_Lỗi - kiểm tra thông tuyến (PK Thiên Phú)_**
- 🐛: ![](https://i.imgur.com/IvMhgmA.gif)
- ☑: https://github.com/dh-hos/dhg.hospitalprescription/issues/308

## [v.3.24.0908.0]()

- 🐛: Fix lỗi sai giới tính khi chỉnh thông tin bệnh nhân
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/64

## [v.3.24.0907.0]()
- 🐛: Fix lỗi kiểm tra CCCD đăng ký KSK hợp đồng
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/59

## [v.3.24.0829.0]()
- 🐛: Fix - Hiệu chỉnh thông tin - bệnh nhân có công khám 2 phòng bị lấy sai phòng, sai thông tin
- 🐛: Fix - Hiệu chỉnh thông tin - bệnh nhân có công khám phòng 1 đã thu tiền (dathu =1) khi chỉnh thông tin (click chuột vào đối tượng nhưng không đổi đối tượng) thì phần mềm tạo thêm công khám phòng 2
- 🐛: Fix - Hiệu chỉnh thông tin - Khi chỉnh bệnh nhân sang đối tượng khác thì phần mềm xóa hết tất cả công khám của các phòng và thêm lại 1 công khám mới theo đối tượng.
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/67

## [v.3.24.0827.0]()
- 🐛: **💼**: **_Lỗi - kiểm tra thông tuyến (PK Thiên Phú)_**
- 🐛: Thông báo chi tiết lỗi khi kiểm tra thông tuyến
- ☑: https://github.com/dh-hos/dhg.hospitalprescription/issues/308

## [v.3.24.0826.0]()
- 🐛: Fix Lỗi - Bệnh nhân có chỉ định CLS tự do khi vào phòng khám chỉ định thêm CLS đó thì không ghi nhận thêm được, xóa công khám phòng 2 chỉ định công khám khác thì mất công khám phòng đầu.
* Do thiếu idchidinh dẫn đến khi chỉ định CLS tự do 1 CLS DV (Register ) vào phòng khám bác sĩ khám và chỉ định thêm CLS đó khi lưu lại thì chỉ có 1 CLS đó, không tăng số lượng hay ghi nhận thêm 1 CLS.
- ☑: https://github.com/dh-hos/dhg.hospitalprescription/issues/304

## [v.3.24.0821.0]()
- 🐛: Fix - Hiệu chỉnh thông tin chưa hỗ trợ tự lấy trạng thái chuyển tuyến = 5(Giấy hẹn lãnh thuốc) khi check bệnh nhân khám lao
- 🐛: Fix - Thiếu thông tin Check giấy xác nhận lưu trú và chọn giấy lưu ở tab Thông tin thêm
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/89
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/105
![](https://i.imgur.com/HU06FFQ.png)
![](https://i.imgur.com/aVn0Vhd.png)

## [v.3.24.0820.0]()
- 🐛: Fix - Công khám cũ đã thu tiền hiệu chỉnh thông tin vẫn tạo công khám mới
- 🐛: Fix - Khi chỉnh qua đối tượng khác thì có phần mềm có cập nhật lại thông tin công khám thành công khám theo đối tượng nhưng còn thiếu thông tin ICD, Chẩn đoán chính
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/67

## [v.3.24.0819.0]()
- ✨: Khi check chọn `[Bệnh nhân khám lao]` thì gán giá trị mặc định `psdangky.trangthaichuyentuyen = 5` (Giấy hẹn lãnh thuốc), đồng thời không bắt buộc phải chọn mã bệnh viện nơi giới thiệu (`psdangky.manoigt`)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/108
![](https://i.imgur.com/dF4Ii1d.png)

## [v.3.24.0816.0]()
- ✨: Hỗ trợ check trạng thái ưu tiên lần khám gần nhất để xác định trạng thái ưu tiên cho bệnh nhân khi bắt số [Ordinal](push lại do thiếu dùng dll củ)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/434

## [v.3.24.0814.2]()
- 🐛: Fix - Hỗ trợ check trạng thái ưu tiên lần khám gần nhất để xác định trạng thái ưu tiên cho bệnh nhân khi bắt số [Ordinal]
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/434
![](https://i.imgur.com/iHsj8ZS.png)

## [v.3.24.0814.1]()
- 🐛:Fix - thiếu trường hợp khi mở chức năng load danh sách BN đăng ký online (92017 - Bệnh viện Da liễu, 92015 - BV TMH Cần Thơ, 92014 - BV Mắt - Răng Hàm Mặt, 92086 - Bệnh viện Ung bướu Cần Thơ, 92016 - BV Lao và Bệnh phổi).
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/601

## [v.3.24.0814.0]()
- ✨: Mở chức năng load danh sách BN đăng ký online (92017 - Bệnh viện Da liễu, 92015 - BV TMH Cần Thơ, 92014 - BV Mắt - Răng Hàm Mặt, 92086 - Bệnh viện Ung bướu Cần Thơ, 92016 - BV Lao và Bệnh phổi).
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/601
![](https://i.imgur.com/1q9NJ0M.png)

## [v.3.24.0812.1]()
- ✨: Hỗ trợ check trạng thái ưu tiên lần khám gần nhất để xác định trạng thái ưu tiên cho bệnh nhân khi bắt số [Ordinal]
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/434
![](https://i.imgur.com/BwpDxKu.png)

## [v.3.24.0812.0]()
- ✨: Hỗ trợ check trạng thái ưu tiên lần khám gần nhất để xác định trạng thái ưu tiên cho bệnh nhân khi bắt số [Ordinal]
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/434
![](https://i.imgur.com/BwpDxKu.png)
<<<<<<< HEAD

## [v.3.24.0812.0]()
- ✨: Hỗ trợ check trạng thái ưu tiên lần khám gần nhất để xác định trạng thái ưu tiên cho bệnh nhân khi bắt số [Ordinal]
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/434
![](https://i.imgur.com/BwpDxKu.png)
=======

## [v.3.24.0811.0]()
- ✨: Yêu cầu - Hỗ trợ hàm kiểm tra thông tuyến theo Công văn 1923/BHXH-CNTT ngày 20/06/2024
- ✨: Mô tả thực hiện [Ham API tra cuu TT - theo CV 1923-BHXHVN.md
](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Ham%20API%20tra%20cuu%20TT%20-%20theo%20CV%201923-BHXHVN.md)
- ✨:  + Chuyển hàm sử dụng thông tuyến KQNhanLichSuKCB2024 (Không theo cấu hình trên Admin)
- ✨:  + Sử dụng tài khoản kiểm tra theo tài khoản đăng nhập, điều kiện cụ thể để tài khoản có thể sử dụng tra cứu là có tài khoản BHXH cung cấp khác rỗng, có họ lót và Số CCCD
- ✨:  + Trường hợp tài khoản đăng nhập không hợp lệ, sẽ tìm theo tài khoản được cấu hình theo khoa, và theo bệnh viện trên Danh mục Nhân viên
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/565
>>>>>>> 8ec0d04e68faff035cc0e29ffe3887b4cbcf0a87

## [v.3.24.0808.0]()
- 🐛: Fix lỗi - Hiệu chỉnh thông tin thêm lại công khám bị thiếu 1 số thông tin khám bệnh ví dụ như icd phụ, chẩn đoán phụ, icd yhct, tên yhct
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/67

## [v.3.24.0805.0]()
- ✨: Thiết kế thêm chức năng chuyển tuyến này trong phần hiệu chỉnh thông tin và có hỗ trợ ràng buộc giống như Register nhận bệnh
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/560
![](https://i.imgur.com/74toDut.png)

## [v.3.24.0731.0]()
- 🐛: Công khám mới không có thông tin khám bệnh
- 🐛: Fix lỗi Bệnh nhân có nhiều công khám tại nhiều phòng khi vào hiệu chỉnh thông tin bấm hiệu chỉnh rồi lưu lại thì phần mềm xóa hết công khám chỉ còn lại 1 công khám theo đối tượng
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/67

## [v.3.24.0727.0]()
- 🐛: Fix lỗi - Bấm hiệu chỉnh lưu lại là phần mềm tự thêm công khám mới và không xóa công khám cũ
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/67

## [v.3.24.0726.0]()
- ✨: mở chức năng cho nhập ô CMND đối với đối tượng trẻ em trên form nhận bệnh
- ✨: thay đổi ràng buộc ô CMND (bắt thêm 12 ký tự và hộ chiếu 8 ký tự bắt đầu là chữ in hoa và 7 ký tự số ở sau) đối với form đăng ký mã vạch
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/507

## [v.3.24.0723.0]()
- 🐛: Fix lỗi - Báo cáo lượt khám theo phòng: bị double danh sách bệnh nhân
- ☑: https://github.com/dh-hos/dhg.hospitalprescription/issues/273
![](https://i.imgur.com/UTLW0iS.png)

## [v.3.24.0719.3]()
- 🐛:Fix - Form nhận bệnh không tự xóa trống nhóm máu khi nhận bệnh nhân mới và không chọn xóa được.
- 🐛:Fix - Hiệu chỉnh thông tin không xóa trống được nhóm máu nếu đã chọn
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/500
![](https://i.imgur.com/dCID09G.png)
![](https://i.imgur.com/Khqhji0.png)

## [v.3.24.0719.2]()
- 🐛: Fix - Báo cáo lượt khám theo phòng: bị double danh sách bệnh nhân
- 🐛: Fix - Báo cáo lượt khám theo bác sĩ thống kê sai số lượng
- ☑: https://github.com/dh-hos/dhg.hospitalprescription/issues/273
![](https://i.imgur.com/CjVH3C2.png)
![](https://i.imgur.com/E4WCml2.png)

## [v.3.24.0719.1]()
- 🐛: Fix - đăng ký tái khám BANT các thông tin Null lấy dữ liệu theo lần đăng ký trước đó
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/73

## [v.3.24.0719.0]()
- 🐛: Thêm cảnh báo - khi nhập chuyển tuyến thiếu số chuyển , điều trị từ.. đến ...
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/74

## [v.3.24.0718.0]()
- ✨: Nhận bệnh trên Register bắt nhập thiếu Trạng thái Chuyển tuyến
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/74
- 🐛: Fix lỗi sai thông tin chuyển tuyến khi đăng ký tái khám BANT
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/73

## [v.3.24.0705.2]()
- ✨: đổi thông báo sang cảnh báo yêu cầu nhập lại địa chỉ đối với bệnh nhân củ có maxa đã lưu trước đó không lấy từ dmxa4750
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/443
![](https://i.imgur.com/6THYnCa.png)

## [v.3.24.0705.1]()
- ✨: cập nhật câu thông báo yêu cầu nhập lại địa chỉ đối với bệnh nhân củ có maxa đã lưu trước đó không lấy từ dmxa4750
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/443
![](https://i.imgur.com/PCffdDg.png);

## [v.3.24.0705.0]()
- ✨: Thêm thông báo yêu cầu nhập lại địa chỉ đối với bệnh nhân củ có maxa đã lưu trước đó không lấy từ dmxa4750
- 🐛: Fix lỗi trường hợp load thông tin bệnh nhân theo mabn không lấy được mã địa phương theo dmxa4750
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/443
![](https://i.imgur.com/wwY9FGf.png)

## [v.3.24.0630.3]()
- 🐛: Fix lỗi mất ngày giờ in phiếu chỉ định cận lâm sàng tự do
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/66

## [v.3.24.0630.2]()
- 🐛: Fix lỗi mất ngày giờ in phiếu chỉ định cận lâm sàng tự do
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/66

## [v.3.24.0630.1]()
- 🐛: Fix lỗi mất ngày giờ in phiếu chỉ định cận lâm sàng tự do
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/66
<<<<<<< HEAD

## [v.3.24.0630.0]()
- 🐛: Fix lỗi mất ngày giờ in phiếu chỉ định cận lâm sàng tự do
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/66
=======

## [v.3.24.0628.2]()
- 🐛: Fix lỗi form hiệu chỉnh thông tin lưu sai maxa
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/71

## [v.3.24.0628.1]()
- 🐛: Fix lỗi mất mã xã 4750 trên form nhận bệnh
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/71

## [v.3.24.0628.0]()
- 🐛: Fix lỗi kiểm tra thông tuyến
- 🐛: Fix lỗi Phường xã đã lấy danh mục 4750 nhưng khi xem lại thông tin nhận bệnh hoặc hiệu chỉnh thông tin mất phường xã
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/71

## [v.3.24.0627.0]()
- 🐛: fix lỗi form nhận bệnh và form hiệu chỉnh thông tin chưa lấy được theo dmxa4750
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/71

## [v.3.24.0626.0]()
- ✨: Cập nhật kết nối đăng ký khám online - Nhi đồng - 92003
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/414

## [v.3.24.0625.0]()
- 🐛: Fix lỗi Bổ sung tiêu chí xem báo cáo - sổ khám bệnh chỉ lấy theo tháng đăng nhập
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/373

## [v.3.24.0624.0]()
- 🐛: Fix lỗi Sổ khám bệnh, sổ thủ thuật, sổ phẩu thuật - kết quả trả về không bị giới hạn bởi nmakt, thangkt
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/373

## [v.3.24.0623.1]()
- ✨: Bổ sung tính năng theo dõi STT nhận bệnh
- 🐛: Push lại do HosRed.code failed
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/409
![](https://i.imgur.com/h8Uk6eV.png)

## [v.3.24.0623.0]()
- ✨: Bổ sung tính năng theo dõi STT nhận bệnh
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/409
![](https://i.imgur.com/h8Uk6eV.png)

## [v.3.24.0621.5]()
Push lại.
- ✨: Update - bổ sung combobox cho phép chọn, nhập thông tin nhóm máu - form nhận bệnh, form hiệu chỉnh thông tin
- 🐛: combobox nhóm máu chỉ cho phép chọn, không thể nhập
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/141

## [v.3.24.0621.4]()
- ✨: Update - bổ sung combobox cho phép chọn, nhập thông tin nhóm máu - form nhận bệnh, form hiệu chỉnh thông tin
- 🐛: combobox nhóm máu chỉ cho phép chọn, không thể nhập
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/397
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
>>>>>>> 2cb4347ba4103ee7807770d0cf79b7f8f74e21ea

## [v.3.24.0621.3]()
- 🐛: Lẫy mẫu mặc định sổ khám bệnh trạm xã
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/361

## [v.3.24.0621.2]()
- ✨: Cảnh báo số lần đăng ký của bệnh nhân trong tháng theo tham số `reg.solankham`  
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/334
<<<<<<< HEAD

## [v.3.24.0621.1]()
- ✨: bổ sung combobox cho phép chọn, nhập thông tin nhóm máu - form nhận bệnh, form hiệu chỉnh thông tin
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/397
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
![](https://i.imgur.com/dHPZzxI.png)
![](https://i.imgur.com/1PSay8u.png)

## [v.3.24.0621.0]()
- ✨: Cảnh báo số lần đăng ký của bệnh nhân trong tháng theo tham số "reg.solankham"  
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/334

=======

## [v.3.24.0621.0]()
- ✨: bổ sung combobox cho phép chọn, nhập thông tin nhóm máu - form nhận bệnh, form hiệu chỉnh thông tin
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/397
![](https://i.imgur.com/dHPZzxI.png)
![](https://i.imgur.com/1PSay8u.png)
>>>>>>> f51c149867def570e5afcea40bf54c5005aa5b2e

## [v.3.24.0620.0]()
- ✨: Push lại - Thay đổi cách ghi nhận maxa trên form nhận bệnh, khám bệnh, hiệu chỉnh thông tin
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/400
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
![](https://i.imgur.com/KGNPU2W.png)
![](https://i.imgur.com/3bky44G.png)
![](https://i.imgur.com/VVaB7q7.png)

## [v.3.24.0619.1]()
- ✨: Số khám bệnh trạm xã cho tự thiết kế
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/361

## [v.3.24.0619.0]()

- 🐛: Fix lỗi trùng hồ sơ chuyển viện ![](https://i.imgur.com/Rw1iliX.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/116

## [v.3.24.0617.0]()
- 🐛: Fix lỗi chọn ngày bắt đầu và kết thúc khi chọn combo loại báo cáo
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/116

## [v.3.24.0613.0]()
- ✨: Bổ sung tiêu chí thời gian xem báo cáo #373
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/373
- 📕: cho phép chọn thời gian xem báo cáo ngoài tháng/năm kế toán - (sổ khám bệnh, sổ thủ thuật, sổ phẩu thuật)

## [v.3.24.0612.2]()
- 🐛: Không bắt buộc chọn giấy lưu trú ngay cả khi có xác nhận lưu trú
- ☑:  https://github.com/dh-hos/dhg.hospitalregister/issues/65

## [v.3.24.0612.1]()
- 🐛: Bỏ chức năng xét cùng tuyến BV ngoài tỉnh code riêng cho đơn vị: 74206
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/389

## [v.3.24.0612.0]()
- 🐛: Không bắt buộc chọn giấy lưu trú và giấy lưu chuyển tuyến
- ☑:  https://github.com/dh-hos/dhg.hospitalregister/issues/65

## [v.3.24.0610.0]()
- 🐛: fix lỗi Kiểm tra dữ liệu thông tin bệnh nhân kiểm tra ô [CMND], trường hợp không có CMND được lưu lại
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/370
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0607.0]()
- ✨: Thêm kiểm tra trước khi lưu đối với CCCD phải có 9,12 ký tự số hoặc hộ chiếu 8 ký tự bắt đầu là chữ in hoa và 7 ký tự số ở sau
- 📕: Thêm hàm kiểm tra CCCD,hộ chiếu và kiểm tra toàn bộ chuỗi là ký tự số 
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/370
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
![](https://i.imgur.com/q4LLfU0.png)

## [v.3.24.0606.0]()
- 🐛: Fix lỗi mất logo
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/68

## [v.3.24.0516.5]()
- 🐛: Fix lỗi mất Logo
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/68

## [v.1.24.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F12412230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F12412230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F12412230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - PK Đông Tây: Nhận bệnh hiện thông báo bệnh nhân có giấy chuyển tuyến không khi nhận bệnh trái tuyến
- ✨: Bổ sung tham số `nhabbenh.traituyen` hỗ trợ tùy chọn bật `Thông báo bệnh nhân trái tuyến, có giấy chuyển viện không ?`
![](https://i.imgur.com/sr8UvNK.png)
![](https://i.imgur.com/Xocq42y.gif)
- ☑: https://github.com/dhhiswork/YeuCau/issues/61

## [v.1.24.1222.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F12412220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F12412220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalRegisterexe%2F12412220-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng trả kết quả xét nghiệm ung thư tế bào tử cung.
![image](https://github.com/user-attachments/assets/2dbb5f3e-e315-40e5-ae60-7a089e6c84ce)
![image](https://github.com/user-attachments/assets/2b972a7e-049a-4c2e-9b2a-7c186d1aacf9)
- ☑: https://github.com/dhhiswork/YeuCau/issues/37