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

Per 26 Desember 2026 19.00 WIB (hari 10): saldo kertas 3,0862 USDT, 20 posisi tertutup (13 menang/7 kalah, win rate 65,0%), hasil bersih +0,3362 USDT, drawdown maksimum 0,1964 USDT (7,14%), skor kelayakan aksi aktual sementara 55/100. Sinyal tertutup hari 9: #23 BTC SHORT kena TP (+0,0692), #24 XAU SHORT ditutup 24 jam (-0,0250), #25 BTC LONG kondisional tidak terpicu (batal). Sinyal baru hari 10: #26 BTC SHORT 49.298,82, #27 BTC LONG kondisional ≥50.200 dan #28 BTC SHORT kondisional breakdown ≤48.650 sebelum 22.00 WIB. Peringkat instrumen: BTC 10/3 (76,9%) di atas XAU 3/4 (42,9%).

Log diperbarui tiap hari sesudah sesi 19.00 WIB sampai evaluasi akhir 31 Desember 2026.
