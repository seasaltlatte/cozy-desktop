# Cozy Desktop

Desktop Windows yang hidup: padang bunga pastel dengan Boy dan Pio, plus widget jam, cuaca, quote, kalender, pomodoro, musik, tugas, dan folder kuliah.

## Isi repository

| Folder | Isi |
|---|---|
| `mockup/` | Mockup HTML yang sudah disetujui. `index.html` adalah versi terbaru, `index.v1.html` versi pertama |
| `STYLE.md` | Spesifikasi gaya: warna, font, material kertas dan kaca, scene, gerak, performa |
| `assets/cats/` | Gambar Boy dan Pio per bagian tubuh dan animasi Rive `cats.riv` |
| `rive/cats/` | Sumber animasi Rive (RML) untuk Rive CLI |
| `assets/background/` | Panduan prompt background AI (tidak dipakai, background dibuat dengan kode) |

## Melihat mockup

Mockup perlu dibuka lewat server lokal, karena memuat `cats.riv`. Dari folder di atas repository ini:

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Lalu buka `http://localhost:8765/cozy-desktop/mockup/index.html`.

## Rencana

1. Kerangka aplikasi Electron: jendela di belakang semua jendela lain, menyala otomatis, ikon tray, hemat daya.
2. Data asli: musik (kontrol media Windows), tugas & pengingat lokal, cuaca, pomodoro, folder, kalender.
3. Pengaturan dan installer.
4. Nanti: sinkron Apple Reminders/Calendar, Boy dan Pio bisa berjalan.
