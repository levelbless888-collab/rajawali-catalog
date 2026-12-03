# Rajawali Jaya Abadi — Master Katalog 100 SKU

Katalog digital 100 SKU perlengkapan safety, hand tools, dan bahan bangunan. Satu halaman HTML mandiri dengan foto produk, harga tiga tier, SOP, kalkulator harga, dan penyusun penawaran.

## Tautan

- **Katalog online:** https://levelbless888-collab.github.io/rajawali-catalog/
- **Google Sheet master:** https://docs.google.com/spreadsheets/d/1dJILSTXKMXxX2Q9C-HnvAEs8aOUSs4geGgr47OVouYA/edit
- **CSV produk:** `Master_SKU_Harga.csv`
- **CSV SOP:** `Rule_Kerja_SOP.csv`
- **Workbook Excel:** `Rajawali_Master_Katalog_GoogleSheets_Ready.xlsx`

## Isi katalog

- 100 produk: 35 Safety (PPE), 35 Hand Tools, 30 Bahan Bangunan.
- 96 stok Ready dan 4 Indent.
- Harga Tier A (grosir, +14,5%), Tier B (proyek, +20%), Tier C (retail, +28%) dari HPP, dibulatkan ke ratusan terdekat.
- 10 aturan kerja/SOP: tier harga, penamaan SKU, stok & indent, pembayaran, ongkir, masa berlaku penawaran, retur & garansi.

## Fitur web

- Tampilan kartu dan tabel harga, pencarian, filter kategori/brand/status, dan pengurutan.
- Panel **Tampilan** untuk memilih sheet, baris (hasil filter / baris terpilih / rentang nomor), kolom tabel, ukuran kartu, foto, HPP, dan mode gelap.
- Salin hasil pencarian sebagai TSV (siap tempel ke Google Sheets/Excel), ekspor CSV, dan cetak.
- Detail produk, penyusun penawaran (quote builder), dan kalkulator tier harga.
- Sumber data dapat dimuat ulang dari Google Sheet publik lewat URL CSV di panel **Sumber Data**.

## Cara memperbarui data

1. Buka Google Sheet master dan edit sheet `Master_SKU_Harga`.
2. Katalog online akan memuat ulang data dari sheet saat halaman dibuka (URL CSV sudah terisi otomatis).
3. Foto tetap memakai foto lokal berdasarkan SKU; jika menambah SKU baru, tambahkan foto ke `assets/products/<SKU>.jpg` pada versi multi-file atau ganti foto di data katalog.

## Catatan foto

Foto produk merupakan foto referensi dari listing publik Tokopedia, disimpan lokal pada 300×300 px. Foto dapat berbeda dari stok terkini. Hak foto tetap milik pemilik listing masing-masing; gunakan sebagai referensi katalog internal dan ganti dengan foto stok sendiri bila diperlukan.

## Teknologi

HTML, CSS, dan JavaScript tanpa framework. Versi `index.html` adalah single-file dengan foto base64 agar dapat dibuka langsung tanpa server.
