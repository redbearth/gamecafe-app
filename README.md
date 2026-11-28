# GameCafe for Windows

ตัวติดตั้งแอป GameCafe สำหรับเช่าคอมแรงเล่นเกมจากที่บ้าน: https://joybox-green.vercel.app

ดาวน์โหลดรุ่นล่าสุดที่หน้า [Releases](../../releases/latest)

- **ลงได้โดยไม่ต้องใช้สิทธิ์แอดมิน** (ติดตั้งเฉพาะผู้ใช้คนนั้น) ถ้าเครื่องยังไม่มี Tailscale ตัวติดตั้งจะโหลดตัวติดตั้งทางการจาก pkgs.tailscale.com ตรวจ SHA-256 แล้วลงให้ Windows จะถามสิทธิ์ 1 ครั้ง
- **Windows protected your PC:** แอปยังไม่ได้เซ็นโค้ด ให้กด More info แล้วกด Run anyway
- **ตรวจไฟล์:** เทียบค่า SHA-256 ของไฟล์ที่โหลดกับที่ระบุในหน้า Release

## Third-party software

- **Moonlight-qt** 6.2.0 (GPLv3), included unmodified. Source: https://github.com/moonlight-stream/moonlight-qt/tree/v6.2.0 — the shop provides a copy of that source on request for at least three years.
- **Tailscale** is not included; setup downloads the official installer.
- **Electron** (MIT) and other open-source components listed in the app's license files.

This repository holds the installer only.
