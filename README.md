# Bentrok News — Portal Berita Gratis

## Cara menjalankan
1. Ekstrak ZIP.
2. Buka `index.html` dengan Chrome/Firefox.
3. Klik menu **Admin**.
4. Kata sandi demo: `admin123`.
5. Buat, edit, dan hapus berita dari dashboard.

## Cara menerbitkan gratis
1. Buat akun GitHub.
2. Buat repository baru, misalnya `bentroknews`.
3. Unggah `index.html` ke repository.
4. Buka **Settings → Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**, pilih `main` dan folder `/ (root)`, lalu Save.
6. GitHub akan memberi alamat gratis seperti `https://username.github.io/bentroknews/`.

Alternatif: unggah folder ini ke Netlify Drop untuk memperoleh subdomain `*.netlify.app`.

## Catatan penting sebelum dipakai sungguhan
Versi ini adalah prototipe front-end. Data artikel disimpan di localStorage browser. Artinya:
- Artikel yang dibuat admin tersimpan pada browser/perangkat yang digunakan.
- Perubahan tidak otomatis muncul di perangkat pembaca lain.
- Login admin demo (`admin123`) bukan autentikasi aman dan tidak boleh dianggap sebagai perlindungan untuk situs publik.
- Konten awal hanyalah contoh tampilan, bukan berita faktual untuk diterbitkan.

Agar menjadi portal berita publik sungguhan dengan admin aman, artikel tersimpan di server/database dan dapat diakses semua pembaca, tahap berikutnya adalah menghubungkan backend gratis (misalnya Supabase) dan mengaktifkan autentikasi admin. Jangan masukkan data rahasia ke versi demo ini.

## Kustomisasi
Ganti nama `Bentrok News` di `index.html` untuk mengganti nama portal. Ubah warna melalui variabel CSS di bagian `:root`.
