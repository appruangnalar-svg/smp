# Konten Juara TKA SMP

Repo ini hanya berisi **konten**. Mesin aplikasinya ada di Cloudflare Pages dan membaca repo ini lewat
`https://raw.githubusercontent.com/USERNAME/tka-smp-konten/main/`.

```
katalog.json        daftar materi, paket, dan video konsep (wajib diperbarui tiap menambah konten)
materi.json         konsep, kunci, jebakan per kode materi
paket/P1/*.json     soal + pembahasan Paket 1 (format bahas-smp-0.8)
paket/P2/*.json     soal + pembahasan Paket 2
konsep/*.json       Video Konsep (format konsep-smp-0.1)
suara/P1/{id}.mp3   narasi pembahasan per soal (opsional, kalau kosong pakai suara HP)
suara/konsep/{id}.mp3  narasi Video Konsep
```

Menambah Paket 3: unggah `paket/P3/*.json`, lalu tambahkan entri paket P3 di `katalog.json`.
Perubahan tampil di aplikasi ±5 menit setelah di-commit.
