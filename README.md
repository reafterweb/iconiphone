# Launcher Add to Home Screen

Satu repository untuk semua ikon aplikasi. Tiap aplikasi punya folder sendiri
dengan ikon dan nama sendiri.

## Cara pakai
1. Upload semua isi folder ini ke root repository GitHub.
2. Settings > Pages > Source: branch `main`, folder `/ (root)`.
3. Buka `https://USERNAME.github.io/NAMA-REPO/` di Safari iPhone.
4. Pilih aplikasi, lalu Bagikan > Add to Home Screen.
5. Buka dari ikon di Layar Utama, aplikasi tampil penuh layar.

## Daftar
| Nama | Folder | Tujuan |
|---|---|---|
| Toko | `toko/` | https://shopee.co.id/universal-link/reafter.wear |
| Dashboard | `dashboard/` | https://script.google.com/macros/s/AKfycbygCwVHwiD2d0JhYg5W8lqcslsJwhtlp6K4-f7wnqmc-pnBL6iYP7hT6RQRSPIkYlxtQQ/exec |
| Tambah Catatan | `tambah-catatan/` | https://script.google.com/macros/s/AKfycbygCwVHwiD2d0JhYg5W8lqcslsJwhtlp6K4-f7wnqmc-pnBL6iYP7hT6RQRSPIkYlxtQQ/exec?catatan=hariini |
| Posting | `posting/` | https://script.google.com/macros/s/AKfycbzQlgo2djceB8j9Idn-32AyKfbbugzAGNkuXfQRdGtiB6147Gz_oywi5f8SPUGGO__r/exec |
| Stock | `stock/` | https://script.google.com/macros/s/AKfycbz5t4teseVypFJpMHH7-oZKqN2FO9j8BJt2aFTq20zW6NsUidhdUISTuW4jVXaT_-1Cgw/exec |
| Keuangan | `keuangan/` | https://script.google.com/macros/s/AKfycbwJvdcZk_ulfWo4jk2DFOH61_kPndthRZvgm8IWd-hhCjkwmACX4StWF6IIYC6Dcx5e/exec |
| Riset Keyword | `riset-keyword/` | https://risetkeyword.streamlit.app/ |

## Mengganti link atau ikon
- Link: edit alamat di `index.html` folder terkait (`<iframe src=...>`; khusus `toko` bagian `var TARGET`).
- Toko memakai redirect karena Shopee tidak bisa di-iframe, jadi toolbar browser mungkin tetap muncul di sana.
- Ikon: ganti `apple-touch-icon.png` (180x180), `icon-192.png`, `icon-512.png`.
- Setelah ganti ikon, hapus ikon lama dari Layar Utama lalu tambahkan lagi
  (iOS menyimpan ikon lama di cache).
