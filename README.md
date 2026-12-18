# Reverse Proxy Caddy + Let's Encrypt

Caddy sebagai reverse proxy untuk `pacitankab.go.id` yang meneruskan trafik ke
container app (`pacitankab-web:3000`), dengan sertifikat SSL **Let's Encrypt
yang diurus otomatis oleh Caddy** (ACME). Tidak ada lagi sertifikat manual.

## Prasyarat

- Port **80** dan **443** (TCP + UDP untuk HTTP/3) terbuka dan bisa diakses
  dari internet.
- DNS untuk `pacitankab.go.id` dan `www.pacitankab.go.id` sudah mengarah ke
  IP server ini.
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
