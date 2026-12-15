# Jakarta CAT Preparation — Revisi Materi

Aplikasi web statis responsif untuk persiapan seleksi Senior Assistant Professional Staff – Biro Pemerintahan Setda Provinsi DKI Jakarta.

## Fitur
- Masuk menggunakan nama saja (tanpa akun/password).
- Modul belajar 3 kategori: TIU, Program/Kebijakan Pemda DKI Jakarta, dan Pengelolaan Pengaduan Masyarakat.
- Ringkasan materi bertopik, strategi cepat, contoh soal, kunci dan pembahasan.
- Bank soal latihan: 25 TIU, 20 kebijakan Pemda, dan 30 pengaduan (75 soal buatan untuk latihan).
- Simulasi CAT 50 soal acak: 17 TIU, 17 kebijakan, 16 pengaduan.
- Nilai 2 poin per jawaban benar; nilai maksimal simulasi 100.
- Nilai keseluruhan, nilai per kategori, navigasi soal, penanda soal, review dan pembahasan.
- Riwayat setiap sesi dan latihan ulang dengan kombinasi acak.
- Layout responsif untuk desktop, tablet, dan HP.

## Menjalankan lokal
Buka `index.html` langsung di browser atau jalankan server statis:

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Deploy ke GitHub Pages
1. Buat repository GitHub baru.
2. Unggah `index.html`, `styles.css`, `app.js`, dan file dokumentasi ini ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu Save.

## Penyimpanan dan privasi
Nama dan riwayat tes disimpan melalui `localStorage` browser. Tidak ada password atau data yang dikirim ke server. Riwayat hanya tersedia pada browser/perangkat yang sama; data dapat hilang jika pengguna menghapus data situs/browser. GitHub Pages adalah hosting statis, bukan server database. Untuk sinkronisasi lintas perangkat dan penyimpanan terpusat, integrasikan Supabase/Firebase dan kebijakan privasi yang sesuai.

## Catatan akademik penting
- Bank soal adalah soal latihan yang disusun untuk pembelajaran, bukan soal resmi, bocoran, atau prediksi pasti soal seleksi.
- Dokumen pengumuman yang tersedia tidak menetapkan jumlah soal maupun komposisi kategori. Pembagian 17/17/16 merupakan pengaturan simulasi aplikasi, bukan klaim format ujian resmi.
- Dokumen yang diunggah tidak menyediakan modul TIU khusus. Materi TIU dalam aplikasi merupakan materi latihan umum (verbal, numerik, deret, dan logika).
- Materi kebijakan dirangkum terutama dari Pergub 57 Tahun 2022 dan Lampiran I tentang organisasi/tata kerja, khususnya Sekretariat Daerah dan Biro Pemerintahan. Dokumen RPJMD/visi-misi/program prioritas kepala daerah tidak termasuk berkas yang terbaca, sehingga aplikasi tidak mengarang target atau program spesifik.
- Materi pengaduan merujuk pada UU 25/2009, Permendagri 8/2023, Pergub DKI 49/2024, Kepgub 487/2025, serta Kepsekda 175/2025. Tenggat CRM ditandai sebagai ketentuan pedoman teknis 2025 dan harus dibaca sesuai konteks fitur/prosesnya.
- Sebelum tes, cocokkan kembali regulasi dan pedoman dengan naskah resmi terbaru/JDIH karena aturan dapat diubah.
