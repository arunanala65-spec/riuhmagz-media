# RIUH MAGZ Media

Repo publik khusus file media publik [RIUH MAGZ](https://riuhmagz.my.id).
Isinya hanya gambar yang memang sudah tayang publik (cover artikel, avatar
penulis, dan varian ukurannya). Tidak ada kode, kredensial, atau file privat
di repo ini — jangan pernah menambahkan file semacam itu.

## Struktur path

Semua file ada di folder `media/` dengan nama file yang sama persis seperti
di bucket Supabase `media` sebelumnya, contoh:

- `media/cover-walisongo-bukan-pesulap.jpg` — gambar original
- `media/cover-walisongo-bukan-pesulap-800x600.jpg` — varian card
- `media/cover-walisongo-bukan-pesulap-400x300.jpg` — varian thumbnail
- `media/cover-walisongo-bukan-pesulap-1600x900.jpg` — varian hero

Varian ukuran memakai akhiran `-400x300`, `-800x600`, atau `-1600x900`
sebelum ekstensi. File tanpa akhiran ukuran adalah originalnya.

## URL publik

Setelah repo terbit, file bisa diakses lewat:

- Raw GitHub: `https://raw.githubusercontent.com/arunanala65-spec/riuhmagz-media/main/media/<nama-file>`
- jsDelivr CDN: `https://cdn.jsdelivr.net/gh/arunanala65-spec/riuhmagz-media@main/media/<nama-file>`

Untuk produksi, sajikan lewat Cloudflare (mis. `media.riuhmagz.my.id`)
dengan cache panjang supaya GitHub tidak jadi CDN utama.

## Aturan

- Hanya media yang sudah siap tayang publik. Riwayat git bersifat permanen:
  file yang pernah ter-commit tetap bisa diakses walau kemudian dihapus.
- Jangan commit `.env`, token, API key, atau file konfigurasi apa pun.
  `.gitignore` di repo ini sudah memblokir pola-pola tersebut.
- Media baru ditambahkan lewat commit biasa ke folder `media/`.
