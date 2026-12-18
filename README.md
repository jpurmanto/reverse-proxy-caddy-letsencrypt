# Reverse Proxy Caddy + Let's Encrypt

Caddy sebagai reverse proxy untuk beberapa domain, dengan sertifikat SSL
**Let's Encrypt yang diurus otomatis oleh Caddy** (ACME). Tidak ada lagi
sertifikat manual.

| Domain | Tujuan |
|---|---|
| `pacitankab.go.id` | container `pacitankab-web:3000` |
| `www.pacitankab.go.id` | redirect permanen ke `pacitankab.go.id` |
| `pkwp.pacitankab.web.id` | frontend `11.11.11.52:5173` |
| `pkwp.pacitankab.web.id/api` | backend API `11.11.11.52:3000` |

Path `/api` diteruskan **apa adanya** (mis. `/api/users` → `http://11.11.11.52:3000/api/users`).
Kalau backend tidak memakai prefix `/api`, ubah blok `handle @api` menjadi
`handle_path /api/*` di `Caddyfile` agar prefix dibuang.

## Prasyarat

- Port **80** dan **443** (TCP + UDP untuk HTTP/3) terbuka dan bisa diakses
  dari internet.
- DNS untuk `pacitankab.go.id`, `www.pacitankab.go.id`, dan
  `pkwp.pacitankab.web.id` sudah mengarah ke IP server Caddy ini.
- Server target `11.11.11.52` bisa dijangkau dari container Caddy (port 5173
  dan 3000 terbuka).
- Network Docker `pacitan-website_default` (dari project app) sudah ada.
- Folder `certs/` sudah tidak dipakai dan boleh dihapus.

## Menjalankan

```bash
docker compose up -d
```

Saat pertama kali jalan, Caddy otomatis meminta sertifikat ke Let's Encrypt
untuk tiap domain di `Caddyfile`. Sertifikat disimpan di volume `caddy_data`
dan diperpanjang otomatis.

Cek log untuk memastikan penerbitan sertifikat berhasil:

```bash
docker logs -f caddy
```

## Email ACME (opsional, disarankan)

Edit `Caddyfile`, aktifkan blok global berikut agar Let's Encrypt punya kontak:

```caddyfile
{
	email admin@pacitankab.go.id
}
```

## Reload tanpa downtime

Setelah mengubah `Caddyfile`:

```bash
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

## Catatan

- Jangan hapus volume `caddy_data` kecuali memang ingin meminta sertifikat
  ulang dari awal (ada rate limit Let's Encrypt).
- Jika pindah ke sertifikat manual lagi, tambahkan kembali
  `tls /etc/caddy/certs/fullchain.pem /etc/caddy/certs/privkey.pem` di tiap
  blok site dan mount `./certs:/etc/caddy/certs:ro` di `docker-compose.yml`.
