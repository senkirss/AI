# Rangkum: arah desain

Status: proposal. Arah ini disusun dari jenis produk (alat belajar) dan bisa diganti kapan saja.

## Design Read

Reading this as: ruang belajar untuk pelajar dan pengajar Indonesia, dengan bahasa visual editorial kertas dan tinta, dial ENERGY 1 / RHYTHM 2 / MOTION 1.

## Identitas

- Nama: Rangkum.
- Peran: meja belajar, bukan dashboard SaaS.
- Sifat: tenang, teliti, tidak banyak bicara.
- Motif: nomor bagian dan garis tipis seperti handout kuliah.

## Palet

- Kertas: `#F6F1E7`
- Permukaan: `#FFFDF8`
- Tinta: `#211D17`
- Teks redup: `#6E6456`
- Aksen: `#9A3412` (rust)
- Sukses: `#2F6B4F`
- Bahaya: `#B42318`
- Garis: `#D9CFBD`
- Garis kuat: `#8A7E6D`

Alasan: warna kertas dan tinta menempatkan produk sebagai alat baca, bukan aplikasi neon. Aksen rust dipakai hanya untuk aksi utama dan penanda bagian.

## Tipografi

- Judul: Fraunces, serif. Alasan: memberi rasa editorial dan akademik.
- Isi: IBM Plex Sans. Alasan: mudah dibaca untuk teks panjang dan angka.
- Skala memakai `clamp()` agar tetap nyaman di ponsel.

## Bentuk

- Radius: 8px input, 10px tombol, 14px panel. Tidak semua elemen pill.
- Bayangan: hanya dialog dan toast. Panel memakai garis 1px.
- Animasi: transisi 160ms pada hover dan fokus. Tidak ada animasi berulang kecuali indikator loading.

## Tema

Aplikasi sengaja memakai tema terang seperti kertas. Alasannya, produk ini dipakai untuk membaca dan mengerjakan soal dalam waktu lama, dan permukaan kertas lebih nyaman untuk teks panjang daripada latar gelap.

## Dials

- ENERGY 1: tenang, tidak berteriak.
- RHYTHM 2: konsisten dengan beberapa jeda komposisi.
- MOTION 1: hanya hover, fokus, dan transisi status.
