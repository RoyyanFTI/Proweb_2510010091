# Konsep Pertemuan 11–12: Pemrograman Web 1 (TIF1303)

## Bagian A — Konsep (7 Soal)

1. **Mengapa deretan card perlu `h-100`, dan apa fungsi `mt-auto` pada tombol card?**
   - `h-100` menyamakan tinggi seluruh `.card` dalam satu baris mengikuti card yang paling tinggi agar tata letaknya rata.
   - `mt-auto` (bersama `d-flex flex-column` pada `.card-body`) mendorong tombol ke bagian bawah card agar sejajar meski panjang isi tiap card berbeda.

2. **Sebutkan empat cara modal Bootstrap dapat ditutup dan opsi yang mencegah dua di antaranya.**
   - Empat cara menutup modal: klik tombol tutup (`×` / `data-bs-dismiss="modal"`), klik area *backdrop* di luar modal, tekan tombol `Esc`, atau tutup lewat kode JavaScript (`Modal.hide()`).
   - Opsi yang mencegah tutup saat klik luar dan tombol `Esc`: `data-bs-backdrop="static"` dan `data-bs-keyboard="false"`.

3. **Jelaskan manfaat `event.relatedTarget` pada event `show.bs.modal`.**
   - Mengambil elemen tombol pemicu yang membuka modal sehingga satu modal bisa dipakai untuk banyak baris data dengan membaca atribut `data-*` (`e.relatedTarget.dataset...`) dan menampilkannya lewat `textContent`.

4. **Apa perbedaan perilaku `offcanvas` dan `offcanvas-lg` di layar 375 px dan 1280 px?**
   - `offcanvas` selalu berupa panel geser tersembunyi (kecuali diatur lain).
   - `offcanvas-lg` aktif sebagai panel geser tersembunyi di bawah `992 px` (`375 px` dibuka lewat tombol Menu), sedangkan di `>= 992 px` (`1280 px`) tampil normal sebagai kolom layout (`col-lg-2`) dengan header offcanvas dan tombol Menu tersembunyi otomatis.

5. **Mengapa sidebar dashboard sebaiknya hanya berisi navigasi?**
   - Agar pemisahan area jelas (*header*, *sidebar* khusus navigasi antar-halaman, dan *content area* untuk judul, filter, statistik, tabel, serta aksi), sehingga area konten utama lebih luas dan mudah dipindai.

6. **Apa perbedaan event `input` dan `change` pada kotak pencarian?**
   - `input` langsung jalan setiap ada perubahan nilai (setiap ketik, hapus, atau *paste*), cocok untuk pencarian *real-time*.
   - `change` baru jalan setelah perubahan selesai dan input kehilangan fokus (atau saat nilai `<select>` berubah).

7. **Kapan memakai toast, alert, dan modal? Beri contoh SIAKAD untuk masing-masing.**
   - **Toast:** konfirmasi singkat yang tidak mengganggu kerja dan hilang otomatis (contoh: *"Rina Aulia berhasil ditambahkan."*).
   - **Alert:** informasi penting atau pesan kesalahan/validasi yang perlu dilihat pengguna (contoh: *"NIM 2310010099 sudah terdaftar. Periksa kembali isian."*).
   - **Modal:** interaksi fokus seperti form input atau keputusan/konfirmasi yang perlu direspons dulu (contoh: *"Hapus data Rina Aulia?"* atau *Detail Mahasiswa*).

## Tantangan Discovery Learning (3 Soal)

1. **Pasang `autofocus` pada input NIM di dalam modal. Apakah kursor berada di input saat modal terbuka? Event apa yang memperbaikinya?**
   - Tidak otomatis terfokus dengan andal saat modal terbuka karena transisi animasi/penempatan fokus modal Bootstrap.
   - Diperbaiki dengan memanggil `.focus()` pada input di dalam event `shown.bs.modal`.

2. **Ambil daftar baris tabel sekali di luar fungsi `saring()`. Setelah menambah mahasiswa baru, apakah baris baru ikut tersaring? Mengapa?**
   - Tidak ikut tersaring pada baris baru jika daftar baris diambil sekali di luar fungsi, karena variabel tersebut menyimpan snapshot lama sebelum `tbody.prepend(tr)` menambahkan baris baru ke DOM (kecuali memakai koleksi hidup seperti `tbody.rows` atau membaca ulang di dalam `saring()`).

3. **Ketik "aktif" di kotak pencarian. Mengapa baris Non-aktif ikut tampil, dan bagaimana membatasi pencarian ke kolom NIM dan Nama saja?**
   - Karena pencarian sebelumnya memeriksa seluruh `tr.textContent`, yang juga memuat teks badge status `"Non-aktif"` (mengandung kata `"aktif"`).
   - Batasi dengan mengambil teks khusus kolom NIM (`tr.cells[0].textContent`) dan kolom Nama (`tr.cells[1].textContent`) saja.