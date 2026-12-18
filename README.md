<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:38bdf8,100:bae6fd&height=190&section=header&text=CuacaKita&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Hujan%20atau%20panas%3F%20Cek%20dulu%2C%20baru%20keluar.&descAlignY=60&descSize=17" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&duration=2600&pause=900&color=0ea5e9&center=true&vCenter=true&width=620&lines=Ketik+nama+kota%2C+cuacanya+keluar;Data+langsung+dari+OpenWeather;Suhu%2C+angin%2C+kelembapan%2C+lengkap;Ringan.+Tanpa+framework." alt="Typing SVG"/>
</a>

<br/>

[![Live Demo](https://img.shields.io/badge/▶%20Coba%20Langsung-rasstcrypt.github.io-0ea5e9?style=for-the-badge&logo=githubpages&logoColor=white)](https://rasstcrypt.github.io/app-weather/)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![OpenWeather](https://img.shields.io/badge/API-OpenWeather-eb6e4b?style=for-the-badge)

</div>

---

## 🌦️ Cuaca hari ini, tanpa basa-basi

Ketik nama kota, tekan cari, selesai. Suhu sekarang, kondisi langit,
kelembapan, sama kecepatan angin langsung muncul. Nggak ada iklan,
nggak ada pop-up "aktifkan notifikasi", nggak ada artikel
"5 fakta mengejutkan tentang hujan".

```
        \   /
     `.  \ | /  .'
       `.  ☀️  .'        Medan, Indonesia
     ───  ─────  ───     31°C · Cerah berawan
       .'  / | \  `.     Terasa seperti 35°C
     .'  /  |  \  `.     💧 74%    🌬️ 3.6 m/s
        /   |   \
```

## ✨ Yang ditampilkan

| Data | Keterangan |
|---|---|
| 🌡️ **Suhu** | Suhu sekarang dalam °C, plus "terasa seperti" |
| ☁️ **Kondisi** | Cerah, berawan, hujan, badai — dengan ikonnya |
| 💧 **Kelembapan** | Persentase kelembapan udara |
| 🌬️ **Angin** | Kecepatan angin dalam m/s |
| 📍 **Kota & negara** | Konfirmasi kota yang kamu cari beneran ketemu |
| ⚠️ **Kota nggak ketemu** | Pesan error yang jelas, bukan layar kosong |

## 🔁 Cara kerjanya

```mermaid
flowchart LR
    A[⌨️ Ketik nama kota] --> B[🔍 Cari]
    B --> C[🌐 OpenWeather API]
    C -->|JSON| D[🧩 Parse data]
    D --> E[🎨 Render ke layar]
    C -->|404| F[⚠️ Kota tidak ditemukan]
    F --> A
```

Satu kali `fetch`, satu respons JSON, langsung dirender. Nggak ada
state management, nggak ada build step. HTML, CSS, JavaScript, selesai.

## 🛠️ Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=html,css,js,git,github,vscode&perline=6" />

</div>

| Bagian | Teknologi |
|---|---|
| Struktur | HTML5 |
| Tampilan | CSS3 |
| Logika | JavaScript — `fetch` + async/await |
| Data | OpenWeather API |
| Hosting | GitHub Pages |

## 🚀 Jalanin sendiri

```bash
git clone https://github.com/RasstCrypt/app-weather.git
cd app-weather
```

Buka `index.html` di browser. Buat data cuaca beneran, kamu butuh
API key gratis dari [OpenWeather](https://openweathermap.org/api),
terus masukkan ke variabel `API_KEY` di `app.js`.

```
app-weather/
├── index.html   # struktur halaman dan kolom pencarian
├── style.css    # tampilan kartu cuaca
├── app.js       # fetch API dan render data
├── images/      # ikon dan aset gambar
└── README.md
```

## 🗺️ Rencana berikutnya

- [ ] 📅 Prakiraan 5 hari
- [ ] 📍 Deteksi lokasi otomatis
- [ ] 🌡️ Toggle °C / °F
- [ ] 🎨 Background berubah ikut kondisi cuaca
- [ ] 🕐 Prakiraan per jam

---

<div align="center">

**Dibangun oleh [RasstCrypt](https://github.com/RasstCrypt)** 🇮🇩
<br/>
<sub>Hujan atau panas? Cek dulu, baru keluar.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:bae6fd,50:38bdf8,100:0ea5e9&height=100&section=footer" width="100%"/>

</div>
