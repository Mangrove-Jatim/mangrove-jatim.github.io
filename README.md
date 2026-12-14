# WebGIS Mangrove Jawa Timur

Dashboard inventarisasi dan visualisasi spasial lokasi mangrove di Jawa Timur.

## Struktur

- `index.html` — halaman utama dashboard.
- `dashboard.html` — salinan dashboard.
- `peta/index.html` — peta interaktif hasil ekspor QGIS2Web.
- `peta/css/`, `peta/js/`, `peta/data/`, `peta/legend/`, `peta/custom_code/`, dan folder lain — aset pendukung peta.

## Publikasi GitHub Pages

1. Ekstrak ZIP ini.
2. Buat repository baru di GitHub. Untuk akun GitHub Free, repository harus bersifat **Public** agar GitHub Pages dapat digunakan.
3. Di repository, pilih **Add file → Upload files**.
4. Unggah semua isi folder hasil ekstrak ini ke tingkat utama repository: `index.html`, `dashboard.html`, `.nojekyll`, `PETUNJUK_GITHUB_PAGES.txt`, dan folder `peta`.
5. Pilih **Commit changes**.
6. Buka **Settings → Pages**.
7. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/(root)`, lalu **Save**.
8. Kunjungi alamat situs yang ditampilkan pada halaman Pages.

`index.html` tingkat utama sudah disiapkan sebagai dashboard. Dashboard memuat peta melalui `peta/index.html`. Jangan mengubah susunan folder di dalam `peta` karena peta merujuk aset dengan alamat relatif.

## Catatan data

Dataset memuat 48 polygon pada 15 kabupaten/kota. Luas yang ditampilkan merupakan luas polygon hasil identifikasi/digitasi visual untuk lokasi yang dipetakan dan tidak otomatis mewakili seluruh tutupan mangrove pada wilayah administrasi terkait. Sumber dataset pada atribut adalah Data DKP dan Identifikasi Mandiri.
