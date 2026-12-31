# ByTube

Aplikasi video ramah anak untuk Android TV, HP, dan tablet. Anak hanya melihat channel dan playlist yang sudah diizinkan orang tua.

[English](README.md) · [Catatan perubahan](CHANGELOG.md) · Unduh: **ByTube-v3.4.apk**

## Kekhawatiran
Anak saya (6 tahun) suka menonton di TV, tetapi aplikasi video terbuka bisa mengarah ke mana saja: konten tidak sesuai, iklan, dan tidak ada batas berhenti.

## Solusi
- Hanya channel dan playlist pilihan orang tua, termasuk pencarian dan rekomendasi
- Mode Orang Tua ber-PIN: atur channel, batas waktu harian, tema, bahasa, kualitas
- Opsional: TV mati saat waktu habis (memakai layanan Aksesibilitas yang hanya mematikan layar)
- Orang tua tetap bisa membuka YouTube biasa
- 24 bahasa, 13 tema lukisan dan 26 warna, riwayat, teks/subtitle

## Pasang di Android TV (tanpa komputer)
1. Unduh `ByTube-v3.4.apk` dari halaman ini ke flashdisk.
2. Di TV buka Setelan, lalu Keamanan (atau Aplikasi), izinkan "Sumber tidak dikenal" untuk file manager.
3. Colokkan flashdisk, buka file manager, pilih APK, lalu Instal.
4. Buka ByTube, tekan Orang Tua, masukkan `1234`, lalu **ganti PIN**.
5. Agar TV mati otomatis: di Mode Orang Tua pilih "Izinkan matikan TV" dan aktifkan ByTube di menu Aksesibilitas. Sebagian TV menyembunyikan menu ini.

## Pasang di HP atau tablet
1. Buka halaman ini di HP dan unduh APK-nya.
2. Buka file tersebut, izinkan pemasangan dari sumber itu, lalu Instal.
3. Buka ByTube dan ganti PIN (bawaan `1234`).

## Pasang dari komputer (ADB)
1. Di TV: Setelan, Tentang, tekan "Nomor build" 7 kali, lalu aktifkan debugging USB/jaringan di Opsi developer.
2. Pasang Android platform-tools di komputer yang satu jaringan.
3. Jalankan `adb connect IP_TV:5555`, setujui di TV, lalu `adb install -r ByTube-v3.4.apk`.
4. **Matikan debugging setelah selesai.** Port 5555 yang terbuka membuat perangkat lain di jaringan bisa mengendalikan TV.

## Pasang dengan Claude Code, Codex, atau agent lain
Komputer yang menjalankan agent harus satu jaringan lokal dengan TV. Aktifkan debugging seperti di atas, lalu berikan perintah ini:

```
Pasang ByTube di Android TV saya di IP_TV. Unduh ByTube-v3.4.apk dari halaman repo ini,
pastikan SHA-256-nya d3ddc73ef310b9f87a77aaa91f772d9fdd39599510ceb00b2d0ade45adf66faf,
jalankan adb connect IP_TV:5555 (saya akan menyetujui di TV), lalu adb install -r APK tersebut dan buka
io.github.bayhaqy.bytute/.MainActivity. Jangan ubah setelan lain atau menghapus aplikasi lain.
Ingatkan saya untuk mematikan debugging setelah selesai.
```

## Syarat dan keterbatasan
- Android 5.0 ke atas. Diuji di satu Android TV (Android 11). Tampilan HP/tablet baru dicek lewat browser.
- Butuh internet. Pemutaran dan data bergantung pada YouTube dan bisa berhenti berfungsi jika YouTube berubah.
- Teks dan resolusi tergantung masing-masing video.
- Mengizinkan channel bukan berarti semua videonya sudah diperiksa. Tetap dampingi anak.

## Disclaimer
Proyek pribadi, non-komersial. Tidak berafiliasi dengan YouTube atau Google. YouTube adalah merek dagang Google LLC. Nama dan logo channel milik pemiliknya masing-masing. Risiko penggunaan ditanggung pengguna.

SHA-256: `d3ddc73ef310b9f87a77aaa91f772d9fdd39599510ceb00b2d0ade45adf66faf`

## Ikuti
[GitHub](https://github.com/bayhaqy) · [Threads](https://www.threads.com/@achmad_bayhaqy) · [Instagram](https://www.instagram.com/achmad_bayhaqy)
