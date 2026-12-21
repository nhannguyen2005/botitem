<div align="center">
  <img src="https://raw.githubusercontent.com/nhannguyen2005/botitem/main/LogoStudio.png" alt="TigoStudio" width="380">
  <h1>TIGO BOT ITEM — v2</h1>
  <p><strong>Hệ thống quản lý & bán vật phẩm tự động Ngọc Rồng Online siêu nhẹ (Headless)</strong></p>
  <p><em>Phát triển bởi TigoStudio</em></p>
  <p>
    <img src="https://img.shields.io/badge/Version-v2.0-2563EB?style=flat-square" alt="Version v2.0">
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows">
    <img src="https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?style=flat-square" alt=".NET Framework 4.8">
    <img src="https://img.shields.io/badge/Mode-Headless%20%2F%20Lightweight-16A34A?style=flat-square" alt="Headless Mode">
    <img src="https://img.shields.io/badge/License-TGS--RSA256-F59E0B?style=flat-square" alt="License">
  </p>
</div>

---

## Tổng quan

**TIGO BOT ITEM v2** là bộ công cụ thương mại gồm bảng điều khiển **AutoManager** và game client siêu nhẹ **Bot.exe**, cho phép vận hành đồng thời nhiều tài khoản bán item & bơm hàng ở chế độ chạy ẩn (**Headless**) không mở cửa sổ game.

Bản phát hành **v2** đã được **làm rối mã nguồn (ConfuserNext)**, tích hợp **xác thực bản quyền theo Mã máy (RSA-SHA256)** và tự động đồng bộ toàn bộ cấu hình qua **IPC cục bộ**.

---

## Tính năng nổi bật

| Nhóm tính năng | Chi tiết |
| --- | --- |
| **Chạy ẩn siêu nhẹ (Headless)** | Chạy `Bot.exe` nền (`-batchmode -nographics`), tắt render đồ họa & âm thanh, tối ưu CPU/RAM để mở nhiều tài khoản cùng lúc. Hỗ trợ điều chỉnh FPS và bật/tắt chế độ nhẹ ngay trong `AutoManager`. |
| **Bán Item tự động** | Hỗ trợ bảng giá đa mặt hàng trên từng tài khoản, thanh toán bằng **Thỏi vàng (ID `457`)** hoặc **Vàng** (máy chủ 15), tự động khớp bội số giá & số lượng, chống giao dịch thiếu/0 vàng và tự chặn phá giao dịch. |
| **Tự động bơm hàng & chuyển thỏi vàng** | Phân nhóm `Acc bán item` / `Acc buff item`; tự ghép cặp cùng máy chủ, tự kế thừa bảng giá cho acc bơm, tự di chuyển lại gần đối tác trước khi mời giao dịch, bơm linh hoạt theo số lượng tồn thực tế và tự chuyển thỏi vàng sang acc phụ khi đầy. |
| **AutoMap & GoBack** | Đọc trực tiếp **Map / Khu / tọa độ X, Y** từ nhân vật đang online (`GET`), lưu độc lập theo từng tài khoản và tự động quay về đúng vị trí (`GOBACK`). |
| **AutoChat thông minh** | Tùy chỉnh tên bot, danh sách vật phẩm, mẫu nội dung, thông tin liên hệ, hậu tố nhận diện `#TG-X`, giãn cách mặc định an toàn và tự động quản lý/xóa bạn bè AutoChat sau 48 giờ. |
| **Tự động giải Captcha** | Tab **FPS / Captcha** cho phép nhập API Key, kiểm tra kết nối trực tiếp (`Check API`) và đồng bộ tức thời xuống mọi phiên `Bot.exe`. |
| **Thống kê & Lịch sử giao dịch** | Theo dõi ngọc xanh, ngọc hồng, vàng, thỏi vàng, tồn kho từng bot & tổng hợp; ghi lại chi tiết lịch sử giao dịch thành công, từ chối và lý do hủy (`Lịch sử GD`). |
| **Kết nối mạng ổn định** | Tích hợp **Cloudflare DNS (`1.1.1.1` / `1.0.0.1`)** và `TCP_NODELAY` giúp kết nối máy chủ ổn định hơn; tự động liên kết IPC mặc định giữa `Bot.exe` và `AutoManager.exe`. |
| **Bảo vệ bản quyền & mã nguồn** | Kích hoạt theo **Mã máy (`TGS-XXXXXXXX`)** bằng chữ ký số **RSA-SHA256** (`TGSKEY-...`), hỗ trợ tùy chọn kiểm tra **Online API**. Các tệp thực thi phát hành đã được bảo vệ bằng ConfuserNext. |

---

## Cấu trúc thư mục bản phát hành (v2)

```text
BotItem/
├─ AutoManager.exe          # Giao diện điều khiển chính (đã làm rối mã)
├─ AutoManager.exe.config   # Cấu hình runtime .NET Framework
├─ Bot.exe                  # Game client siêu nhẹ hỗ trợ chạy ẩn Headless
├─ Bot_Data/                # Dữ liệu Unity & Assembly-CSharp.dll (đã làm rối mã)
├─ Guna.UI2.dll             # Thư viện giao diện WinForms
├─ LogoStudio.png           # Logo thương hiệu TigoStudio
├─ logo.ico                 # Biểu tượng ứng dụng
└─ README.md                # Tài liệu hướng dẫn
```

> Thư mục `Data/` (chứa cấu hình tài khoản, bảng giá, tọa độ Map/GoBack, lịch sử giao dịch và tệp kích hoạt `tigo_license.xml`) sẽ được **tự động tạo** ngay lần chạy đầu tiên.

---

## Yêu cầu hệ thống

- Hệ điều hành: **Windows 10 / 11** (64-bit) — hỗ trợ tương thích Windows 7/8 có sẵn .NET 4.8.
- Runtime: **.NET Framework 4.8** trở lên.
- Giữ nguyên đầy đủ cấu trúc thư mục và các tệp `.dll` đi kèm, **không** tách riêng `AutoManager.exe` hoặc `Bot.exe`.
- Kết nối Internet để đăng nhập game, kiểm tra API Captcha và kích hoạt bản quyền (nếu dùng Online API).

---

## Cài đặt & khởi chạy

### Cách 1: Tải trực tiếp từ repository
1. Truy cập [github.com/nhannguyen2005/botitem](https://github.com/nhannguyen2005/botitem).
2. Chọn **Code → Download ZIP** (hoặc tải bản cài đặt `TIGO_BotItem_Setup.exe` nếu có trong mục Releases).
3. Giải nén toàn bộ vào một thư mục cố định (ví dụ: `C:\TigoBotItem`).
4. Chạy **`AutoManager.exe`** (không cần mở trực tiếp `Bot.exe`).

### Kích hoạt bản quyền lần đầu
1. Khi mở **`AutoManager.exe`** lần đầu, hộp thoại **Kích hoạt bản quyền** sẽ hiển thị **Mã máy** dạng `TGS-XXXXXXXX`.
2. Nhấn **Sao chép** và gửi Mã máy cho Admin qua Zalo hoặc Facebook bên dưới.
3. Dán key **`TGSKEY-...`** nhận được vào ô **Key kích hoạt** (để trống ô *URL API Online* nếu dùng key Offline) rồi nhấn **Kích hoạt**.
4. Bản quyền sau khi kích hoạt được lưu tại `Data\tigo_license.xml` và hiển thị tại thanh footer `CLIENT:`.

---

## Hướng dẫn sử dụng nhanh

1. **Thêm tài khoản**: Chọn tab **`Acc bán item`** hoặc **`Acc buff item`**, nhập tài khoản / mật khẩu / server rồi nhấn **Thêm**.
2. **Thiết lập bảng giá (Acc bán)**: Mở tab **`Bán Item`**, nhập ID vật phẩm (có thể dùng nút **`Tra ID`**), đơn giá, số lượng, hình thức thanh toán (`Thỏi vàng` hoặc `Vàng`), ngưỡng bơm lại (`Bơm item khi dưới` → `Bơm tới`), sau đó nhấn **Thêm** và **Lưu**.
3. **Ghép acc bơm / acc phụ**: Điền tên nhân vật acc bơm vào ô tương ứng trên acc bán; hệ thống sẽ **tự động ghép cặp và kế thừa bảng giá** cho `Acc buff item` cùng máy chủ.
4. **Cài đặt vị trí đứng**: Mở tab **`Map / GoBack`**, nhấn **`GET`** khi nhân vật đã vào đúng chỗ (hoặc nhập tay Map/Khu/X/Y) và lưu lại.
5. **Khởi chạy nhiều bot**: Tích chọn các tài khoản cần chạy, giữ bật **`Chạy ẩn`** (Headless) rồi nhấn **`Mở Bot`**. Theo dõi trạng thái thời gian thực tại cột **Nhân vật**, **Chi tiết hoạt động**, nút **`Thống Kê`** và tab **`Lịch sử GD`**.
6. **Captcha & hiệu năng**: Vào tab **`FPS / Captcha`** để nhập API Key, nhấn **`Check API`** xác nhận kết nối và điều chỉnh giới hạn FPS phù hợp.

---

## Một số ID vật phẩm phổ biến

| ID | Tên vật phẩm | ID | Tên vật phẩm |
| :---: | --- | :---: | --- |
| `381` | Cuồng nộ | `442` | Sao pha lê hút KI |
| `382` | Bổ huyết | `443` | Sao pha lê phản sát thương |
| `383` | Bổ khí | `446` | Sao pha lê vàng |
| `384` | Giáp xên | `447` | Sao pha lê TNSM |
| `441` | Sao pha lê hút máu | `457` | Thỏi vàng (đơn vị thanh toán) |
| `16` | Ngọc rồng 3 sao | — | Dùng nút **`Tra ID`** trong app để xem thêm |

---

## Xử lý sự cố thường gặp

| Tình huống | Cách khắc phục |
| --- | --- |
| **Không mở được app / thiếu DLL** | Giải nén đầy đủ cả thư mục, không chạy trực tiếp trong file ZIP và không xóa `Guna.UI2.dll` hoặc `Bot_Data/`. |
| **Bot không kết nối IPC với AutoManager** | Đóng mọi bản `AutoManager.exe` / `Bot.exe` cũ còn chạy ngầm (tránh trùng cổng `47650`), sau đó mở lại `AutoManager.exe` mới nhất. |
| **Bot không bơm item** | Đảm bảo cả acc bán và acc bơm đã đăng nhập cùng máy chủ, cùng Map/Khu, đúng tên nhân vật ở ô **ID bơm** và acc bơm thực sự còn đúng ID vật phẩm trong hành trang. |
| **Key kích hoạt báo không hợp lệ** | Kiểm tra đã sao chép đúng **Mã máy (`TGS-...`)** trên máy hiện tại, không thừa khoảng trắng khi dán `TGSKEY-...` và liên hệ Admin cấp lại nếu đổi máy. |
| **Windows Defender cảnh báo** | Phần mềm đã được làm rối mã để bảo vệ bản quyền; xác minh tải đúng từ repo chính thức của TigoStudio trước khi cho phép chạy. |

---

## Liên hệ & Hỗ trợ

- **Zalo**: [0392266051](https://zalo.me/0392266051)
- **Facebook**: [TigoDev](https://www.facebook.com/TigoDev)
- **Repository**: [github.com/nhannguyen2005/botitem](https://github.com/nhannguyen2005/botitem)

> **Cảnh báo bảo mật:** Chỉ nhận key bản quyền qua kênh chính thức của TigoStudio. Không chia sẻ `tigo_license.xml`, mật khẩu game hoặc API Key Captcha lên GitHub hay hội nhóm công cộng.

---

## Bản quyền

© **TigoStudio** — Phần mềm **TIGO BOT ITEM v2**. Người dùng vui lòng không bẻ khóa, chia sẻ key hoặc tái phân phối trái phép.

<div align="center">
  <img src="https://raw.githubusercontent.com/nhannguyen2005/botitem/main/LogoStudio.png" alt="TigoStudio" width="160">
  <p><strong>TigoStudio</strong></p>
</div>
