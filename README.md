# RASBARBER V3

Website demo barbershop fiktif untuk portofolio **RASWEB**. Bukan barbershop asli dan tidak menyediakan pemesanan potong rambut.

## Cara menjalankan
Buka `index.html` di browser (perlu internet untuk foto Unsplash dan Google Fonts), atau jalankan server statis:

    python3 -m http.server 8000   # lalu buka http://localhost:8000

Bisa juga di-deploy ke GitHub Pages / hosting statis apa pun; tidak ada langkah build.

## Struktur
    index.html
    css/barber.css      gaya (palet #6F4E37 / #C69C6D / #3B2720)
    js/barber.js        interaksi
    assets/logo.svg, icon.svg   logo & favicon (SVG buatan sendiri)
    CREDITS.md          sumber & lisensi foto
    CHANGELOG-V2-V3.md  laporan perubahan

## Catatan
- Foto dimuat langsung dari `images.unsplash.com` (Unsplash License). Bila ada foto yang tidak tampil, ID-nya dapat diganti di `index.html`.
- Form kontak membuka WhatsApp +62 857-5954-7987 dengan pesan konsultasi pembuatan website.
