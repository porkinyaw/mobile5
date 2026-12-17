# AGENTS.md

## Proyek

Aplikasi mobile Flutter untuk praktikum Pemrograman Mobile Lanjutan. Utamakan kode sederhana dan konsisten.

## Aturan

* **Kerjakan hanya yang diminta.** Jangan mengubah, menambah fitur, melakukan refactor, atau memasang dependency di luar instruksi.
* Gunakan Flutter bawaan dan `setState()`; tanpa arsitektur atau state management tambahan.
* Semua route didefinisikan di `lib/main.dart` menggunakan Navigator bawaan; jangan membuat route alias.
* Satu halaman satu file di `lib/pages/`; UI dan state lokal berada di file tersebut.
* Jika memakai API, pisahkan GET/POST ke method di file halaman yang sama.
* Ikuti tema aplikasi; jangan menetapkan warna berbeda secara sembarangan.
* Untuk fitur baru, buat `docs/features/nama-fitur.md` berisi deskripsi dan spesifikasi singkat, lalu tambahkan referensinya pada indeks di bawah. Perubahan fitur memperbarui dokumen yang sama.
* Baca hanya dokumentasi dan kode yang relevan dengan tugas.
* Mendefinisikan keluaran kode dengan memerhatikan http status code.

## Warna

* Primary: `#C93F2A`
* Accent: `#6D9773`
* Background: `#F8F9FC`
* Surface: `#FFFFFF`
* Text: `#OC3B2E`

Warna tambahan:

* Success (status code 200): #6D9773
* Error (status code 400): #D9534F
* Warning status code 500): #F4B740
* Info: #4A90E2
* Divider: #E5ECE8



Definisikan tema secara terpusat di `main.dart` dan gunakan `Theme.of(context)` pada halaman.

## Route \& Navigasi

Semua route menggunakan string literal langsung tanpa route alias



## Indeks Fitur



