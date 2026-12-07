# UPDATE — MUSEVERSE Boardroom Layout Test

## Version 0.1.0 — 7 Desember 2026
- Membuat prototipe HTML baru untuk uji Boardroom.
- Menggunakan layout kantor master yang dikirim pengguna (1536 × 865).
- Menempatkan meja Boardroom di area tengah.
- Menyusun enam kursi: tiga orientasi SE pada sisi jauh dan tiga orientasi NW pada sisi dekat.
- Memisahkan setiap kursi menjadi chair base, seat, dan back.
- Menempatkan karakter Idle SE/NW sebagai layer terpisah.
- Mengonversi aset runtime ke WebP kualitas 90 dengan alpha/transparansi.
- Menambahkan tombol debug untuk melihat anchor titik kursi.

## Batasan versi ini
- Pose karakter masih statis (frame Idle 01), belum animasi.
- Posisi dan skala masih tahap uji visual, belum final.
- Belum ada Movement System, collision, skenario ruangan, atau depth sorting dinamis.
- Layer meja menggunakan satu gambar utuh; pemisahan table-front/table-back belum dibuat.
