# Aturan Uji Kertas Futures TP Kecil — 17-30 Des 2026

Saldo kertas awal: 2,75 USDT. Uang asli tidak disentuh.
Evaluasi: 31 Des 2026.

## Aturan tetap, tidak diubah di tengah uji

- Instrumen: XAUUSDT Perp dan BTCUSDT Perp, dipilih dari konteks makro hari itu.
- Leverage kertas: 5x isolated. Notional kertas 13,76 USDT.
- TP: +0,60% dari harga entry. SL: -0,60% dari harga entry.
  Nilai kertas per posisi: TP +0,083 USDT, SL -0,083 USDT sebelum fee.
- Fee kertas: taker 0,05% notional per kaki, round trip 0,0138 USDT.
- Funding kertas: 0,01% notional bila posisi melewati jam funding, 0,0014 USDT.
- Win rate impas: (0,083 + 0,0138) / (0,083 + 0,083) = 58,3%.
- Maksimal 3 sinyal per hari, hanya pada jendela 19.00-22.00 WIB
  mengikuti rilis data AS dan konteks Binance Square malam.
- Arah ditentukan sebelum harga bergerak: pemicu makro tertulis, level
  invalidasi tertulis. Sinyal tanpa pemicu tertulis tidak dihitung.
- Posisi kertas yang belum kena TP/SL dalam 24 jam ditutup di harga saat itu.

## Kriteria lulus, semua harus terpenuhi

1. Minimal 30 sinyal tercatat.
2. Win rate minimal 63,3% (impas 58,3% + 5 poin).
3. Hasil bersih kertas positif setelah fee dan funding.
4. Drawdown maksimum di bawah 20% saldo kertas, yaitu di bawah 0,55 USDT.
5. Tidak ada perubahan aturan selama uji.

Gagal satu saja = strategi ditolak. Lulus pun bukan izin trading uang asli;
keputusan berikutnya lewat gerbang skor ≥80 dan persetujuan user.
