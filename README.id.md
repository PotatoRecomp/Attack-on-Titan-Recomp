<p align="center">
  <img src="media/banner.jpg" alt="Attack on Titan Recomp untuk Android" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/Cholifbima/Attack-on-Titan-Recomp?label=unduh&color=b23a24&style=for-the-badge" alt="unduh"></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/Cholifbima/Attack-on-Titan-Recomp/total?label=diunduh&color=2ea043&style=for-the-badge" alt="diunduh"></a>
  <img src="https://img.shields.io/badge/Android-10%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white" alt="Android 10+">
  <img src="https://img.shields.io/badge/Vulkan-ARM64-ac162c?style=for-the-badge&logo=vulkan&logoColor=white" alt="Vulkan, ARM64">
</p>

<p align="center">
  <i>Attack on Titan</i> (PS Vita, 2016) sebagai aplikasi Android native. Program gamenya dikompilasi dulu untuk ARM64 dan digambar dengan Vulkan, jadi tidak berjalan di emulator.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Unduh</b></a> ·
  <a href="#cara-main"><b>Cara main</b></a> ·
  <a href="#hp-yang-sudah-dites"><b>HP yang sudah dites</b></a> ·
  <a href="docs/MODS.md"><b>Bikin mod</b></a> ·
  <a href="README.md"><b>English</b></a>
</p>

> **Kamu perlu salinan game milikmu sendiri**, versi US PCSE00812. Aplikasi memintanya saat pertama dibuka dan tidak bisa dimainkan tanpanya. Permintaan file game akan ditutup. Ini proyek penggemar, tidak resmi, dan tidak terhubung dengan Koei Tecmo, Kodansha, atau Sony.

---

## Apa saja yang native

Semua kode gamenya berjalan sebagai kode ARM64 native. Tidak ada yang diterjemahkan selagi kamu main.

<p align="center">
  <img src="media/native-id.png" width="100%" alt="Semua 24.428 fungsi program game dikompilasi untuk ARM64. 481 dari 586 panggilan sistem yang dikenal game dijawab kode native.">
</p>

Ini namanya static recompilation: kode gamenya diterjemahkan oleh alat, bukan ditulis ulang dengan tangan. Dari 105 panggilan sistem yang dibiarkan kosong, 95 milik fitur online. PSN tidak jalan di port ini, dan sebagian panggilan online yang dihitung dijawab hanya membalas "selesai".

## Gambar

<p align="center">
  <img src="media/battle.jpg" width="49%" alt="Mikasa di atap saat battle, dengan kontrol sentuh">
  <img src="media/menu.jpg" width="49%" alt="Menu utama">
</p>
<p align="center">
  <img src="media/layout-editor.jpg" width="32%" alt="Editor layout">
  <img src="media/settings.jpg" width="32%" alt="Pengaturan grafis">
  <img src="media/mods.jpg" width="32%" alt="Layar mod dengan pratinjau 3D">
</p>

<p align="center"><sub>Diambil di moto g57 power (Adreno 710).</sub></p>

## Fitur

**Gamenya.** 60 FPS dengan kecepatan game tetap normal, sedangkan di Vita terkunci 30. HP yang lemah bisa pakai mode 30 FPS. Gambar memenuhi layar: pandangan kiri dan kanan bertambah, tidak ada yang ditarik.

**Kontrol sentuh.** Tidak ada D-pad. Menu tinggal diketuk, geser layar untuk memutar kamera, dan tombol aksi menunjukkan fungsinya saat itu: naik kuda, isi ulang, selamatkan. Semua tombol dan HUD battle bisa dipindah, diubah ukurannya, atau disembunyikan.

**Kamera orang pertama (FPP).** Lihat pertarungan dari mata karaktermu. Di versi asli tidak ada.

**Grafis.** Resolusi 3D 40% sampai 200%, FSR, tepi halus, bangunan jauh tetap detail, filter warna, dan preset untuk HP lemah sampai kencang.

**Mod.** Ganti gambar dan model 3D karakter, Titan, senjata, dan kuda dari dalam aplikasi, dengan pratinjau yang bisa diputar. [Cara membuatnya](docs/MODS.md).

**Save dan DLC milikmu.** Save dari PS Vita atau Vita3K bisa dimuat, semua region. DLC milikmu juga bisa dipasang.

**Gamepad.** Bluetooth atau USB. Tombol yang tertukar bisa diatur satu per satu.

**Bahasa.** Teks game dalam bahasa Indonesia atau Inggris. Nama menu yang berupa gambar masih bahasa Inggris.

**Update.** Aplikasi memberi tahu kalau ada versi baru, lalu mengunduh dan memasangnya. Bisa juga dicek dari *Pengaturan > Layar*.

## Cara main

1. Unduh APK dari [Releases](../../releases/latest), lalu pasang.
2. Taruh file game milikmu di folder `Download` HP: `.zip` berisi game yang sudah dibuka, atau `.pkg` bersama `work.bin` dari Vita-mu.
3. Buka aplikasinya, pilih bahasa, dan izinkan akses file.
4. Ketuk file gamenya dan biarkan layar terbuka selama dibongkar. Setelah itu tekan **Main**.

| | |
|---|---|
| Android | 10 ke atas, 64-bit |
| GPU | mendukung Vulkan |
| Penyimpanan | sekitar 3 GB, ditambah ruang untuk file game saat dibongkar |

Lengkapnya di [panduan pasang](docs/INSTALL.md) (bahasa Inggris).

## HP yang sudah dites

Median FPS saat battle, dari laporan penguji versi 0.5 sampai 0.7:

| GPU | HP | Resolusi 3D | FPS |
|---|---|---|---|
| Adreno 735 | Xiaomi 24069PC21G | 100% | 60 |
| Adreno 710 | Xiaomi 23116PN5BC, moto g57 power | 100% | 60 |
| Adreno 618 | Xiaomi M2007J20CG | tidak tercatat | 60 |
| Mali-G615 MC2 | Infinix X6876 | 100% | 60 |
| Mali-G76 | Xiaomi M2101K7BNY | 125% | 60 |
| Mali-G57 MC2 | Infinix X6850, X6853, X6882 | 85-100% | 52-60 |
| Mali-G72 MP3 | OPPO CPH1823 | 60% | 47 |
| Mali-G52 MC2 | vivo V2109, OPPO CPH2577 | 60-75% | 44-45 |
| Adreno 610 | OPPO CPH2565, Xiaomi 2201117TY, 220333QAG | 60-75% | 33-47 |
| PowerVR | itel A665L, A6611L, OPPO CPH2269, CPH2325 | rendah | 20-30 |

**Yang masih kurang**
- HP dengan PowerVR masih lambat. Perbaikan untuk macet dan kedip hitamnya sudah masuk, tapi belum ada penguji yang memastikan.
- HP jadi hangat di 60 FPS. Batas 30 FPS paling membantu.
- Perbaikan terbaru dicek di PC dan di sedikit HP. Yang belum dipastikan ditandai di [catatan versi](docs/CHANGELOG.md).

## Cara kerjanya

Kode ARM Vita diterjemahkan ke C sekali saja, di PC, lalu dikompilasi untuk HP. File, thread, suara, dan grafis konsolnya dijawab oleh lapisan di bawahnya, dan 2.722 program shadernya sudah diterjemahkan dulu ke format Vulkan. Kontrol sentuh, pengaturan, dan alat mod dibuat baru untuk HP.

## Panduan dan bantuan

[Kontrol](docs/CONTROLS.md) · [Pengaturan](docs/SETTINGS.md) · [Kompatibilitas](docs/COMPATIBILITY.md) · [Kalau ada masalah](docs/TROUBLESHOOTING.md) · [Bikin mod](docs/MODS.md) (ada bahasa Indonesianya) · [Catatan porting](docs/PORTING-NOTES.md) · [Catatan versi](docs/CHANGELOG.md) · [Privasi](PRIVACY.md)

**Lapor bug:** nyalakan *Pengaturan > Layar > Lapor bug*, lalu pakai tombol kumbang di dalam game. Log-nya ikut terkirim. Kalau gamenya tidak bisa dibuka sama sekali, [buat issue](../../issues/new/choose) dengan tipe HP dan versi aplikasinya.

## Kredit

Port oleh **Yanpei** ([Cholifbima](https://github.com/Cholifbima)). Terima kasih untuk semua penguji yang mengirim laporan.

Banyak pengetahuan tentang cara kerja Vita berasal dari proyek Vita3K dan VitaSDK.

*Attack on Titan* milik pemegang haknya: Hajime Isayama, Kodansha, Koei Tecmo, dan lainnya. PlayStation adalah merek dagang Sony.

Port ini closed source; repo ini berisi dokumentasi dan rilisnya. Aplikasinya gratis: kalau ada yang menjualnya kepadamu, itu penyalahgunaan. Tulisan © penulisnya, semua hak dilindungi.
