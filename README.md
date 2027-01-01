# Tossy — bản dùng thử / trial builds

Tossy gửi file, thư mục, chữ và clipboard thẳng giữa các máy trong cùng mạng.
Không cloud, không tài khoản, không cần Internet (chỉ nút kiểm tra bản mới hỏi GitHub).

*Tossy sends files, folders, text and the clipboard straight between computers on
the same network. No cloud, no account, no Internet needed (only the
update button asks GitHub).*

Kho này chỉ chứa **bộ cài**. Tải ở [Releases](../../releases/latest).
*This repository holds the **installers** only. Get them from [Releases](../../releases/latest).*

## Tải bản nào / Which file

| Máy / Computer | Tệp / File |
|---|---|
| macOS 12+, chip Apple | `Tossy_<version>_aarch64.dmg` |
| Windows 10/11, Intel/AMD | `Tossy_<version>_x64-setup.exe` |
| Windows 11 trên ARM / on ARM | `Tossy_<version>_arm64-setup.exe` |
| Ubuntu 22.04+, Debian 12+ (x86-64) | `Tossy_<version>_amd64.deb` |
| Linux x86-64 khác / other | `Tossy_<version>_amd64.AppImage` |

Kiểm tệp tải về bằng `SHA256SUMS`. *Check a download against `SHA256SUMS`.*

## Bắt đầu / Getting started

1. Cài và mở Tossy trên cả hai máy, cùng một Wi-Fi hay router.
   *Install and open Tossy on both computers, on the same Wi-Fi or router.*
2. Khi hệ điều hành hỏi, **cho phép** Tossy dùng mạng nội bộ; nếu không, các máy
   không thấy nhau. *When asked, **allow** Tossy on the local network, or the
   computers cannot see each other.*
   Trên Windows, nếu Tossy báo bị tường lửa chặn, bấm **Allow Tossy**.
   *On Windows, if Tossy says the firewall blocks it, press **Allow Tossy**.*
3. Chọn máy, thả file vào, bấm Gửi. Máy kia phải bấm Chấp nhận.
   *Choose the device, drop files, press Send. The other side accepts.*

Gửi nhanh: đặt một phím tắt ở **Settings**, rồi bấm nó trong bất kỳ ứng dụng nào để
gửi thứ vừa copy. *Quick send: set a shortcut in **Settings**, then press it in any
app to send what you just copied.*

Không thấy máy kia? Nhập mã của nó (ở **Settings** máy kia) vào ô dưới danh sách
máy. *Device not listed? Type its code, shown in its **Settings**, under the
device list.*

Điện thoại không cần cài: vào mục **Browser**, quét mã QR.
*A phone needs no app: open **Browser** and scan the QR code.*

Đổi ngôn ngữ và theme ở **Settings**. *Language and theme are in **Settings**.*

## Cảnh báo khi mở lần đầu / First-run warnings

Các bộ cài **chưa được ký số**, nên lần đầu hệ điều hành sẽ cảnh báo.
*The installers are **not code-signed**, so your system warns the first time.*

- **Windows:** *More info → Run anyway*.
- **macOS:** kéo Tossy vào *Applications*, mở một lần, rồi vào *System Settings →
  Privacy & Security → Open Anyway*. *Drag it to Applications, open it once, then
  allow it there.*
- **Linux:** `sudo apt install ./Tossy_<version>_amd64.deb`, hoặc / or
  `chmod +x Tossy_*.AppImage && ./Tossy_*.AppImage`.

## Giới hạn đã biết / Known limits

- Mạng khách (quán cà phê, khách sạn) thường chặn các máy thấy nhau.
  *Guest networks often keep devices apart.*
- Chưa tự cập nhật: bấm **Check for updates** ở Settings, rồi tải và cài tay.
  *No automatic updates: press **Check for updates** in Settings, then download it.*
- Trên Linux dùng Wayland, clipboard không tự chia sẻ; gửi bằng tay được.
  *On Linux with Wayland the clipboard is not shared automatically; sending it by hand works.*
- AppImage cần vài thư viện đồ hoạ mà desktop Linux thường có sẵn; thiếu thì
  `sudo apt install libgles2 libegl1 libgbm1 libwayland-client0`.
  *The AppImage needs a few graphics libraries most Linux desktops already have.*
- Trên Windows, đóng Tossy trước khi gỡ cài đặt. *On Windows, quit Tossy before uninstalling it.*
- Tám bản dịch (trừ Anh, Việt) do AI dịch, chưa được người bản ngữ đọc lại.
  *Eight of the ten languages are AI-translated and not yet reviewed.*

## Góp ý / Feedback

Mở một [Issue](../../issues), kèm hệ điều hành và tệp đã cài.
*Open an [Issue](../../issues) with your system and the file you installed.*
