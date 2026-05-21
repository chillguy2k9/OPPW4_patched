# One Piece: Pirate Warriors 4 - Intel iGPU & Intel Arc Whitelist Bypass Fix

[Tiếng Việt bên dưới]

A native assembly patch to bypass the strict GPU whitelist in **One Piece: Pirate Warriors 4** (specifically tested on version 1.0.8.6). 

Unlike DXVK (which translates DirectX to Vulkan and often causes terrible shader compilation stutters or crashes on Intel drivers), this is a **native DirectX 11 patch** that forces the game to accept your Intel graphics card.

---

## 🌟 Why this exists?
The Koei Tecmo game engine uses an aggressive hardware whitelist that only accepts **NVIDIA (0x10DE)** or **AMD (0x1002)** graphics cards [1.3.7]. If you are running an Intel iGPU (or even a powerful Intel Arc dGPU) with Vendor ID **0x8086**, the game immediately throws the **`8001-0013`** error and crashes [1.2.6, 1.3.7].

This patch overwrites the NVIDIA check instruction with `xor eax, eax` (and NOPs) during the first adapter enumeration loop, tricking the game into accepting your Intel GPU as a valid adapter.

## 🚀 How to Install
1. Go to the latest release or download the `.rar` file from this repository.
2. Go to your game installation folder (where `OPPW4.exe` is located).
3. **Backup** your original `OPPW4.exe` (e.g., rename it to `OPPW4.exe.bak`).
4. Extract the patched `OPPW4.exe` from the downloaded archive and place it in the game folder.
5. Run the game natively on DirectX 11!

---

## 🌟 Giới thiệu bản vá
Bản vá mã nguồn (Assembly Patch) giúp vượt qua bộ lọc card đồ họa nghiêm ngặt của game **One Piece: Pirate Warriors 4** (Đã thử nghiệm hoạt động tốt trên phiên bản 1.0.8.6).

**Ưu điểm vượt trội so với DXVK:** DXVK bắt buộc phải dịch lệnh sang Vulkan, gây ra hiện tượng khựng hình (stutter/lag) liên tục do nạp shader cache trên driver Intel. Bản vá này chạy trực tiếp trên **DirectX 11 gốc (Native)** của máy nên cực kỳ mượt mà và ổn định.

## 🔍 Nguyên nhân lỗi gốc
Engine của Koei Tecmo thiết lập một danh sách trắng (Whitelist) chỉ cho phép card của hãng **NVIDIA (0x10DE)** hoặc **AMD (0x1002)** chạy game [1.3.7]. Nếu bạn dùng card Intel onboard (iGPU) hoặc card rời Intel Arc (Vendor ID **0x8086**), game sẽ báo lỗi **`8001-0013`** và văng ra ngoài [1.2.6, 1.3.7].

Bản vá này ghi đè lệnh so sánh card NVIDIA thành lệnh `xor eax, eax` ngay ở vòng lặp đầu tiên, ép game nhận diện card Intel của bạn là card hợp lệ để khởi động.

## 🛠️ Hướng dẫn cài đặt
1. Tải file `.rar` chứa file đã patch từ repository này về máy.
2. Tìm đến thư mục cài đặt game (nơi chứa file `OPPW4.exe`).
3. **Sao lưu (Backup)** file `OPPW4.exe` gốc của bạn đề phòng lỗi (ví dụ đổi tên thành `OPPW4.exe.bak`).
4. Giải nén và chép đè file `OPPW4.exe` đã được patch vào thư mục game.
5. Mở game và tận hưởng trải nghiệm mượt mà!

---

## 📝 Technical Details (Dành cho nhà phát triển)
- **Target Address (for v1.0.8.6):** `00007FF7EB5EC157`
- **Original Bytes:** `3D DE 10 00 00` (`cmp eax, 10DE` - NVIDIA Vendor ID check)
- **Patched Bytes:** `31 C0 90 90 90` (`xor eax, eax` + `nop` + `nop` + `nop`)
- **Impact:** Forces the Zero Flag (ZF) to 1 on the first loop, preventing the `jne` (Jump if Not Equal) to the error handler from being taken, effectively selecting the valid Intel adapter.

## ⚠️ Disclaimer / Miễn trừ trách nhiệm
*This patch is provided as-is for hardware compatibility and personal educational purposes only. Use at your own risk.*
