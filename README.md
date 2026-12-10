# Ruang Cerita Menarik — Frontend
File: index.html, style.css, app.js. Frontend statis HTML/CSS/JavaScript dengan tampilan Dark Cinematic, tiga kategori, formulir bertahap, pertanyaan dinamis dari CATEGORY_QUESTIONS, dan pengiriman ke Google Apps Script.

## Menjalankan
Unggah ketiga file ke hosting statis (contoh GitHub Pages) dalam folder yang sama. Uji dari URL hosting, bukan hanya file://.

## Backend
URL Apps Script sudah disetel pada baris pertama app.js. Ganti jika deployment berubah.

## Uji sebelum publikasi
- GET `?action=questions&category=curhatan`, `horor`, `sukses`.
- Kirim satu data uji non-pribadi.
- Pastikan data muncul di STORY_INBOX, STORY_IDENTITY, STORY_ANSWERS, STORY_CONSENT.
- Uji dari domain hosting. Browser dapat membatasi pembacaan respons lintas-origin Apps Script; jika gagal, periksa spreadsheet sebelum mencoba ulang agar tidak membuat data ganda.
- Tidak ada unggah lampiran. Izin publikasi terpisah dari izin penyimpanan.
