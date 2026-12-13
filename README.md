# Migrasi dari Mailketing ke f14.dev — alternatif Mailketing untuk email API

Panduan pindah dari Mailketing ke [f14.dev](https://f14.dev/vs-mailketing)
untuk kebutuhan email API dan email transaksional developer.

Perbandingan jujur, termasuk di mana Mailketing lebih unggul:
[f14.dev/vs-mailketing](https://f14.dev/vs-mailketing)

## Kapan pindah masuk akal, kapan tidak

Per Desember 2026:

- **Mailketing lebih murah di volume sangat besar** — sekitar
  Rp0,6/email hanya pada top-up puluhan juta rupiah. Kalau kebutuhanmu
  bulk email marketing volume raksasa, Mailketing tetap pilihan kuat.
- **f14.dev lebih murah di skala developer dan bisnis digital** —
  Developer Rp99.000/bulan untuk 50.000 email (Rp1,98/email), top-up
  Rp2/email mulai Rp200.000 tidak kedaluwarsa; pada top-up Rp200.000
  yang sama Mailketing juga Rp2/email.
- f14.dev menambahkan Overwatch (firewall email anti alamat sekali
  pakai), Iron Dome (verifikasi pendaftaran anti bot), MCP server
  untuk asisten AI, dan autoresponder dalam satu akun.

## Langkah migrasi

1. Buat akun di [f14.dev](https://f14.dev) — Free 3.000 email/bulan
   untuk uji coba.
2. Verifikasi domain pengirim (SPF, DKIM, DMARC dipandu dashboard).
   Record lama bisa tetap ada selama transisi.
3. Buat API key, lalu arahkan panggilan kirim ke
   `POST https://app.f14.dev/api/v1/emails` dengan header
   `Authorization: Bearer <API key>`. Format payload lengkap di
   [f14.dev/docs](https://f14.dev/docs).
4. Pindahkan daftar kontak dan template yang masih dipakai.
5. Uji kirim OTP/invoice ke alamat sendiri, pantau status pengiriman,
   baru alihkan trafik production bertahap.

```bash
curl -X POST https://app.f14.dev/api/v1/emails \
  -H "Authorization: Bearer $F14_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "from": "Toko Kamu <no-reply@domainkamu.id>",
    "to": ["pelanggan@contoh.id"],
    "subject": "Invoice pesanan kamu",
    "html": "<p>Terima kasih, invoice terlampir di akun kamu.</p>"
  }'
```

SMTP relay f14.dev segera hadir; saat ini pengiriman lewat REST API
dan MCP. Bila integrasimu hari ini murni SMTP, rencanakan migrasi
setelah SMTP rilis atau pindah ke REST API sekalian.
