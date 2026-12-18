<div align="center">

⛅ CuacaKita
Cek cuaca Indonesia hari ini, per jam, dan 7 hari ke depan — tanpa ribet, tanpa API key.

[Live Demo](https://rasstcrypt.github.io/app-weather/)
[JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[Open-Meteo](https://open-meteo.com)

</div>

Tentang
CuacaKita adalah aplikasi cuaca berbahasa Indonesia yang menampilkan
cuaca saat ini, forecast per jam selama 24 jam, dan forecast 7 hari untuk
kota mana pun. Dibangun ulang dari project lama app-weather (Januari 2024)
yang dulu hanya menampilkan cuaca satu kota.

Versi ini ditulis ulang dari nol: pindah dari OpenWeather ke
Open-Meteo supaya tidak ada API key yang terekspos
di repo publik, ditambah forecast per jam dan 7 hari, geolocation,
kota favorit, dan antarmuka yang sepenuhnya berbahasa Indonesia.

Fitur
🔍 Cari kota dengan saran otomatis saat mengetik
📍 Lokasi saya — pakai geolocation browser
🕐 Per jam — 24 jam ke depan, lengkap dengan peluang hujan
📅 7 hari — suhu minimum/maksimum dan peluang hujan per hari
⭐ Kota favorit — tersimpan di browser lewat localStorage
🏙️ Kota cepat — Medan, Jakarta, Bandung, Surabaya, Yogyakarta, Makassar, Denpasar
🌡️ Satuan °C / °F — bisa diganti kapan saja
🎨 Background dinamis — berubah mengikuti kondisi: siang, senja, malam, hujan
📱 Responsif — nyaman di HP dan desktop
🔑 Tanpa API key — data dari Open-Meteo, gratis dan terbuka
Teknologi
Bagian	Teknologi
Struktur	HTML5
Tampilan	CSS3 — glassmorphism, background gradasi dinamis
Logika	JavaScript vanilla, tanpa framework dan tanpa build step
Data cuaca	Open-Meteo Forecast API
Pencarian kota	Open-Meteo Geocoding API
Font	Plus Jakarta Sans
Hosting	GitHub Pages
Cara menjalankan
Tidak perlu install apa pun dan tidak perlu API key.

git clone https://github.com/RasstCrypt/app-weather.git
cd app-weather
Lalu buka index.html di browser. Kalau mau lewat server lokal:

npx serve .
Struktur project
app-weather/
├── index.html   # struktur halaman
├── style.css    # tampilan: glassmorphism + background dinamis
├── app.js       # logika: geocoding, forecast, favorit, satuan suhu
└── README.md
Cara kerjanya
Nama kota yang diketik dikirim ke Geocoding API Open-Meteo untuk
mendapatkan koordinatnya.
Koordinat itu dipakai memanggil Forecast API untuk cuaca saat ini,
data per jam, dan data harian 7 hari dalam satu request.
Kode cuaca WMO dari API diterjemahkan ke label Bahasa Indonesia
(misalnya kode 61 menjadi "Hujan ringan") beserta ikonnya.
Kota favorit, kota terakhir, dan pilihan satuan disimpan di
localStorage, jadi kunjungan berikutnya langsung membuka kota yang sama.
Roadmap
 Grafik suhu per jam
 Indeks UV dan kualitas udara
 Mode offline / PWA
 Bahasa Inggris sebagai pilihan
Lisensi
MIT — bebas dipakai dan dimodifikasi.

<div align="center">

Dibangun oleh RasstCrypt ·
Data cuaca dari Open-Meteo

</div>

