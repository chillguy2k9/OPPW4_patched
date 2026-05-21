# One Piece: Pirate Warriors 4 - Intel iGPU & Intel Arc Whitelist Bypass Fix

A native assembly patch to bypass the strict GPU whitelist in **One Piece: Pirate Warriors 4** (specifically tested on version 1.0.8.6). 

Unlike DXVK (which translates DirectX to Vulkan and often causes terrible shader compilation stutters or crashes on Intel drivers), this is a **native DirectX 11 patch** that forces the game to accept your Intel graphics card.

---

## 🌟 Why This Exists
The Koei Tecmo game engine uses an aggressive hardware whitelist that only accepts **NVIDIA (0x10DE)** or **AMD (0x1002)** graphics cards [1.3.7]. If you are running an Intel iGPU (or even a powerful Intel Arc dGPU) with Vendor ID **0x8086**, the game immediately throws the **`8001-0013`** error and crashes [1.2.6, 1.3.7].

This patch overwrites the NVIDIA check instruction with `xor eax, eax` (and NOPs) during the first adapter enumeration loop, tricking the game into accepting your Intel GPU as a valid adapter.

---

## 🚀 How to Install
1. Go to the latest release or download the `.rar` file from this repository.
2. Navigate to your game installation folder (where `OPPW4.exe` is located).
3. **Backup** your original `OPPW4.exe` (e.g., rename it to `OPPW4.exe.bak`).
4. Extract the patched `OPPW4.exe` from the downloaded archive and place it in the game folder.
5. Run the game natively on DirectX 11!

---

## 📝 Technical Details
- **Target Address (for v1.0.8.6):** `00007FF7EB5EC157`
- **Original Instruction:** `cmp eax, 10DE` (Checking for NVIDIA Vendor ID) -> Bytes: `3D DE 10 00 00`
- **Patched Instruction:** `xor eax, eax` + `nop` + `nop` + `nop` -> Bytes: `31 C0 90 90 90`
- **Logic:** Forces the Zero Flag (ZF) to 1 on the first loop, preventing the `jne` (Jump if Not Equal) to the error handler from being taken, effectively selecting the valid Intel adapter.

---

## ⚠️ Disclaimer
*This patch is provided as-is for hardware compatibility and personal educational purposes only. Use at your own risk.*
