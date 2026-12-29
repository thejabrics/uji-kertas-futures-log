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

Per 29 Desember 2026 19.00 WIB (hari 13): saldo kertas 2,6948 USDT, 24 posisi tertutup (13 menang/11 kalah, win rate 54,2%), hasil bersih -0,0552 USDT, drawdown maksimum 0,3914 USDT (14,23%), skor kelayakan aksi aktual sementara 35/100. Sinyal tertutup hari 12: #32 BTC SHORT kena SL (-0,0968), #33 XAU SHORT kena SL (-0,0982), #34 kondisional tidak terpicu (batal). Sinyal baru hari 13: #35 BTC SHORT 48.300,25, #36 XAU SHORT 3.606,07, #37 BTC LONG kondisional ≥49.300 sebelum 22.00 WIB. Peringkat instrumen: BTC 10/6 (62,5%) di atas XAU 3/5 (37,5%). Untuk lulus final dibutuhkan 30 sinyal dan 19 menang, yaitu 6 menang dari 6 sinyal tersisa dan kedua kondisional tersisa terpicu.

Log diperbarui tiap hari sesudah sesi 19.00 WIB sampai evaluasi akhir 31 Desember 2026.
