<div align="center">
  <img src="https://raw.githubusercontent.com/nhannguyen2005/botitem/main/LogoStudio.png" alt="TigoStudio Logo" width="360">
  <h1>TIGO BOT ITEM</h1>
  <p><strong>Hệ thống quản lý &amp; giao dịch bán vật phẩm Ngọc Rồng Online đa tài khoản chế độ Headless</strong></p>
  <p><em>Phát triển bởi TigoStudio</em></p>
  <p>
    <img src="https://img.shields.io/badge/Release-v2.0-2563EB?style=flat-square" alt="Release v2.0">
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-0F172A?style=flat-square&logo=windows&logoColor=white" alt="Windows 10/11">
    <img src="https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?style=flat-square" alt=".NET Framework 4.8">
    <img src="https://img.shields.io/badge/Client-Headless%20%2F%20Lightweight-16A34A?style=flat-square" alt="Headless Client">
    <img src="https://img.shields.io/badge/Updater-Auto%20Sync-7C3AED?style=flat-square" alt="Auto Updater">
    <img src="https://img.shields.io/badge/License-RSA--SHA256-F59E0B?style=flat-square" alt="License Protection">
  </p>
</div>

---

## Tổng quan

**TIGO BOT ITEM** là bộ công cụ thương mại gồm trình điều khiển tập trung **AutoManager**, game client siêu nhẹ **Bot.exe**, và trình cập nhật tự động **Update.exe**. Hệ thống cho phép vận hành đồng thời nhiều tài khoản bán item và bơm hàng ở chế độ chạy ẩn (**Headless**) không hiển thị cửa sổ game, đồng bộ toàn bộ cấu hình và trạng thái theo thời gian thực qua **IPC cục bộ**.

Bản phát hành hiện tại đã tối ưu tài nguyên cho đa tab/đa tài khoản, hợp nhất tính năng rao bán trực tiếp trong tab **Bán Item**, bổ sung **Update.exe** và bảo vệ tệp thực thi bằng **ConfuserNext** cùng xác thực bản quyền theo **Mã máy (RSA-SHA256)**.

---

## Tính năng chính

| Phân hệ | Mô tả chi tiết |
| --- | --- |
| **Chạy ẩn siêu nhẹ (Headless)** | Chạy `Bot.exe` nền (`-batchmode -nographics`), loại bỏ render đồ họa, hình nền, hiệu ứng và âm thanh thừa để giảm tối đa CPU/RAM khi mở nhiều tài khoản cùng lúc. Hỗ trợ tùy chỉnh giới hạn **FPS** và bật/tắt chế độ nhẹ ngay trên giao diện. |
| **Bán Item tự động** | Hỗ trợ bảng giá đa mặt hàng theo từng tài khoản (`ID`, `Tên item`, `Giá`, `Số lượng`, thanh toán bằng **Thỏi vàng ID `457`** hoặc **Vàng** ở server 15). Tự khớp bội số giao dịch, kiểm tra khóa đối tác và **chặn phá giao dịch** khi không bỏ vàng hoặc treo quá 60 giây. |
| **Chat bán tích hợp (AutoChat)** | Gắn trực tiếp trong tab **Bán Item** (`Chat bán:` + công tắc **`Bật AutoChat (delay 3s)`**). Hỗ trợ rao nhiều dòng xoay vòng từ bảng giá qua các token `*`, `@`, `$`, `#`, tự gắn hậu tố `#TG-X`, giới hạn 80 ký tự chuẩn game và giãn cách tối thiểu 3 giây/lần. |
| **Bơm hàng &amp; chuyển thỏi vàng** | Phân tách **`Acc bán item`** và **`Acc buff item`**; tự động ghép cặp theo máy chủ, kế thừa bảng giá cho acc bơm, tự tiến lại gần khi hết ngưỡng **`Bơm dưới`** → **`Bơm tới`**, và tự động chuyển thỏi vàng sang **ID acc phụ** khi đầy. |
| **AutoMap &amp; GoBack** | Đọc trực tiếp **Map / Khu / tọa độ X, Y** từ nhân vật đang online (`GET`), lưu cấu hình độc lập từng tài khoản và tự quay lại đúng vị trí (`GOBACK` / `Dừng`). |
| **Tự động giải Captcha** | Tab **FPS / Captcha** cho phép cấu hình `Server API`, nhập `API Key`, kiểm tra kết nối nhanh (`Check API`) và đồng bộ xuống toàn bộ phiên `Bot.exe`. |
| **Thống kê &amp; Lịch sử giao dịch** | Cửa sổ **Thống Kê** hiển thị ngọc xanh, ngọc hồng, vàng, thỏi vàng, tồn kho item và tổng hợp toàn dàn bot; tab **Lịch sử GD** lưu lại mọi phiên giao dịch, từ chối và lý do hủy. |
| **Cập nhật tự động (`Update.exe`)** | Tự động kiểm tra phiên bản mới, tải gói cập nhật, xác minh toàn vẹn, sao lưu/khôi phục an toàn khi có lỗi và **giữ nguyên thư mục `Data/`** của người dùng. |
| **Kết nối &amp; Bản quyền** | Hỗ trợ Cloudflare DNS (`1.1.1.1` / `1.0.0.1`), `TCP_NODELAY`, kết nối IPC tự động (`47650`) và kích hoạt khóa máy vĩnh viễn theo **Mã máy (`TGS-...`)** bằng chữ ký số **RSA-SHA256**. |

---

## Cấu trúc thư mục phát hành

```text
TigoBotItem/
├─ AutoManager.exe          # Trình quản lý đa tài khoản & cấu hình BOT
├─ AutoManager.exe.config   # Cấu hình runtime .NET Framework 4.8
├─ Bot.exe                  # Game client siêu nhẹ hỗ trợ chạy ẩn Headless
├─ Bot_Data/                # Tài nguyên Unity & Assembly-CSharp.dll (đã làm rối mã)
├─ Guna.UI2.dll             # Thư viện giao diện WinForms
├─ Update.exe               # Trình cập nhật tự động TIGO UPDATER
├─ Update.exe.config        # Cấu hình runtime cho Update.exe
├─ LogoStudio.png           # Biểu trưng TigoStudio
├─ logo.ico                 # Biểu tượng ứng dụng
└─ README.md                # Tài liệu hướng dẫn
```

> [!NOTE]
> Thư mục `Data/` (lưu danh sách tài khoản `tigo_qltk_config.xml`, bản quyền `tigo_license.xml`, tọa độ `tigo_map_*.dat`, cấu hình Captcha và lịch sử giao dịch) được tạo tự động ở lần chạy đầu tiên và luôn được bảo vệ khi cập nhật bằng `Update.exe`.

---

## Yêu cầu &amp; Cài đặt

### Yêu cầu hệ thống
- **Hệ điều hành:** Windows 10 / Windows 11 (64-bit).
- **Runtime:** [.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48) trở lên.
- **Lưu ý thư mục:** Giải nén nguyên vẹn toàn bộ thư mục vào một đường dẫn cố định (ví dụ `C:\TigoBotItem`); không chạy trực tiếp trong file nén và không tách rời `AutoManager.exe`, `Bot.exe`, `Guna.UI2.dll` hoặc `Bot_Data/`.

### Cài đặt mới &amp; Cập nhật
1. Truy cập mục [**Releases**](https://github.com/nhannguyen2005/botitem/releases) trên repository và tải tệp **`Setup.exe`** mới nhất (hoặc dùng **Code → Download ZIP** và giải nén toàn bộ).
2. Chạy **`Setup.exe`** để tự động cài đặt hoàn chỉnh bộ công cụ, sau đó mở **`AutoManager.exe`**.
3. Khi có bản vá hoặc tính năng mới, mở **`Update.exe`** trong thư mục cài đặt để tự kiểm tra, tải và cập nhật mà không làm mất thư mục `Data/`.

### Kích hoạt bản quyền lần đầu
1. Ở lần chạy đầu tiên, hộp thoại **Kích hoạt bản quyền** sẽ hiển thị **Mã máy** dạng `TGS-XXXXXXXX`.
2. Nhấn **Sao chép** và gửi Mã máy cho Admin để nhận chuỗi key **`TGSKEY-...`**.
3. Dán key vào ô **Key kích hoạt** (để trống ô *URL API Online* nếu dùng key Offline) rồi nhấn **Kích hoạt**.
4. Khi kích hoạt thành công, thông tin khách hàng hiển thị ở thanh footer **`CLIENT:`** và được lưu tại `Data\tigo_license.xml`.

---

## Hướng dẫn sử dụng nhanh

1. **Thêm &amp; phân loại tài khoản:** Chọn nhóm **`Acc bán item`** hoặc **`Acc buff item`**, nhập tài khoản, mật khẩu, server (và proxy nếu có) rồi nhấn **Thêm**.
2. **Thiết lập bảng giá (Tab `Bán Item`):**
   - Nhập `ID item` (hoặc nhấn **`Tra ID`** trên thanh tiêu đề để chọn nhanh kèm ảnh), `Tên item`, `Giá`, `Số lượng`, chọn thanh toán **Vàng** / **Thỏi vàng**, ngưỡng **`Bơm dưới`** → **`Bơm tới`**, sau đó nhấn **Thêm**.
   - Điền **`ID bơm`** (tên nhân vật/ID acc bơm) và **`ID acc phụ`** nếu cần chuyển thỏi vàng tự động.
3. **Bật Chat bán (trong tab `Bán Item`):**
   - Soạn nội dung tại ô **`Chat bán:`** (mỗi dòng 1 mẫu nếu muốn xoay vòng) bằng các ký tự thay thế:
     - `*`: Tên item trong bảng giá
     - `@`: Giá bán (tự rút gọn khi dùng mẫu `@ tv` hoặc `@ vàng`)
     - `$`: Số lượng mỗi lượt bán
     - `#`: Số lượng tồn trong hành trang
   - Ví dụ mặc định: `x90 * giá @ tv`
   - Tích **`Bật AutoChat (delay 3s)`** rồi nhấn **`Lưu & Đồng bộ`** (hoặc **`Áp dụng tất cả`** cho cả nhóm cùng vai trò).
4. **Cài đặt vị trí (Tab `Map / GoBack`):** Khi nhân vật đã đứng đúng chỗ, nhấn **`GET`** để lấy Map/Khu/X/Y thực tế từ nhân vật hoặc nhập tay, tích dùng tọa độ nếu cần và thử **`GOBACK`**.
5. **Khởi chạy nhiều bot:** Tích chọn các tài khoản trong bảng, giữ bật **`Chạy ẩn`** (hoặc bỏ tích nếu muốn hiện cửa sổ game) rồi nhấn **`Mở Bot`**. Theo dõi dữ liệu ở cột **Nhân vật**, **Chi tiết hoạt động**, nút **`Thống Kê`** và tab **`Lịch sử GD`**.
6. **Tối ưu hiệu năng &amp; Captcha (Tab `FPS / Captcha`):** Nhập API Key giải Captcha, bấm **`Check API`** để kiểm tra, điều chỉnh **Chế độ nhẹ** và **FPS** rồi lưu.

---

## Bảng tra nhanh ID vật phẩm

| ID | Tên vật phẩm | ID | Tên vật phẩm |
| :---: | --- | :---: | --- |
| `381` | Cuồng nộ | `442` | Sao pha lê hút KI |
| `382` | Bổ huyết | `443` | Sao pha lê phản sát thương |
| `383` | Bổ khí | `446` | Sao pha lê vàng |
| `384` | Giáp xên | `447` | Sao pha lê TNSM |
| `441` | Sao pha lê hút máu | `457` | Thỏi vàng (thanh toán) |
| `16` | Ngọc rồng 3 sao | — | Dùng nút **`Tra ID`** để tìm thêm |

---

## Xử lý sự cố thường gặp

| Triệu chứng | Nguyên nhân &amp; Cách xử lý |
| --- | --- |
| **App báo thiếu DLL / không mở được** | Giải nén đầy đủ cả thư mục, kiểm tra còn đủ `Guna.UI2.dll`, `Bot_Data/` và cài đủ **.NET Framework 4.8**. |
| **Bot không kết nối IPC với AutoManager** | Đảm bảo chỉ chạy một tiến trình `AutoManager.exe` (tránh xung đột cổng mặc định `47650`), đóng các tiến trình `Bot.exe` treo cũ rồi bấm **`Mở Bot`** lại. |
| **Bot không chat rao bán** | Kiểm tra đã tích **`Bật AutoChat (delay 3s)`** trong tab **`Bán Item`**, nhấn **`Lưu & Đồng bộ`**, và đảm bảo tài khoản đã vào map (`charID > 0`, `mapID >= 0`). |
| **Bot không tự bơm item** | Xác nhận `Acc bán` và `Acc buff` cùng máy chủ, đứng cùng Map/Khu, nhập đúng tên nhân vật ở **`ID bơm`** và acc bơm còn đủ item trong hành trang. |
| **Báo key không hợp lệ / bị hỏi lại key** | Kiểm tra đúng **Mã máy (`TGS-...`)** trên máy hiện tại, không copy thừa khoảng trắng ở `TGSKEY-...` và không xóa tệp `Data\tigo_license.xml`. |
| **Windows Defender chặn file thực thi** | Các file phát hành đã được làm rối mã để bảo vệ bản quyền; chỉ cho phép chạy khi tải từ nguồn chính thức của **TigoStudio**. |

---

## Liên hệ &amp; Bản quyền

- **Zalo:** [0392266051](https://zalo.me/0392266051)
- **Facebook:** [TigoDev](https://www.facebook.com/TigoDev)
- **Repository:** [github.com/nhannguyen2005/botitem](https://github.com/nhannguyen2005/botitem)

> [!CAUTION]
> Tuyệt đối không đăng công khai hoặc chia sẻ `Data\tigo_license.xml`, `Data\tigo_qltk_config.xml`, mật khẩu tài khoản game hay API Key Captcha lên Internet.

---

<div align="center">
  <img src="https://raw.githubusercontent.com/nhannguyen2005/botitem/main/LogoStudio.png" alt="TigoStudio" width="150">
  <p><strong>&copy; TigoStudio &mdash; TIGO BOT ITEM</strong></p>
</div>
