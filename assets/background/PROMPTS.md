# Prompt background: padang rumput awan pink (4 waktu)

Panduan untuk membuat background di **Adobe Firefly** (firefly.adobe.com, akun gratis cukup). Prompt ditulis dalam bahasa Inggris karena hasilnya lebih akurat. Penjelasan dalam bahasa Indonesia.

Simpan semua hasil ke folder ini (`assets/background/`) dengan nama file sesuai tabel di bagian akhir. Setelah itu aku yang memasangnya di mockup.

---

## 1. Referensi yang di-upload

Firefly punya dua kolom referensi di panel kiri. Nama menunya bisa sedikit berbeda tergantung versi.

| Kolom di Firefly | File | Fungsinya |
|---|---|---|
| **Style reference** | `D:\Pinterest\background\download.jpeg` (padang rumput awan pink) | Gaya lukisan, awan pink bergumpal, bukit bergelombang |
| **Style reference** (alternatif) | `D:\Pinterest\background\download (1).jpeg` (bunga dan kucing) | Kalau ingin cahaya yang lebih lembut dan berkilau |
| **Composition reference** | Hasil **siang** yang sudah kamu pilih | Dipakai untuk sunrise, sunset, dan malam supaya letak bukit, awan, dan bunga tetap sama |

Pakai satu style reference saja per generate. Kekuatan style reference cukup di tengah, sekitar 50–60%: cukup untuk menangkap gayanya tanpa menyalin gambarnya.

> Gambar Pinterest itu karya orang lain. Gunakan hanya sebagai **referensi gaya**, jangan sebagai gambar dasar yang disalin.

## 2. Pengaturan Firefly

| Pengaturan | Nilai |
|---|---|
| Model | Model gambar Firefly terbaru |
| Content type | **Art** |
| Aspect ratio | **Widescreen 16:9**, nanti diperlebar ke 16:10 (lihat langkah 6) |
| Visual intensity | Rendah sampai sedang, supaya tetap lembut |
| Style effects | Kosongkan dulu. Kalau hasilnya terlalu tajam, coba efek bertema *pastel* atau *painting* |

## 3. Aturan komposisi (untuk semua waktu)

Background ini harus memberi ruang untuk widget dan kucing:

```
┌───────────────────────────────────────────────┐
│ awan besar    langit cukup polos     awan besar │  ← sudut kiri & kanan atas: ada widget
│        awan kecil            awan kecil         │
│ ~~~~~~~~ gunung biru jauh, horizon ±45% ~~~~~~~ │
│ pohon bulat   bukit hijau bergelombang   pohon  │
│      bukit turun ke tengah, membentuk lembah    │
│ bunga lebat ·· padang lebih lapang di tengah ·· │  ← tengah bawah: tempat Boy dan Pio
│ bunga paling lebat di tepi kiri & kanan bawah   │
└───────────────────────────────────────────────┘
```

- Horizon sekitar 45% dari atas.
- Tengah bawah lebih lapang, bunganya lebih jarang.
- Sudut kiri atas dan kanan atas jangan terlalu ramai detail.
- **Tanpa hewan, manusia, rumah, jalan, atau tulisan.** Kucingnya sudah ada sendiri.

---

## 4. Prompt per waktu

Isi kolom prompt dengan teks dalam kotak. Kode warna (hex) di dalam prompt membantu Firefly menangkap palet. Tabel di bawahnya untuk kamu cocokkan dengan hasilnya.

### A. Siang (buat ini dulu)

```
A soft hand-painted anime-style landscape of rolling green meadow hills under a bright blue sky
with huge fluffy cotton-candy pink cumulus clouds. Pastel color palette: sky gradient from
cornflower blue #7FBDE6 to pale blue #B6DCF0 and a blush horizon #F6E6EA; clouds rose pink
#F5BFCF with creamy white highlights #FFF0F3 and mauve undersides #D99AB4; distant misty blue
mountains #9AB9CF on the horizon; layered meadow hills in fresh pastel greens #B9DA9C, #9DCB80,
#88BF6E with darker sage shadows #5E9A55; a few round puffy trees on the left and right hills.
Foreground field of tiny five-petal wildflowers in pink #F6B5C6, light pink #F9CAD5, peach
#F7C6A6, cream and white, with soft yellow centers, densest at the bottom left and bottom right
corners, gently thinning toward an open grassy clearing in the lower center. Horizon at about
45 percent from the top. Calm, cozy, dreamy, gentle daylight from the upper left, visible soft
brush strokes, subtle paper grain. Wide 16:9 desktop wallpaper, no people, no animals, no
buildings, no text.
```

| Bagian | Warna |
|---|---|
| Langit | `#7FBDE6` → `#B6DCF0` → `#F6E6EA` |
| Awan | `#F5BFCF` · terang `#FFF0F3` · bayangan `#D99AB4` |
| Gunung jauh | `#BFD3E2`, `#9AB9CF` |
| Bukit | `#B9DA9C`, `#9DCB80`, `#88BF6E`, `#A6D488` · gelap `#5E9A55` |
| Bunga | `#F6B5C6`, `#F9CAD5`, `#F3A9BE`, `#FDE6DF`, `#F7C6A6`, putih · tengah `#F0C862` |

### B. Sunrise (pakai hasil siang sebagai composition reference)

```
The same rolling meadow landscape at sunrise, identical composition. Soft hand-painted anime
style. Sky gradient from dusty rose #E9AEC6 through pastel pink #F8C9CF to warm apricot glow
#FFE0BD at the horizon, a low gentle sun rising just above the distant hills in the center
with a hazy golden halo. Clouds glowing peach-pink #F8B7C3 with warm cream highlights #FFF0E0
and rosy shadows #DB96AE. Distant mountains in lilac haze #DCC4D6 and #B8A4C6. Meadow hills
in warm spring greens #C9DA98, #ACCE82, #99C272 with long soft morning light and a light mist
in the valleys. Pink, peach and white wildflowers catching the first warm light, open clearing
in the lower center. Calm, fresh, hopeful. Visible soft brush strokes, subtle paper grain.
No people, no animals, no buildings, no text.
```

| Bagian | Warna |
|---|---|
| Langit | `#E9AEC6` → `#F8C9CF` → `#FFE0BD` |
| Awan | `#F8B7C3` · terang `#FFF0E0` · bayangan `#DB96AE` |
| Gunung | `#DCC4D6`, `#B8A4C6` |
| Bukit | `#C9DA98`, `#ACCE82`, `#99C272` |

### C. Sunset (pakai hasil siang sebagai composition reference)

```
The same rolling meadow landscape at sunset, identical composition. Soft hand-painted anime
style. Sky gradient from soft periwinkle #7F7CBF at the top through lavender pink #C89AC0 to
glowing coral peach #FFB89A at the horizon, the sun setting low behind the distant hills in
the center. Clouds lit in warm pink #EE9DB6 with golden peach rims #FFD6BD and purple
undersides #A97AA6. Distant mountains in violet haze #B39AC0 and #8A80AB. Meadow hills in
muted olive greens #ADBF82, #93AE70, #7FA063 with long warm shadows. Wildflowers glowing in
the warm backlight, open clearing in the lower center. Nostalgic, cozy, golden hour. Visible
soft brush strokes, subtle paper grain. No people, no animals, no buildings, no text.
```

| Bagian | Warna |
|---|---|
| Langit | `#7F7CBF` → `#C89AC0` → `#FFB89A` |
| Awan | `#EE9DB6` · tepi terang `#FFD6BD` · bayangan `#A97AA6` |
| Gunung | `#B39AC0`, `#8A80AB` |
| Bukit | `#ADBF82`, `#93AE70`, `#7FA063` |

### D. Malam (pakai hasil siang sebagai composition reference)

```
The same rolling meadow landscape at night, identical composition. Soft hand-painted anime
style. Deep indigo night sky #171C3D fading to dusky violet #2B2F5E and a faint lavender glow
#56507F near the horizon, scattered small soft stars, a pale crescent moon #FBF3DC in the
center sky with a gentle halo. Clouds in muted moonlit violet #5A5384 with lilac edges #857AA8
and dark undersides #3A3462. Distant mountains in deep blue #4A4D76 and #363E63. Meadow hills
in moonlit teal greens #3F5F59, #36564C, #2E4A42. Wildflowers softly visible in dim mauve and
pale pink, a few tiny glowing fireflies, open clearing in the lower center. Peaceful, quiet,
sleepy. Visible soft brush strokes, subtle paper grain. No people, no animals, no buildings,
no text.
```

| Bagian | Warna |
|---|---|
| Langit | `#171C3D` → `#2B2F5E` → `#56507F` |
| Awan | `#5A5384` · tepi `#857AA8` · bayangan `#3A3462` |
| Gunung | `#4A4D76`, `#363E63` |
| Bukit | `#3F5F59`, `#36564C`, `#2E4A42` |
| Bulan | `#FBF3DC` |

---

## 5. Lapisan terpisah (opsional, untuk efek kedalaman)

Kalau mau awan bergeser dan bunga depan bergerak lebih cepat dari bukit saat kursor bergerak, buat juga dua lapisan ini untuk tiap waktu.

**Langit + awan saja** (pakai composition reference hasil waktu yang sama):

```
Only the sky and clouds from this scene, no ground, no hills, no mountains. Same colors,
same cloud shapes and positions, the clouds continue softly past the bottom edge.
Soft hand-painted anime style, wide 16:9.
```

**Bunga depan saja**, di atas latar polos supaya mudah dipotong:

```
A horizontal strip of dense pastel wildflowers and grass tufts in pink #F6B5C6, light pink
#F9CAD5, peach #F7C6A6, cream and white with yellow centers, soft hand-painted anime style,
isolated on a completely flat plain light grey #D9D9D9 background, nothing else, wide 16:9.
```

Latar abu-abunya nanti bisa dihapus dengan *Remove background* gratis di Adobe Express, atau biar aku yang memotongnya. Untuk versi malam, ganti warna bunganya dengan `dim mauve #9C8AA8 and pale pink #C9A9BC`.

## 6. Merapikan ke ukuran layar

Laptopmu 16:10 (1920×1200), sedangkan Firefly menghasilkan 16:9.

1. Buka gambar terpilih dengan **Generative expand** di Firefly.
2. Ubah rasionya ke **16:10**, atau tambah sedikit ruang **di atas**, sehingga langitnya yang bertambah.
3. Download dengan resolusi tertinggi yang tersedia.

## 7. Nama file

| File | Isi |
|---|---|
| `day.jpg` | Siang, gambar penuh |
| `sunrise.jpg` | Sunrise, gambar penuh |
| `sunset.jpg` | Sunset, gambar penuh |
| `night.jpg` | Malam, gambar penuh |
| `day-sky.jpg`, `sunrise-sky.jpg`, … | Opsional: langit + awan saja |
| `day-flowers.png`, `night-flowers.png`, … | Opsional: bunga depan |

## Kalau hasilnya belum pas

| Masalah | Tambahkan ke prompt |
|---|---|
| Terlalu realistis / seperti foto | `flat soft gouache illustration, simplified shapes` |
| Warna terlalu ramai | `limited pastel palette, low saturation` |
| Awan kurang pink | `the clouds are distinctly pink, not white` |
| Bagian tengah terlalu ramai | `large empty open grassy area in the lower center` |
| Komposisi 4 waktu tidak sama | Naikkan kekuatan composition reference, lalu generate ulang |
| Muncul hewan atau orang | Ulangi `no animals, no people` di awal prompt |
