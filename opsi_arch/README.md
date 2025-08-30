# 🐧 Arch Linux Package Management Cheatsheet

Ringkasan perintah penting `pacman` (resmi Arch) dan AUR helper (`yay/paru`).

---

## 📦 Pacman (Repo Resmi Arch)

| Perintah             | Fungsi                                                                 |
|----------------------|------------------------------------------------------------------------|
| `pacman -S <pkg>`    | Install package dari repo resmi                                        |
| `pacman -Sy`         | Sync/update database package (update daftar repo aja, bukan sistem)    |
| `pacman -Syu`        | Update semua package di sistem (upgrade full)                          |
| `pacman -Su`         | Upgrade package yang outdated                                          |
| `pacman -Ss <pkg>`   | Search package di repositori resmi                                     |
| `pacman -Si <pkg>`   | Lihat detail info package (maintainer, size, depedensi, dll)           |
| `pacman -Sw <pkg>`   | Download package aja (tanpa install)                                   |
| `pacman -Sc`         | Bersihin cache package lama                                            |
| `pacman -Scc`        | Bersihin semua cache (lebih bersih, tapi hati-hati)                    |
| `pacman -R <pkg>`    | Hapus package (tanpa hapus dependensi yang nggak kepake)              |
| `pacman -Rs <pkg>`   | Hapus package + dependensi yang nggak dipakai                          |
| `pacman -Rns <pkg>`  | Hapus package + dependensi + config file                               |
| `pacman -Qi <pkg>`   | Info package yang udah terinstall                                      |
| `pacman -Qs <pkg>`   | Search package **yang udah terinstall**                                |

---

## 🌀 AUR Helper (contoh: `yay`, `paru`)

AUR helper nambahin **akses AUR + wrapper pacman**. Jadi bisa pake opsi pacman + fitur tambahan.

| Perintah              | Fungsi                                                                 |
|-----------------------|------------------------------------------------------------------------|
| `yay -S <pkg>`        | Install package (repo resmi / AUR kalau ada)                          |
| `yay -Ss <pkg>`       | Search di repo resmi **dan AUR**                                       |
| `yay -Si <pkg>`       | Info package dari repo resmi                                           |
| `yay -Sii <pkg>`      | Info package dari AUR                                                  |
| `yay -Sua`            | Update package **dari AUR**                                            |
| `yay -Syu`            | Update semua (repo resmi + AUR)                                       |
| `yay -Yc`             | Bersihin dependensi AUR yang sudah nggak dipake                        |
| `yay -Ps`             | Lihat ringkasan statistik penggunaan package                           |
| `yay -R <pkg>`        | Hapus package (sama kayak pacman)                                      |
| `yay -G <pkg>`        | Download PKGBUILD (AUR build script) tanpa install                     |

---

## ⚡ Bedanya Pacman vs AUR Helper
- `pacman` → cuma repo resmi Arch.
- `yay/paru` → repo resmi **+ AUR** (all in one).

---

## 📖 Tips
- Pakai `pacman -Syu` atau `yay -Syu` secara rutin buat update full.
- Kalau install dari AUR, cek dulu PKGBUILD dengan `yay -G <pkg>` buat keamanan.
- Gunakan `-Rns` untuk uninstall bersih.

---
