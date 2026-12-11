# Jawaban Konsep — Pertemuan 11–12 (Pemrograman Web 1)

## 1. Mengapa deretan card perlu `h-100`, dan apa fungsi `mt-auto` pada tombol card?
Kelas `h-100` membuat setiap card dalam satu baris memiliki tinggi yang sama dengan card tertinggi sehingga tata letaknya rata. Sementara itu, `mt-auto` (bersama `d-flex flex-column` pada wadah card) mendorong tombol ke bagian bawah card agar posisi tombol sejajar meskipun panjang teks di setiap card berbeda.

## 2. Sebutkan empat cara modal Bootstrap dapat ditutup dan opsi yang mencegah dua di antaranya.
Empat cara modal Bootstrap dapat ditutup adalah:
1. Mengklik tombol tutup (`×`) pada header modal.
2. Mengklik tombol yang memiliki atribut `data-bs-dismiss="modal"`.
3. Mengklik area *backdrop* (latar gelap di luar modal).
4. Menekan tombol `Esc` pada keyboard.

Untuk mencegah modal tertutup saat klik luar *backdrop* dan saat menekan `Esc`, gunakan atribut `data-bs-backdrop="static"` dan `data-bs-keyboard="false"`.

## 3. Jelaskan manfaat `event.relatedTarget` pada event `show.bs.modal`.
Properti `event.relatedTarget` mengacu pada elemen pemicu (misalnya tombol pada baris tabel tertentu) yang membuka modal. Manfaatnya adalah satu modal yang sama dapat dipakai ulang untuk banyak baris data dan mengisi isinya secara dinamis sesuai atribut `data-*` milik tombol yang diklik (ditulis menggunakan `textContent` agar aman).

## 4. Apa perbedaan perilaku `offcanvas` dan `offcanvas-lg` di layar 375 px dan 1280 px?
- Pada **`offcanvas`**, panel selalu berperilaku sebagai panel geser tersembunyi di semua ukuran layar sampai dipicu.
- Pada **`offcanvas-lg`**, di layar `375 px` (`< 992 px`) panel bersifat tersembunyi dan muncul sebagai panel geser saat tombol Menu ditekan, sedangkan di layar `1280 px` (`>= 992 px`) isinya tampil biasa/statis di dalam layout kolom.

## 5. Mengapa sidebar dashboard sebaiknya hanya berisi navigasi?
Sidebar dikhususkan untuk navigasi antar-halaman agar struktur antarmuka jelas dan konsisten, sementara filter, statistik, dan tombol aksi milik halaman diletakkan di area konten utama (`<main>`). Selain itu, di layar kecil konten utama dapat langsung didahulukan dan area konten memperoleh ruang yang maksimal.

## 6. Apa perbedaan event `input` dan `change` pada kotak pencarian?
Event `input` terjadi langsung pada setiap ketikan, hapusan, atau tempelan (*paste*), sehingga sesuai untuk pencarian *real-time*. Event `change` baru terjadi setelah nilai berubah dan elemen kehilangan fokus (atau saat pilihan pada `<select>` diganti).

## 7. Kapan memakai toast, alert, dan modal? Beri contoh SIAKAD untuk masing-masing.
- **Toast:** Dipakai untuk konfirmasi singkat yang tidak menghentikan alur kerja dan hilang otomatis, misalnya *"Data Rina Aulia tersimpan."*
- **Alert:** Dipakai untuk informasi esensial atau kesalahan formulir yang perlu diperhatikan di halaman, misalnya *"NIM 2310010099 sudah terdaftar."*
- **Modal:** Dipakai untuk keputusan yang harus diambil sekarang atau dialog interaktif yang menahan fokus sampai direspons, misalnya konfirmasi *"Hapus data Rina Aulia?"* atau modal *Detail* / *Tambah Mahasiswa*.
```[cite: 2, 3, 4, 5, 6, 7, 9, 10, 18]

Semangat ngebutnya ya, semoga beres tepat waktu sebelum besok pagi! Kalau masih ada bagian yang perlu dirapikan lagi, kabari saja.
