# Generator Transkrip Nilai / Kartu Hasil Studi (KHS)

Aplikasi web mandiri (static HTML/JS) untuk membuat dan mencetak Transkrip Nilai / Kartu Hasil Studi (KHS) format A4 sesuai template Universitas Kuningan.

## Fitur
- Format A4 portrait multi-halaman otomatis (bingkai bersambung, kop surat, logo & watermark transparan, tabel 8 kolom `#5D7B9D`, ringkasan Total SKS, IP Kumulatif, dan Tanggal Cetak).
- Unduh file **PDF vektor langsung** tanpa pustaka eksternal + tombol **Cetak** (`@media print`).
- Editor lengkap: kop surat & biodata, unggah logo & foto mahasiswa, tambah/edit/urutkan mata kuliah, tempel massal dari Excel/CSV, impor/ekspor `.json` dan `.csv`, serta skala bobot nilai yang dapat disesuaikan.
- Mendukung mode terang & gelap otomatis (`prefers-color-scheme`) dan penyimpanan otomatis di browser (`localStorage`).

## Deploy ke Cloudflare Pages
1. Buka **Cloudflare Dashboard** → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pilih repository ini (`imamkmng/generator-transkrip-nilai`).
3. Pengaturan build:
   - **Framework preset**: `None`
   - **Build command**: *(kosongkan)*
   - **Build output directory**: `/`
4. Klik **Save and Deploy**.
