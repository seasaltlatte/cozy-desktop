# Boy dan Pio di Rive

Animasi kucing dibuat dengan Rive CLI. Sumbernya ada di `rive/cats/`, dan hasil build-nya menjadi `assets/cats/cats.riv`.

## Isi project `rive/cats/`

| File | Isi |
|---|---|
| `boy.rml` | Artboard `Boy`: gambar (dari `boy-rig.svg`), animasi, dan state machine `Cat` |
| `pio.rml` | Artboard `Pio`: sama, versi rebahan |
| `viewmodel.rml` | View model `Cat`, yang diisi oleh aplikasi desktop |
| `rive.yaml` | Nama project dan folder output (`../../assets/cats`) |

## Yang dikendalikan aplikasi (view model `Cat`)

| Properti | Jenis | Diisi dengan |
|---|---|---|
| `lookX` | Number 0–100, 50 = lurus | posisi kursor kiri–kanan relatif ke kucing |
| `lookY` | Number 0–100, 50 = lurus | posisi kursor atas–bawah relatif ke kucing |
| `pet` | Trigger | ditembakkan saat kucing diklik |
| `sleepy` | Boolean | `true` saat malam atau saat sesi fokus pomodoro berjalan |

## Perilaku

| | Boy | Pio |
|---|---|---|
| Diam | napas, ekor bergoyang, kuping berkedut tiap 8 detik | napas pelan, ekor sesekali mengibas, kuping berkedut tiap 9 detik |
| Berkedip | tiap 5 detik | tiap 7 detik |
| Diklik (`pet`) | kepala miring penasaran, kuping bergerak | kedip pelan (tanda sayang), kepala mendusel, ekor mengibas |
| `sleepy` | mata tertutup, kepala menunduk dan miring | mata tertutup, kepala merunduk ke dada, ekor merapat |
| Kursor | pupil mengikuti | pupil mengikuti |

## Perintah

Jalankan dari folder `rive/cats`. Lokasi `rive.exe` ada di `%USERPROFILE%\.rive\bin\`, yang sudah masuk PATH untuk terminal yang dibuka setelah instalasi.

```powershell
rive .
```
Membuka jendela pratinjau yang otomatis memuat ulang setiap kali file `.rml` disimpan.

```powershell
rive . --verify
```
Mengecek project tanpa menulis file.

```powershell
rive login
```
Sekali saja. Perintah ini menampilkan kode, lalu kamu menyetujuinya di browser.

```powershell
rive . --publish
```
Menulis `assets/cats/cats.riv` yang sudah ditandatangani. Butuh login.

## Splash screen

Paket gratis Rive menambahkan **splash screen Rive** ke file `.riv` hasil `--publish`. Paket Cadet ($9/bulan) menghapusnya. Begitu `cats.riv` ada, mockup otomatis memakai versi Rive. Kalau belum ada atau gagal dimuat, kucing SVG tetap dipakai.

## Tahap berikutnya

Gerakan berjalan dan meregang butuh gambar Boy dan Pio dari samping. Animasinya ditambahkan sebagai artboard dan state baru di project yang sama.
