# Uji Kertas Futures TP Kecil — Log Publik

Catatan sinyal kertas (paper trading) futures dengan TP kecil, periode **17–30 Desember 2026**, evaluasi akhir **31 Desember 2026**.

**Uang asli tidak disentuh.** Ini bukan bot, bukan akun paper trading di platform mana pun, tanpa login Binance, dan tanpa order sungguhan. Bukan saran keuangan.

## Aturan ringkas

- Saldo kertas awal: 2,75 USDT. Leverage kertas: 5x.
- TP/SL: 0,60% dari harga entry. Fee kertas taker round trip: 0,0138 USDT.
- Maksimal 3 sinyal per hari, jendela 19.00–22.00 WIB.
- Instrumen: XAUUSDT Perp dan BTCUSDT Perp, dipilih dari konteks makro hari itu, pemicu dan invalidasi tertulis sebelum harga bergerak.
- Posisi yang belum kena TP/SL dalam 24 jam ditutup di harga saat itu.

Aturan lengkap: [aturan-uji-kertas.md](aturan-uji-kertas.md)
Log semua sinyal dan hasil: [log-uji-kertas.md](log-uji-kertas.md)

## Kriteria lulus (semua harus terpenuhi)

1. Minimal 30 sinyal tercatat.
2. Win rate minimal 63,3%.
3. Hasil bersih kertas positif setelah fee dan funding.
4. Drawdown maksimum di bawah 20% saldo kertas (di bawah 0,55 USDT).
5. Tidak ada perubahan aturan selama uji.

Gagal satu saja = strategi ditolak. Lulus uji kertas pun bukan izin trading uang asli.

## Status terakhir

Per 23 Desember 2026 19.00 WIB (hari 7): saldo kertas 2,8620 USDT, 13 posisi tertutup (8 menang/5 kalah, win rate 61,5%), hasil bersih +0,1120 USDT, drawdown maksimum 0,1964 USDT (7,14%), skor kelayakan aksi aktual sementara 35/100. Sinyal baru hari 7: #17 BTC SHORT 47.264,61, #18 XAU SHORT 3.601,52, #19 BTC LONG kondisional ≥48.200 sebelum 22.00 WIB.

Log diperbarui tiap hari sesudah sesi 19.00 WIB sampai evaluasi akhir 31 Desember 2026.
