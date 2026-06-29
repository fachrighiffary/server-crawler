# Service Crawler Backend

Backend Express untuk mengambil data rental Speedhome, menghitung ringkasan harga, dan menyediakan autocomplete area.

## Setup

```bash
npm install
cp .env.example .env
npm run dev
```

Server default berjalan di:

```text
http://localhost:3002
```

## Rotating Proxy

Untuk mengaktifkan rotasi proxy otomatis pada proses scraping, set variabel berikut di `.env`:

```text
CRAWLER_PROXY_LIST=host:port:username:password,host:port:username:password
```

Catatan:

- Proxy akan dipakai bergilir di setiap percobaan request scraping.
- Jika `CRAWLER_PROXY_LIST` kosong, scraper tetap berjalan dengan koneksi langsung.

## Scripts

- `npm run dev` menjalankan server development dengan `tsx watch`.
- `npm run build` compile TypeScript ke `dist/`.
- `npm start` menjalankan hasil build.
- `npm run typecheck` validasi TypeScript tanpa membuat output.

## Endpoints

### GET `/api/suggestions?q=mont`

Mengembalikan maksimal 10 saran area/apartment.

### POST `/api/collect`

Body:

```json
{
  "query": "Mont Kiara"
}
```

Atau:

```json
{
  "url": "https://speedhome.com/rent/mont-kiara"
}
```

Response berisi `overall_summary`, `segment_summary`, dan `listings`. Jika live scraping gagal, API memakai sample data fallback.
