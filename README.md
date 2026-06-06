# Landing Page PIQ Singosari

Landing page penerimaan peserta didik baru (PPDB) untuk **Pesantren Ilmu Al Qur'an (PIQ) Singosari** — dibangun dengan HTML statis dan Tailwind CSS v4.

## Tech Stack

- HTML5 (single page)
- [Tailwind CSS v4](https://tailwindcss.com/) — utility-first CSS framework
- Font Awesome 6 — icons
- Google Fonts — Plus Jakarta Sans & Cairo

## Struktur File

```
lp-piq/
├── index.html      # Halaman utama
├── input.css       # Source CSS (Tailwind directives & custom styles)
├── output.css      # CSS hasil build (di-generate, jangan diedit manual)
├── package.json
└── package-lock.json
```

## Development

Install dependencies:

```bash
npm install
```

Jalankan Tailwind dalam mode watch (otomatis rebuild saat ada perubahan):

```bash
npm run watch
```

## Build

Generate `output.css` yang sudah diminify untuk produksi:

```bash
npm run build
```

> `output.css` tidak perlu di-commit karena di-generate dari `input.css`.
