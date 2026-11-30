<p align="center">
  <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode"><img width=120px height=120px src="https://raw.githubusercontent.com/YomiHub-Project/Yomi-Logo/main/Yomi-Game%20Mode.png" alt="Yomi-Game Mod Launcher"></a>
  <img width=96px height=96px src="https://yomihub-project.github.io/Yomi-Website/game-mod/icons/gta5.png" alt="Grand Theft Auto V">
</p>

<h3 align="center">Grand-Theft-Auto-V-Mod-Tool-Yomi</h3>

<div align="center">

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![Extension](https://img.shields.io/badge/extension-gta5%201.0.0-blue.svg)](extension.json)
[![Launcher](https://img.shields.io/badge/launcher-%E2%89%A5%200.0.5-orange.svg)](https://github.com/YomiHub-Project/Yomi-Game-Mode/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

</div>

---

<p align="center"> Extension <b>Grand Theft Auto V</b> cho <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode">Yomi-Game Mod Launcher</a>: Quản lý mod hình ảnh/skin cho GTA V Legacy & Enhanced (chế độ chơi đơn): thay tệp có sao lưu/khôi phục, Skin Menu đổi biến thể, FOMOD, kiểm tra Script Hook V, khởi chạy ngoại tuyến (-scOfflineOnly).
    <br> Grand Theft Auto V extension for Yomi-Game Mod Launcher: Visual/skin mod manager for GTA V Legacy & Enhanced (Story Mode): file replacement with backup/restore, Skin Menu variants, FOMOD, Script Hook V check, offline launch (-scOfflineOnly).
</p>

## 📝 Mục lục / Table of Contents
- [Giới thiệu / About](#about)
- [Bắt đầu / Getting Started](#getting_started)
- [Sử dụng / Usage](#usage)
- [Kiểm thử / Running the tests](#tests)
- [Phát hành / Deployment](#deployment)
- [Xây dựng bằng / Built Using](#built_using)
- [Đóng góp / Contributing](#contributing)
- [Tác giả / Authors](#authors)
- [Ghi nhận / Acknowledgements](#acknowledgement)

## 🧐 Giới thiệu / About <a name = "about"></a>
Mỗi game trong Yomi-Game Mod Launcher là một *extension* (mô hình kho extension của Aniyomi / Mangayomi / Nekoyomi).
Kho này chỉ chứa tệp mô tả `extension.json` (dữ liệu, **không có mã thực thi**). Từ launcher **0.0.5**, extension **không còn được nhúng sẵn**: launcher đọc danh sách từ website [Yomi-Website / game-mod](https://yomihub-project.github.io/Yomi-Website/game-mod/) rồi tải `extension.json` từ kho này.

| | |
|---|---|
| Mã extension | `gta5` |
| Phiên bản | `1.0.0` (cần launcher ≥ `0.0.5`) |
| Kiểu mod | asset (thay tệp ở thư mục gốc game, FOMOD) |
| Tệp game | `PlayGTAV.exe`, `GTA5.exe`, `GTA5_Enhanced.exe` |
| Nguồn tìm mod | GameBanana (game id 4745); Nexus Mods (`gta5`); GTA5-Mods; ModDB, ModWorkshop (tìm toàn trang theo tên game) |

- Chỉ chế độ **chơi đơn**: khởi chạy mặc định với `-scOfflineOnly`; kiểm tra Script Hook V (dev-c.com, người dùng tự cài); **Skin Menu** đổi biến thể xe/nhân vật/vũ khí; trình cài **FOMOD**. Không có trainer, mod menu online hay tính năng gian lận.
- Chỉ hỗ trợ **mod hình ảnh/skin**. Không có bot, macro, chỉnh bộ nhớ, vượt anti-cheat hay gian lận.

## 🏁 Bắt đầu / Getting Started <a name = "getting_started"></a>
### Yêu cầu / Prerequisites
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode/releases/latest) ≥ `0.0.5` (Windows 7 SP1+ x86/x64, Windows 10+ ARM64, Linux qua Wine/Proton).
- Đã cài Grand Theft Auto V bản PC.

### Cài đặt / Installing
1. Mở launcher → **Cài đặt → Extension → Kho Extension** → chọn **Grand Theft Auto V** → **Cài đặt** (hoặc **Cài tất cả extension chính thức**).
2. Hoặc **Thêm Repo Extension** → dán `YomiHub-Project/Grand-Theft-Auto-V-Mod-Tool-Yomi` (hoặc link website `https://yomihub-project.github.io/Yomi-Website/game-mod/`).

Open the launcher → **Settings → Extensions → Extension catalog** → **Grand Theft Auto V** → **Install**, or **Add extension repo** → `YomiHub-Project/Grand-Theft-Auto-V-Mod-Tool-Yomi`.

## 🎈 Sử dụng / Usage <a name="usage"></a>
1. Chọn **Grand Theft Auto V** ở thanh bên → **Tự dò** hoặc **Chọn tệp game**.
2. **Nhập mod** (.zip/.7z/.rar/.tar/.gz/.xz/.cab/.iso, tệp chia phần, hoặc thư mục) hoặc **Tìm mod** trên các website ở trên.
3. Bật/tắt mod, preset, Mod Menu/Skin Menu (chỉ đổi skin), **Chạy game**.
4. Bật/tắt extension này: **Cài đặt → Extension** (game ẩn/hiện ở thanh bên, mod được giữ nguyên).

> ⚠️ Chỉ dùng mod ở chế độ chơi đơn. Không dùng mod trong GTA Online (vi phạm điều khoản, có thể bị khoá tài khoản).

## 🔧 Kiểm thử / Running the tests <a name = "tests"></a>
Launcher kiểm tra `extension.json` khi cài (JSON hợp lệ, `id` an toàn, tên exe không chứa đường dẫn, `assetRoot`/`pakSubdir` không thoát khỏi thư mục game, `minAppVersion`). Kiểm thử tự động: `YomiGameModLauncher.exe --selftest --exit --ext-dir <thư mục chứa extension.json>`.

## 🚀 Phát hành / Deployment <a name = "deployment"></a>
Sửa `extension.json` → tăng `version` → push lên `main` → cập nhật số phiên bản trong `game-mod/extensions.json` của [Yomi-Website](https://github.com/YomiHub-Project/Yomi-Website). Launcher hiện **"Có bản cập nhật"** trong Cài đặt → Extension.

## ⛏️ Xây dựng bằng / Built Using <a name = "built_using"></a>
- JSON (schema 1) — [Hướng dẫn tạo Extension](https://github.com/YomiHub-Project/Yomi-Game-Mode/blob/main/docs/EXTENSION_GUIDE.md)
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) — C++17 / Win32 native

## 🤝 Đóng góp / Contributing <a name = "contributing"></a>
Mở issue hoặc pull request. Mọi thay đổi phải giữ nguyên tắc: chỉ mod hình ảnh, không gian lận, không đóng gói tài sản thương hiệu.

## ✍️ Tác giả / Authors <a name = "authors"></a>
- [YomiHub-Project](https://github.com/YomiHub-Project) — Publisher: **Yomi-Project** (extension, manifest, launcher).
- Tác giả các dự án GitHub liên quan tới game này / Authors of the related GitHub projects:
  - [LukeRoss00/gta5-real-mod](https://github.com/LukeRoss00/gta5-real-mod) — tác giả **LukeRoss00**, giấy phép Không có LICENSE (tham khảo: mod hình ảnh, người dùng nhập)
  - [NarutoUA/gta5_fsr](https://github.com/NarutoUA/gta5_fsr) — tác giả **NarutoUA**, giấy phép MIT (tham khảo: ASI hình ảnh)
  - [FranklinClintonDev/gta-v-source-code-guide](https://github.com/FranklinClintonDev/gta-v-source-code-guide) — tác giả **FranklinClintonDev**, giấy phép Không có LICENSE (tham khảo)
  - [Guad/NativeUI](https://github.com/Guad/NativeUI) — tác giả **Guad**, giấy phép MIT (tham khảo)
- Danh sách đầy đủ (gồm trình quản lý mod, công cụ chung, phần mềm đi kèm, dự án không tích hợp và lý do): **[CREDITS.md](CREDITS.md)**.

## 🎉 Ghi nhận / Acknowledgements <a name = "acknowledgement"></a>
- Mô hình extension: aniyomiorg/aniyomi, kodjodevf/mangayomi, Seguaz/Nekoyomi. Quản lý mod: SpectrumQT/XXMI-Launcher, SilvVF/HoyoModManagerGo, jpbhatt21 & uyujkk/Integrated Mod Manager, Nexus-Mods/NexusMods.App.
- Tên, logo và nhãn hiệu game thuộc về chủ sở hữu tương ứng; dự án không liên kết với nhà phát hành.

## Giấy phép / License
GPL-3.0 — xem [LICENSE](LICENSE).
