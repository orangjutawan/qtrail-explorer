# QTrail Explorer

![QTrail Explorer logo](assets/logo.svg)

**Follow the trail of wallet activity on QMS Testnet.**
**Ikuti jejak aktivitas wallet di QMS Testnet.**

QTrail Explorer adalah aplikasi web statis untuk memantau aktivitas wallet di
**QMS Testnet** (Chain ID `19480`). Berbeda dari explorer resmi yang fokus ke
blok dan transaksi mentah, QTrail fokus ke **wallet**: peta aktivitas 12 minggu,
aliran dana, insight, dan perubahan sejak kunjungan terakhir.

> ⚠️ QTrail Explorer **bukan explorer resmi QMS**. Data live diambil dari API
> publik [QMSScan](https://testnet.qmsscan.io) (Blockscout API v2).
> Watchlist hanya tersimpan di `localStorage` browser pengunjung — tidak ada
> server, tidak ada akun, tidak ada data yang dikirim ke mana pun selain
> permintaan baca ke API QMSScan.

## Screenshot

| Beranda (desktop) | Beranda (HP) |
| --- | --- |
| ![Home desktop](docs/screenshots/home-desktop.png) | ![Home mobile](docs/screenshots/home-mobile.png) |

| Detail wallet | Detail blok |
| --- | --- |
| ![Wallet detail](docs/screenshots/wallet-detail.png) | ![Block detail](docs/screenshots/block-93215.png) |

## Fitur

- **Statistik jaringan live** — total blok, transaksi, alamat, rata-rata waktu
  blok, gas, blok final; auto-refresh 30 detik.
- **Blok & transaksi terbaru** di beranda.
- **Pencarian** alamat wallet, hash transaksi, atau nomor blok
  (tekan `/` untuk fokus ke pencarian).
- **Panduan pengguna baru** dengan contoh wallet aktif terbaru dan contoh
  kontrak QwapRouter yang sangat padat.
- **Watchlist lokal** — tambah, beri nama, sematkan, hapus, refresh;
  ringkasan hari ini (UTC) dan **perubahan sejak kunjungan terakhir**.
- **Detail wallet** — saldo QMS, token ERC-20, transaksi
  masuk/keluar/kontrak dengan jumlah dan lawan transaksi, muat transaksi
  lebih lama, ekspor CSV.
- **Peta aktivitas 12 minggu** (Senin–Minggu, UTC) yang bisa diketuk untuk
  menyaring transaksi per hari, plus hari aktif, streak, hari tersibuk, dan
  perbandingan minggu ini vs minggu lalu.
- **Insight wallet** — umur wallet, lawan unik, kontrak tersering, jam paling
  aktif (UTC), jenis aktivitas, aliran dana 12 minggu, lawan transaksi teratas.
- **Detail transaksi** — status, nilai, biaya, metode, perpindahan token,
  transaksi internal.
- **Detail blok** — seluruh transaksi dalam blok, label aktivitas
  (Swap/Transfer/Likuiditas/Approve/Deploy/Klaim/Mint/Kontrak), filter per
  aktivitas, penanda wallet terpantau yang ada di blok itu, dan kolom
  "cek blok lain".
- **Dwibahasa EN/ID** — pilihan tersimpan, default mengikuti bahasa browser.
- **Semua waktu UTC** dan berlabel jelas.
- **Link bisa dibagikan** — `#/wallet/0x…`, `#/block/93215`, `#/tx/0x…`.
- **Tahan wallet padat** — render bertahap dan penanda jujur bila data
  terpotong (diuji memakai QwapRouter dengan jutaan transaksi).
- Pesan error API yang jelas dengan tombol **Coba lagi**.

## Cara menjalankan lokal

Tidak perlu build, tidak perlu `npm install`. Cukup server statis apa pun:

```bash
# Python
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

atau buka `index.html` langsung di browser (beberapa browser membatasi
`fetch` dari `file://`, jadi server lokal lebih disarankan).

## Cara upload ke GitHub + GitHub Pages (untuk pemula)

1. Buka [github.com](https://github.com), login, klik **+** di kanan atas →
   **New repository**.
2. Nama repo: `qtrail-explorer` (boleh nama lain). Pilih **Public**.
   **Jangan** centang "Add a README file" (repo harus kosong dulu).
   Klik **Create repository**.
3. Di halaman repo kosong, klik tautan **uploading an existing file**.
4. Seret (drag & drop) **isi folder ini** ke area upload:
   `index.html`, `style.css`, `app.js`, `README.md`, `LICENSE`, `.nojekyll`,
   folder `assets`, dan folder `docs`.
   - Kalau file-nya kamu unduh satu-satu: upload dulu file-file di root,
     lalu buat folder `assets` (tombol **Add file → Create new file**, ketik
     `assets/logo.svg` — garis miring otomatis membuat folder) dan ulangi
     untuk `assets/favicon.svg` dan screenshot di `docs/screenshots/`.
   - `.nojekyll` adalah file kosong; kalau sulit diupload, buat lewat
     **Add file → Create new file**, nama `.nojekyll`, isi dikosongkan.
5. Klik **Commit changes**.
6. Buka tab **Settings** di repo → menu kiri **Pages**.
7. Di bagian **Build and deployment → Source**, pilih
   **Deploy from a branch**. Branch: `main`, folder: `/ (root)`. Klik **Save**.
8. Tunggu 1–2 menit, refresh halaman Pages. Link demo kamu muncul, bentuknya:
   `https://usernamekamu.github.io/qtrail-explorer/`
9. Selesai. Setiap kali kamu mengubah file di repo, GitHub Pages otomatis
   memperbarui demo dalam beberapa menit.

Link langsung yang bisa dibagikan dari demo:

```text
https://usernamekamu.github.io/qtrail-explorer/#/wallet/0x...
https://usernamekamu.github.io/qtrail-explorer/#/block/93215
https://usernamekamu.github.io/qtrail-explorer/#/tx/0x...
```

## Teknologi & data

- HTML + CSS + JavaScript murni, tanpa framework dan tanpa build step.
- Data: `https://testnet.qmsscan.io/api/v2` (Blockscout API v2, publik,
  CORS terbuka). Endpoint utama: `/stats`, `/main-page/blocks`,
  `/main-page/transactions`, `/addresses/{address}` (+ `/counters`,
  `/token-balances`, `/transactions`, `/token-transfers`),
  `/blocks/{height}` (+ `/transactions`), `/transactions/{hash}`
  (+ `/token-transfers`, `/internal-transactions`).
- Watchlist, bahasa, pencarian terakhir, dan baseline "sejak kunjungan
  terakhir" disimpan di `localStorage` browser pengunjung.

## Kejujuran soal pembuatan

Project ini dibangun dengan **bantuan AI** (*AI-assisted development* /
*vibe coding*): **NextOrja** sebagai pengarah produk — menentukan fitur,
gaya visual, dan menilai hasil — dan AI yang menulis kodenya. Kode di repo
ini adalah versi statis yang ditulis ulang untuk GitHub Pages dari prototipe
yang sebelumnya berjalan di Muse.

## Roadmap singkat

- Notifikasi aktivitas wallet terpantau.
- Label/tag wallet dan perbandingan multi-wallet.
- Detail token dan kontrak.
- Dukungan mainnet bila QMS mainnet tersedia.

## Lisensi

[MIT](LICENSE) © NextOrja

---

## English summary

**QTrail Explorer** is a static, dependency-free web app for tracking wallet
activity on **QMS Testnet** (Chain ID `19480`): live network stats, latest
blocks/transactions, search by wallet/tx/block, a localStorage watchlist with
today (UTC) summaries and since-last-visit changes, wallet detail with a
12-week UTC activity heatmap, insights, fund flow, CSV export, block detail
with activity labels and tracked-wallet detection, EN/ID toggle, all times in
UTC, and shareable hash links (`#/wallet/0x…`, `#/block/93215`, `#/tx/0x…`).

Data comes from the public QMSScan Blockscout API v2
(`https://testnet.qmsscan.io/api/v2`). It is **not an official QMS explorer**.
No server, no accounts: the watchlist never leaves the visitor's browser.

Run locally with any static server (e.g. `python3 -m http.server 8000`), or
deploy to GitHub Pages: create a public repo, upload these files, then
**Settings → Pages → Deploy from a branch → `main` / `(root)`**.

Built with AI assistance (vibe coding), directed by NextOrja.
MIT licensed.
