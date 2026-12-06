# Lab Ilmu Material

Web belajar praktikum Ilmu Material (Teknik Sipil dan Lingkungan IPB) untuk persiapan UTS dan UAS. Satu file `index.html`, tanpa instalasi, nyaman dibuka di HP.

## Isi

- 10 modul: Stress-Strain, Sudut Kontak, Kerapatan, Tegangan Permukaan (Du Nouy), Konduktivitas Termal, Serapan Suara, Ukuran Partikel (Difraksi Laser), Hukum Beer-Lambert, Kapasitansi dan Dielektrik, Konduktivitas Listrik 2 dan 4 Titik.
- Tiap modul punya 12 tab: Pahami dari Nol, Istilah, Rumus, Standar, Prosedur, Grafik & Tabel, Contoh Soal, Simulasi & Kalkulator, Aplikasi Nyata, Catatan Ujian, Latihan, Kuis Asli.
- 120 soal pilihan ganda latihan (mudah, sedang, sulit), 60 esai dengan jawaban model, 55 soal kuis asli dengan kunci dan pembahasan.
- Mode ujian dengan timer, kartu hafalan, contekan rumus, alat grafik regresi, pencarian (tekan `/`).
- Progres tersimpan di browser perangkat masing-masing.

## Cara memasang di GitHub Pages

1. Buat repository baru di GitHub, misalnya `ilmu-material`.
2. Unggah file `index.html` dan `README.md` ke repository (Add file, Upload files, Commit). File `.nojekyll` opsional; kalau tidak ikut terunggah, web tetap jalan.
3. Buka Settings, Pages. Pada Source pilih "Deploy from a branch", branch `main`, folder `/ (root)`, lalu Save.
4. Tunggu 1-2 menit. Alamat web muncul di halaman yang sama, formatnya `https://NAMA-AKUN.github.io/ilmu-material/`.
5. Buka alamat itu di HP. Di Chrome Android pilih menu titik tiga, "Tambahkan ke layar utama" agar tampil seperti aplikasi.

Lewat terminal:

```bash
git init
git add index.html README.md .nojekyll
git commit -m "Web belajar Ilmu Material"
git branch -M main
git remote add origin https://github.com/NAMA-AKUN/ilmu-material.git
git push -u origin main
```

## Catatan

- Font dimuat dari Google Fonts. Tanpa internet, web tetap jalan dengan font bawaan perangkat.
- Data contoh dalam soal hitungan ditandai sebagai contoh latihan, bukan hasil lab.
- Koreksi salah tulis pada modul asli dirangkum di tab Catatan Ujian tiap modul.
