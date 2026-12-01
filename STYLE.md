# STYLE.md — Cozy Desktop (Boy & Pio)

Spesifikasi gaya untuk semua widget dan scene. Diturunkan dari referensi di `D:\Pinterest\layout` dan `D:\Pinterest\background`.

## Arah

Scrapbook di atas padang rumput. Widget adalah benda kertas yang ditempel di atas lukisan padang rumput awan pink:
kartu label bersudut lekuk (jam), perangko, kertas catatan, struk, kalender spiral, map kraft. Foto Boy dan Pio hanya acuan karakter, tidak dipajang. Setiap benda punya alasan bentuk sendiri, jadi tidak ada dua widget yang berupa "kartu" yang sama.

Dial: KEPADATAN 2/5 (collage tapi longgar, tengah layar kosong untuk scene dan kucing) · RITME 4/5 (ukuran, rotasi, material beda-beda) · GERAK 3/5 (scene hidup pelan, widget diam kecuali disentuh).

## Warna

| Token | Hex | Peran |
|---|---|---|
| `--paper` | `#fbf6ee` | Kertas dasar widget |
| `--paper-shade` | `#f1e7d8` | Lipatan, bayangan kertas, garis buku |
| `--ink` | `#4b3a33` | Semua teks. Coklat tinta, bukan hitam |
| `--ink-soft` | `#8a7268` | Teks sekunder |
| `--blush` | `#f4c9d3` | Washi tape, sorotan tanggal, awan |
| `--rose` | `#d9627f` | **Satu-satunya aksen.** Hanya untuk: timer berjalan, tugas jatuh tempo, hari ini di kalender |
| `--kraft` | `#d9b98c` | Map folder |

Warna padang rumput (hijau, biru langit, oranye senja) milik scene, tidak dipakai di widget.

## Tipografi

- **Fraunces** (serif lembut, opsz tinggi): jam, judul widget. Alasan: referensi pakai serif besar yang hangat, Fraunces punya bentuk "wonky" yang cocok untuk cozy.
- **Courier Prime**: tanggal, label, metadata, struk quote. Alasan: nuansa mesin ketik/struk dari referensi Receiptify.
- **Caveat**: isi tugas dan catatan tangan. Minimal 22px supaya tetap terbaca.

Tidak ada teks uppercase dengan letter-spacing lebar kecuali label kecil di perangko.

## Material

- Kertas: warna `--paper` dengan tekstur grain halus, shadow hangat berlapis (coklat, bukan hitam). Shadow menandai "kertas di atas rumput", bukan efek melayang.
- Washi tape: strip `--blush` semi-transparan dengan pola garis, miring 3–8°. Maksimal satu per widget.
- Rotasi: setiap widget punya rotasi tetap antara −3° dan +3°. Tidak ada dua widget bersebelahan dengan rotasi sama.
- **Kaca: hanya 2 elemen**, yaitu pemutar musik (kapsul) dan pomodoro (gelembung bulat), dua benda "elektronik" di antara benda kertas. Gaya liquid glass Apple: jernih (blur 4px), tepi membiaskan scene lewat displacement map yang dibuat sesuai bentuknya, tepi bercahaya dengan kilau atas, dan tint tipis dari warna sampul album. Tanpa rotasi. Tombol di atas kaca hanya ikon, kecuali tombol utama. Elemen induk kaca tidak boleh punya filter/opacity, karena itu memutus pembiasan. Malam: saturasi turun, teks terang.
- Radius: kertas 3px, folder 6px, kaca mengikuti bentuknya (lingkaran/kapsul).

## Scene

Lapisan dari belakang: langit (dengan cahaya hangat di horizon) → bintang & meteor (malam) → awan lembut → gunung bersinar → kabut lembah → bukit hijau → padang bunga.
Awan dilukis dari puluhan goresan kuas meruncing di sepanjang sapuan melengkung (bayangan lavender, badan pink, sorotan krem) dengan tekstur bulu kuas, menyapu dari kiri dan kanan atas, bukan gumpalan tebal, sehingga langit tengah tetap terbuka. Gunung diberi gradasi cahaya dari puncak (pink-peach saat sunrise dan sunset). Malam: bima sakti samar, ratusan bintang, sebagian berkelip, rasi tipis, dan meteor setiap 3,5–10 detik.
Empat waktu, mengikuti jam: **sunrise** (05–07), **siang** (07–17), **sunset** (17–19), **malam** (19–05). Transisi antar waktu memudar ±60 detik.
Kucing tinggal di padang bunga depan. Boy: kucing domestik putih krem ramping, ujung telinga peach, mata biru. Pio: bulu panjang, kepala dan telinga oranye, belang putih di dahi, dada putih mengembang, ekor oranye tebal, mata kuning-coklat.

## Gerak

- Awan bergeser sangat pelan (200 detik bolak-balik). Bunga bergoyang pelan oleh angin, per pita dengan fase berbeda. Bunga tidak bereaksi ke kursor.
- Scene diberi tekstur: tepi bukit sedikit tidak rata, sapuan kuas, grain halus, dan bunga paling depan diburamkan untuk kedalaman.
- Partikel kursor: kelopak kecil yang jatuh dan memudar dalam 1,2 detik, maksimal 40 sekaligus.
- Widget: diam. Hover mengangkat 3px. Piringan musik menampilkan sampul album di label tengahnya dan hanya berputar saat lagu diputar.
- Kucing: bernapas, berkedip, ekor bergerak, kuping kadang berkedut, mata mengikuti kursor. Klik Boy: kepala miring + gelembung "meow?". Klik Pio: kedip pelan + hati.
- Performa: scene dipecah per lapisan. Langit dan daratan diam (digambar sekali), awan digeser utuh, dan bunga dibagi ke 6 pita yang diubah sekali menjadi gambar (<img>), lalu gambar itu yang dimiringkan GPU. Pita dibuat ulang hanya saat waktu berganti. Jangan menganimasikan elemen satu per satu di dalam SVG besar atau memasang filter turbulence layar penuh: itu memaksa seluruh lukisan digambar ulang tiap frame.
- Semua animasi berhenti saat aplikasi fullscreen aktif, dan dikurangi saat pakai baterai.

## Suara teks

Bahasa Indonesia santai untuk label UI, quotes bahasa Inggris. Tanpa emoji di teks UI.
