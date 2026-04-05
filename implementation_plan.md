# NetEngineerID — Blog GitHub Pages

Membuat blog statis menggunakan GitHub Pages untuk topik Network Engineering Indonesia, di-host di `https://edgnn.github.io/NetEngineerID/`.

## Proposed Design

### Konsep Visual
- **Dark theme** dengan aksen biru/cyan network-engineering style
- Glassmorphism cards untuk blog posts
- Animated network topology SVG di hero section
- Smooth micro-animations dan hover effects
- Google Font: **Inter** (body) + **JetBrains Mono** (code snippets)
- Fully responsive (mobile, tablet, desktop)

### Struktur Halaman

#### 1. Homepage (`index.html`)
- **Hero section** — judul besar "NetEngineerID", tagline tentang network engineering, animated network nodes background
- **Featured posts** — 3 artikel unggulan dalam card layout
- **Latest posts** — grid blog post cards dengan thumbnail, judul, tanggal, excerpt
- **About preview** — sekilas tentang blog
- **Footer** — social links, copyright

#### 2. Blog Post Template (`posts/template.html`)
- Layout artikel dengan sidebar (table of contents)
- Syntax highlighting untuk CLI/config output
- Reading progress bar di atas
- Share buttons
- Navigasi prev/next post

#### 3. About Page (`about.html`)
- Profil penulis
- Skill & sertifikasi
- Tujuan blog

### Sample Blog Posts (Contoh Artikel)
Saya akan membuat 3 contoh artikel agar blog langsung terlihat hidup:
1. **"Memahami OSPF: Routing Protocol untuk Network Engineer"**
2. **"Konfigurasi BGP Dasar di Cisco Router"**
3. **"Troubleshooting VLAN: Tips & Trik"**

## Proposed Changes

### Core Files

#### [NEW] [index.html](file:///d:/Code%20EdGn/NetEngineerID/index.html)
Homepage utama blog dengan hero, featured posts, dan latest posts grid.

#### [NEW] [css/style.css](file:///d:/Code%20EdGn/NetEngineerID/css/style.css)
Design system lengkap: CSS variables, typography, layout, components, animations, responsive breakpoints.

#### [NEW] [js/main.js](file:///d:/Code%20EdGn/NetEngineerID/js/main.js)
JavaScript untuk: mobile nav toggle, reading progress bar, smooth scroll, dark/light mode toggle, animated background.

---

### Pages

#### [NEW] [about.html](file:///d:/Code%20EdGn/NetEngineerID/about.html)
Halaman about dengan profil penulis dan informasi blog.

#### [NEW] [posts/ospf-routing-protocol.html](file:///d:/Code%20EdGn/NetEngineerID/posts/ospf-routing-protocol.html)
Contoh artikel tentang OSPF.

#### [NEW] [posts/konfigurasi-bgp-dasar.html](file:///d:/Code%20EdGn/NetEngineerID/posts/konfigurasi-bgp-dasar.html)
Contoh artikel tentang BGP.

#### [NEW] [posts/troubleshooting-vlan.html](file:///d:/Code%20EdGn/NetEngineerID/posts/troubleshooting-vlan.html)
Contoh artikel tentang VLAN troubleshooting.

---

### Assets

#### [NEW] [images/](file:///d:/Code%20EdGn/NetEngineerID/images/)
Generated images untuk thumbnail blog posts dan hero background.

## User Review Required

> [!IMPORTANT]
> **Konten blog**: Apakah 3 artikel contoh di atas sudah sesuai topik yang Anda inginkan? Atau ada topik lain yang lebih diinginkan?

> [!IMPORTANT]
> **Bahasa**: Blog akan menggunakan **Bahasa Indonesia**. Apakah ini sudah benar?

> [!IMPORTANT]
> **Profil penulis**: Untuk halaman About, apakah ada informasi spesifik yang ingin ditampilkan (nama, sertifikasi, pengalaman)?

## Verification Plan

### Automated Tests
- Buka semua halaman di browser dan verifikasi tampilan visual
- Test responsive design di berbagai ukuran layar
- Verifikasi semua link navigasi berfungsi

### Deployment
- Push ke GitHub dan aktifkan GitHub Pages dari branch `main`
- Verifikasi blog live di `https://edgnn.github.io/NetEngineerID/`
