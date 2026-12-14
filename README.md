# Graphic Design Styles Skills (20 Agent Skills)

Kumpulan **20 Agent Skills** gaya desain grafis untuk membuat poster modern secara instan dalam berbagai estetika populer (dari *Minimalism* hingga *Handwritten*).

Kompatibel dengan **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, **Codex**, dan agent lain yang mendukung standar terbuka `SKILL.md`.

## Prasyarat

- **Node.js 22+** (untuk menjalankan perintah `npx skills`)
- Agent yang digunakan memiliki akses alat pembuatan gambar (*image generation* bawaan atau melalui MCP)

## Cara Install (via npm / npx)

### 1. Install Semua Skill (Interaktif)

```bash
npx skills add NURSALAM843/graphic-design-styles-skills
```

### 2. Install Khusus untuk Agent Tertentu

- **Google Antigravity (proyek saat ini):**
  ```bash
  npx skills add NURSALAM843/graphic-design-styles-skills -a antigravity
  ```
- **Google Antigravity (global, aktif di semua proyek):**
  ```bash
  npx skills add NURSALAM843/graphic-design-styles-skills -a antigravity --global
  ```
- **Antigravity + Gemini CLI sekaligus:**
  ```bash
  npx skills add NURSALAM843/graphic-design-styles-skills -a antigravity -a gemini-cli
  ```
- **Claude Code / Cursor:**
  ```bash
  npx skills add NURSALAM843/graphic-design-styles-skills -a claude-code -a cursor
  ```

### 3. Install Satu Skill Tertentu Saja

```bash
npx skills add NURSALAM843/graphic-design-styles-skills --skill design-minimalism
```

### 4. Lihat Daftar Skill Sebelum Install

```bash
npx skills add NURSALAM843/graphic-design-styles-skills --list
```

### 5. Cek & Perbarui Skill ke Versi Terbaru

```bash
npx skills check
npx skills add NURSALAM843/graphic-design-styles-skills
```

## Daftar 20 Skill

| No | Nama Skill | Trigger | Ciri Visual |
| --- | --- | --- | --- |
| 1 | `design-minimalism` | `/minimalism` | Ruang negatif solid berani + foto B&W kontras + serif bersih |
| 2 | `design-maximalism` | `/maximalism` | Punk zine kolase neon tabrak, halftone, stiker & sobekan kertas |
| 3 | `design-futuristic` | `/futuristic` | Header putih tipografi geometris lebar + visual sci-fi holografik |
| 4 | `design-vector-art` | `/vector-art` | Ilustrasi vektor 2D flat mid-century modern dengan garis tajam |
| 5 | `design-collage-art` | `/collage-art` | Kolase surreal foto B&W + sobekan kertas warna cerah |
| 6 | `design-retro` | `/retro` | Poster cetak 1980-an kertas krem usang + halftone + lingkaran merah |
| 7 | `design-cyberpunk` | `/cyberpunk` | Malam dystopian basah hujan + neon cyan/magenta + glitch tekno |
| 8 | `design-pop-art` | `/pop-art` | Blok warna primer/neon vertikal + cipratan cat + halftone komik |
| 9 | `design-glassmorphism` | `/glassmorphism` | Latar gelap + panel kaca buram transparan + aksen neon hijau limau |
| 10 | `design-clay-style` | `/clay-style` | 3D tanah liat matte pastel, huruf empuk, cahaya studio lembut |
| 11 | `design-pixel-art` | `/pixel-art` | Seni piksel retro 16-bit/32-bit tajam dengan dithering klasik |
| 12 | `design-editorial` | `/editorial` | Cover majalah fashion bold + bingkai putus-putus biru + barcode |
| 13 | `design-y2k` | `/y2k` | Huruf 3D liquid chrome + biru es iridescent + kilau bintang |
| 14 | `design-swiss-design` | `/swiss-design` | Grid matematis ketat + sans-serif raksasa vertikal + foto monokrom |
| 15 | `design-surreal-design` | `/surreal-design` | Fotorealisme mimpi, langit biru luas, skala & gravitasi mustahil |
| 16 | `design-bohemian` | `/bohemian` | Warna bumi hangat, kolase botani & instrumen, tekstur kertas organik |
| 17 | `design-victorian-style` | `/victorian-style` | Bingkai filigri abad ke-19, ukiran klasik, serif woodblock perkamen |
| 18 | `design-graffiti` | `/graffiti` | Foto jalanan urban + cat semprot wildstyle + rambu jalan bertag |
| 19 | `design-aurora` | `/aurora` | Langit malam + gradasi mesh aurora berkilau + lens flare + film grain |
| 20 | `design-handwritten` | `/handwritten` | Kertas putih bersih + coretan krayon merah + huruf kuas hitam mentah |

## Lisensi

MIT
