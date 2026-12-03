# Rangkum

Alat belajar untuk mengubah PDF, DOCX, atau TXT menjadi ringkasan terstruktur dan kuis latihan. Ringkasan dan soal disusun dari isi dokumen yang diunggah.

## Isi repository

- `index.html`: antarmuka.
- `styles.css`: tampilan.
- `app.js`: parser dokumen, kuis, library, dan ekspor.
- `api/chat.js`: fungsi serverless Vercel untuk memanggil Gemini.
- `lib/gemini.js`: prompt, validasi JSON, dan fallback model.
- `vercel.json`: pengaturan fungsi Vercel.
- `DESIGN.md`: arah desain.
- `.nojekyll`: menonaktifkan pemrosesan Jekyll di GitHub Pages.

## Deploy backend ke Vercel

1. Buka Vercel, lalu import repository `senkirss/AI`.
2. Framework Preset: pilih **Other** jika tersedia. Jika tidak, biarkan deteksi otomatis.
3. Buka **Settings -> Environment Variables**. Tambahkan:
   - Key: `GEMINI_API_KEY`
   - Value: API key dari Google AI Studio
   - Environment: `Production`
4. Klik **Save**, lalu **Redeploy**.
5. Setelah status **Ready**, tes endpoint:

```bash
curl -X POST https://PROYEK.vercel.app/api/chat \
  -H "Content-Type: application/json" \
  -d "{\"mode\":\"ping\"}"
```

Jawaban yang diharapkan:

```json
{ "ok": true, "hasKey": true, "models": ["gemini-2.5-flash", "gemini-2.0-flash", "gemini-1.5-flash"] }
```

Jika `hasKey` bernilai `false`, environment variable belum terbaca. Periksa nilainya, lalu redeploy.

### Jika respons masih berasal dari versi lama

Pesan seperti `Server belum dikonfigurasi (GEMINI_API_KEY kosong).` berasal dari kode lama. Artinya project Vercel belum memakai commit terbaru, biasanya karena preset masih **Express** dan build lama dipertahankan.

1. Buka **Settings -> General**.
2. Set **Framework Preset** ke **Other**.
3. Kosongkan **Build Command** dan **Output Directory** (biarkan default).
4. Buka **Deployments**, klik **Redeploy** pada commit terbaru, dan jangan pakai build cache.
5. Pastikan deployment baru memuat commit terbaru dari branch `main`.

Jika project belum terhubung ke GitHub, hubungkan repository `senkirss/AI` di **Settings -> Git**, atau jalankan `vercel --prod` dari folder project.

## Deploy frontend ke GitHub Pages

1. Buka repository di GitHub.
2. Masuk ke **Settings -> Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
5. Setelah status **Your site is live**, buka `https://senkirss.github.io/AI/`.

File `.nojekyll` sudah ada, jadi seluruh file statis diterbitkan apa adanya.

Setiap kali `app.js` atau `styles.css` berubah, naikkan nilai `?v=` pada tag `<link>` dan `<script>` di `index.html`. GitHub Pages memberi cache 10 menit; tanpa perubahan versi, sebagian pengunjung bisa memakai file lama.

Frontend di GitHub Pages memanggil backend Vercel. Alamat default ada di `app.js`:

```js
const DEFAULT_ENDPOINT = "https://ai-mu-flax.vercel.app/api/chat";
```

Jika nama proyek Vercel berbeda, buka **Pengaturan** di aplikasi, isi alamat backend yang benar, lalu klik **Simpan**. Alamat disimpan di browser.

Jika frontend dibuka dari domain Vercel, aplikasi otomatis memakai `/api/chat` pada domain yang sama.

## Mode otomatis dan gratis

Pengaturan punya empat sumber AI:

- **Otomatis** (default): memakai server Vercel kalau `GEMINI_API_KEY` sudah diatur. Kalau server menjawab 501, aplikasi otomatis beralih ke layanan gratis.
- **Gratis tanpa kunci**: memakai [Pollinations](https://pollinations.ai). Tidak perlu key, tetapi dibatasi sekitar 1 permintaan per 45 detik dan kualitasnya di bawah Gemini.
- **Kunci Gemini sendiri**: memakai key dari browser pengguna.
- **Server saja**: selalu lewat Vercel; menampilkan error kalau key server belum diatur.

Pada mode gratis, teks dokumen dikirim ke layanan pihak ketiga (Pollinations). Jangan unggah dokumen rahasia. Untuk pemakaian serius, pakai key Gemini sendiri atau server sendiri.

## Mode kunci Gemini sendiri

Kalau backend Vercel belum bisa dipakai, aplikasi tetap jalan tanpa server:

1. Buka **Pengaturan** dan masukkan sandi.
2. Pilih **Kunci Gemini sendiri (browser ini)**.
3. Tempel API key dari [Google AI Studio](https://aistudio.google.com/apikey).
4. Klik **Tes koneksi**, lalu **Simpan**.

Key disimpan di `localStorage` browser itu saja. Key tidak masuk repository dan tidak dikirim ke server Rangkum; permintaan dikirim langsung dari browser ke `generativelanguage.googleapis.com`. Mode ini cocok untuk pemakaian pribadi, tetapi jangan dipakai di komputer bersama karena siapa pun yang memakai browser itu bisa membaca key. Untuk kembali ke server, pilih **Server (Vercel)** lalu simpan.

## CORS

Backend hanya menerima permintaan dari:

- `https://senkirss.github.io`
- `http://localhost:*`
- `http://127.0.0.1:*`
- `https://*.vercel.app`

Jika frontend dipasang di domain lain, tambahkan domain itu ke `ALLOWED_ORIGINS` di `api/chat.js`.

## Batasan versi ini

- Ukuran file maksimal 10 MB.
- Teks dipotong pada 120.000 karakter sebelum dikirim ke Gemini.
- Library disimpan di IndexedDB browser, bukan di server.
- Belum ada login, database, dan pembayaran.
- Kuota gratis Gemini berlaku. Jika muncul error 429, tunggu kuota harian pulih atau ganti API key.
- Model yang dipakai: `gemini-2.5-flash`, lalu `gemini-2.0-flash`, lalu `gemini-1.5-flash`.
- Mode gratis dibatasi sekitar 1 permintaan per 45 detik per alamat IP dan maksimal 6 soal per kuis. Buat ringkasan dulu, tunggu sebentar, lalu buat kuis.

## Keamanan

API key server hanya disimpan di Environment Variables Vercel. Jangan menaruhnya di `index.html`, `app.js`, atau file lain yang masuk repository. GitHub akan menolak push yang berisi secret.

Pada mode **Kunci Gemini sendiri**, key disimpan di `localStorage` browser pengguna dan hanya dikirim ke Google. Jangan memakai mode ini di komputer bersama. Key tidak pernah ditulis ke kode atau repository.

Dialog **Pengaturan** meminta sandi sebelum dibuka. Sandi disimpan sebagai hash di `app.js`. Ini hanya penghalang UI di sisi browser, bukan pengamanan server: siapa pun yang bisa membuka aplikasi masih bisa membaca kode dan melewatinya.

Jika key pernah terekspos, hapus key itu di Google AI Studio dan buat yang baru.
