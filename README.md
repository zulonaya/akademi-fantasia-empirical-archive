<div align="center">
  <img src="assets/logo-akademi-fantasia.png" alt="Akademi Fantasia Era Klasik (2003–2012)" height="90" />
  &nbsp;&nbsp;&nbsp;
  <img src="assets/logo-akademi-fantasia-2013.png" alt="Akademi Fantasia Era Baharu (2013–2016+)" height="90" />

  <h1>Akademi Fantasia: Arkib Empirikal &amp; Legasi Kejayaan (2003–2026)</h1>
  <p><strong>The Empirical Legacy &amp; Success Archive</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Bahasa-BM%20%7C%20EN-FF8C1A?style=for-the-badge" alt="Bilingual BM/EN" />
    <img src="https://img.shields.io/badge/Alumni-173%20(13%20Musim)-FFD21F?style=for-the-badge&labelColor=14141D" alt="173 Alumni" />
    <img src="https://img.shields.io/badge/Visuals-Chart.js-F01D88?style=for-the-badge&labelColor=14141D" alt="Chart.js" />
    <img src="https://img.shields.io/badge/Deploy-GitHub%20Pages-09090D?style=for-the-badge" alt="GitHub Pages" />
  </p>

  <p>
    <a href="#bahasa-melayu">Bahasa Melayu</a> •
    <a href="#english">English</a> •
    <a href="#enjin-matematik-fcsi--fcsi-model">Model FCSI</a> •
    <a href="#penggunaan--github-pages">Deployment</a>
  </p>
</div>

---

<a id="bahasa-melayu"></a>
## 🇲🇾 Bahasa Melayu (Utama)

**Akademi Fantasia: Arkib Empirikal & Legasi Kejayaan (2003–2026)** ialah halaman web statik interaktif kendiri (*single-file HTML*) yang memetakan impak dan perjalanan kerjaya **173 alumni** merentasi **13 musim Akademi Fantasia (AF1–AF2016)**. Projek ini memberi tumpuan kepada kisah kejayaan pasca-program—bukan sekadar kedudukan malam akhir—melalui enjin pemarkahan berpemberat boleh laras, papan pendahulu multi-metrik, dan visualisasi data responsif.

### Ciri-Ciri Utama
* **Dwibahasa Segera (`BM | EN`):** Bahasa Melayu sebagai bahasa lalai dengan penukaran masa nyata kepada Bahasa Inggeris merentasi navigasi, naratif, jadual, modal profil dan carta Chart.js tanpa memuat semula halaman.
* **Naratif Kejayaan & 4 Arketip Alumni:** Kad sorotan interaktif mengetengahkan laluan kejayaan berbeza—termasuk fenomena popular (*Mawi*), kecemerlangan vokal/komposisi (*Hafiz Suip, Hael Husaini, Marsha, Amir Jahari*), penjenamaan serba boleh (*Ayda Jebat, Nabila Razali*), serta keusahawanan dan penyiaran (*Mila Jirin, Nana Mahazan, Burn*).
* **Enjin Matematik FCSI Interaktif:** 5 gelangsar pemberat yang diselaraskan secara automatik (*auto-normalized*) dengan pengiraan semula segera ke atas papan pendahulu, carta dan senarai alumni.
* **5 Papan Pendahulu Multi-Metrik:**
  1. Kuasa Keseluruhan FCSI (*Overall FCSI Power*)
  2. Nilai Bersih & Empayar Komersial — membezakan label **Hasil Dilaporkan** dan **Anggaran Industri**
  3. Prestij Kritikal & Anugerah (*Critical Prestige & Awards*)
  4. Karya Seni Ikonik (boleh diisih)
  5. Halaju Peminat Dilaras Era (*Era-Adjusted Fanbase Velocity*)
* **Visualisasi Analitik Chart.js:**
  * *Paradoks Kedudukan AF* (carta serakan dengan titik boleh diklik)
  * *Pecahan Haluan Kerjaya* (carta donat)
  * *Hasil Bakat Mengikut Musim* (carta bar AF1–AF2016)
* **Pustaka Lengkap 173 Alumni:** Carian dan penapis mengikut nama/lagu, musim (AF1–AF2016), peringkat (*Tier S–D*), dan peranan kerjaya, lengkap dengan **Modal Profil** yang memaparkan pecahan FCSI serta perbezaan antara kedudukan AF dan hasil kerjaya sebenar.
* **Identiti Visual & Responsif:** Tema gelap berkontras tinggi berasaskan palet dwi-logo Era Klasik (2003–2012) dan Era Baharu (2013–2016+) dengan tipografi Google Fonts (`Outfit`, `Plus Jakarta Sans`, `JetBrains Mono` bersama `tabular-nums`), menu hamburger mudah alih dan lajur jadual melekat (*sticky*) pada skrin kecil.

---

<a id="english"></a>
## 🇬🇧 English Overview

**Akademi Fantasia: The Empirical Legacy & Success Archive (2003–2026)** is a self-contained static web application cataloging the post-show trajectories of **173 alumni across 13 seasons (AF1–AF2016)**. Rather than judging success by finale rank alone, it combines a dynamic weighted scoring index (**FCSI**), multi-metric leaderboards, interactive Chart.js analytics, and searchable alumni dossiers.

### Key Highlights
* Instant `[ BM | EN ]` bilingual switching across UI copy, scoring equations, tables, detail modals, and dynamically re-rendered Chart.js canvases.
* Live auto-normalizing FCSI weighting sliders with immediate leaderboard recalculation.
* Multi-metric rankings separating **Reported Revenue** from **Industry Estimates** for commercial/net-worth entries.
* Full searchable & filterable library across all 13 seasons, Tier S–D ratings, and career roles (singer, actor, host, entrepreneur, songwriter), with per-alumnus detail modals showing placement-vs-outcome deltas.
* Responsive dark-mode design anchored on both AF eras' official logo palettes with high-contrast text targets and mobile-first navigation.

---

<a id="enjin-matematik-fcsi--fcsi-model"></a>
## 📐 Enjin Matematik FCSI / FCSI Model

Skor **FCSI** mengira gabungan berpemberat lima dimensi prestasi yang dinormalkan supaya jumlah pemberat sentiasa bersamaan $100\%$:

$$\text{FCSI} = w_A \cdot A + w_D \cdot D + w_F \cdot F + w_M \cdot M + w_L \cdot L, \quad \sum w_i = 1$$

| Pemboleh Ubah / Weight | Dimensi (BM / EN) | Pemberat Lalai / Default |
| :--- | :--- | :---: |
| $w_A$ | Anugerah & Prestij Kritikal / Awards & Critical Prestige | **25%** |
| $w_D$ | Diskografi & Karya Ikonik / Discography & Iconic Art Pieces | **25%** |
| $w_F$ | Halaju & Pengaruh Peminat / Fanbase Velocity | **20%** |
| $w_M$ | Impak Komersial & Pasaran / Market & Commercial Impact | **15%** |
| $w_L$ | Ketahanan & Legasi Kerjaya / Career Longevity & Legacy | **15%** |

*(Nota: Pastikan padanan label subskrip di atas selaras dengan definisi dalam blok formula `index.html` jika anda melaraskan metrik.)*

---

## 🎨 Reka Bentuk & Teknologi / Tech Stack

| Komponen | Butiran |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript (single-file architecture) |
| **Visualisasi** | Chart.js (bertindak balas kepada bahasa & pemberat FCSI) |
| **Tipografi** | Google Fonts — `Outfit`, `Plus Jakarta Sans`, `JetBrains Mono` (`tabular-nums`) |
| **Palet Utama** | `#000000` • `#09090D` • `#14141D` • `#FF8C1A` / `#FFB347` • `#FFD21F` / `#FFE066` • `#F01D88` / `#FF7AC2` • `#FF5233` • `#B83B92` |

---

<a id="penggunaan--github-pages"></a>
## 🚀 Penggunaan & Penerbitan / Running Locally & GitHub Pages

### Jalankan Secara Tempatan / Local Preview
Tiada langkah *build* atau pemasang pakej diperlukan. Muat turun atau klon repositori, kemudian buka `index.html` terus dalam pelayar:

```bash
git clone [https://github.com/](https://github.com/)<username>/akademi-fantasia-empirical-archive.git
cd akademi-fantasia-empirical-archive
open index.html   # macOS (atau klik dua kali fail di Windows / Linux)
```

*(Sambungan internet diperlukan untuk memuatkan Google Fonts dan pustaka Chart.js daripada CDN.)*

### Terbitkan ke GitHub Pages / Deploy to GitHub Pages
1. Pastikan fail utama dinamakan `index.html` di root repositori (bersama folder `assets/` bagi kedua-dua logo).
2. Pergi ke **Settings → Pages** pada repositori GitHub anda.
3. Di bawah **Build and deployment**, pilih **Deploy from a branch**, tetapkan branch `main` dan folder `/ (root)`, kemudian klik **Save**.

---

## 📊 Metodologi & Penafian Data / Methodology & Disclaimer

* **Nilai Bersih & Komersial:** Angka kewangan yang dipaparkan dilabel secara telus sebagai **Hasil Dilaporkan / Reported Revenue** (berdasarkan laporan media awam/perniagaan) atau **Anggaran Industri / Industry Estimate** (nilai anggaran yang tidak diaudit secara bebas).
* **Skop Arkib:** Arkib ini merupakan projek penyelidikan dan visualisasi peminat bebas (*independent fan/research archive*) dan tidak berafiliasi dengan, ditaja oleh, atau mewakili Astro Malaysia Holdings Berhad atau produksi rasmi Akademi Fantasia.
* **Tanda Dagangan:** Logo *Akademi Fantasia* (Era Klasik 2003–2012 & Era Baharu 2013–2016+) digunakan semata-mata untuk tujuan rujukan dan dokumentasi sejarah; hak cipta kekal milik pemegang asal masing-masing.

---

## 📄 Lesen / License

Kod sumber dan struktur halaman ini dilesenkan di bawah Lesen [MIT](LICENSE) *(kecuali tanda dagangan, logo dan bahan hak cipta pihak ketiga yang dinyatakan di atas)*.
