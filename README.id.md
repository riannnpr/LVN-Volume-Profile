<p align="center">
  <img src="images/banner.png" alt="Volume Profile LVN oleh @riannnpr" width="100%">
</p>

<p align="center"><a href="README.md">English</a> · <b>Bahasa Indonesia</b></p>

Volume Profile LVN adalah indikator TradingView (Pine Script v6) yang mencari swing dalam trend, menggambar volume profile di setiap leg, dan menandai **Low Volume Node (LVN)** yang paling dekat dengan POC. LVN adalah area harga dengan volume transaksi yang kecil dibanding harga di sekitarnya.

[Fitur](#fitur) · [Cara pasang](#cara-pasang) · [Membaca chart](#membaca-chart) · [Setting](#setting) · [Contoh](#contoh) · [Tanya jawab](#tanya-jawab) · [Lisensi](#lisensi)

## Fitur

- **Profile otomatis.** Swing dideteksi sendiri, tidak perlu menarik range manual.
- **Mengikuti trend.** Saat downtrend ditarik dari swing high ke swing low, saat uptrend dari swing low ke swing high.
- **Zona LVN mengikuti harga.** Zona diperpanjang ke kanan sampai ditembus full body candle.
- **POC, VAH, dan VAL** di setiap profile.
- **Leg live.** Profile dari pergerakan yang masih berjalan, sebelum swing-nya sah.
- **Data timeframe kecil.** Profile dihitung dari candle yang lebih kecil, dipilih otomatis sesuai chart.

## Cara pasang

**Lewat TradingView (paling mudah)**

1. Buka [Volume Profile LVN di TradingView](https://www.tradingview.com/script/FI55pJzg-Volume-Profile-LVN/), terbitan ryanpradiatma, akun TradingView pembuatnya.
2. Klik **Use on chart**. Klik juga **Add to favorites** supaya mudah dicari lagi.

**Lewat kode**

Pakai cara ini kalau mau mengedit script-nya.

1. Buka [`Volume_Profile_LVN.pine`](Volume_Profile_LVN.pine) lalu klik **Copy raw file**.
2. Di TradingView, buka chart lalu **Pine Editor**.
3. Buat indikator baru, hapus kode contohnya, lalu tempel kode ini.
4. Klik **Save**, lalu **Add to chart**.

## Membaca chart

![Chart berlabel: LVN aktif, LVN tertembus, VAH, POC, VAL, dan leg live](images/anatomy.png)

| Elemen | Tampilan | Arti |
| --- | --- | --- |
| Profile | Histogram cyan | Volume di setiap harga dalam leg |
| POC | Garis kuning | Baris harga dengan volume terbesar |
| VAH / VAL | Garis putih | Batas atas dan bawah value area, bawaan 70% volume |
| LVN bearish | Zona merah | Area volume kecil dari leg turun |
| LVN bullish | Zona teal | Area volume kecil dari leg naik |
| LVN tertembus | Zona pudar putus-putus | Ada candle yang close dengan full body melewati zona |
| Leg live | POC, VAH, dan VAL putus-putus | Leg belum sah dan masih bisa berubah |

## Setting

| Setting | Bawaan | Keterangan |
| --- | --- | --- |
| **Swing & Trend** | | |
| Swing Lookback | `15` | Jumlah bar di kiri dan kanan untuk mengesahkan swing. Makin besar, makin sedikit swing. |
| Legs to profile | `With trend` | Hanya leg searah trend, atau `All legs` untuk semua leg. |
| Profiles to keep | `5` | Jumlah profile sah terbaru yang ditampilkan. |
| Show live (unconfirmed) leg | Aktif | Menampilkan leg yang masih berjalan. |
| Bars to calculate | `5000` | Jumlah bar ke belakang yang dihitung. |
| **Volume Profile** | | |
| Rows | `100` | Jumlah baris harga di setiap profile. |
| Value Area % | `70` | Porsi volume di antara VAH dan VAL. |
| Width % of leg | `35` | Lebar baris terpanjang dibanding lebar leg. |
| Auto lower timeframe | Aktif | Timeframe data dipilih otomatis. |
| Manual lower timeframe | `1` menit | Dipakai kalau pilihan otomatis dimatikan. |
| **LVN** | | |
| Show LVN | Aktif | Menampilkan atau menyembunyikan semua LVN. |
| Side of POC | `Both sides` | `Premium / discount only`: leg bearish hanya LVN di atas POC, leg bullish hanya di bawah POC. |
| Max LVN per side | `1` | Dihitung dari yang paling dekat dengan POC. |
| Min valley depth (% of POC) | `10` | Makin besar, hanya lembah volume yang jelas yang ditandai. |
| Max zone height (% of leg) | `4` | Batas tinggi zona. |
| Smoothing (rows) | `1` | Menghaluskan profile sebelum mencari lembah. |
| Show broken LVN | Aktif | LVN tertembus tampil putus-putus, atau disembunyikan. |

Warna profile, background, POC, VAH / VAL, dan LVN juga bisa diganti.

## Contoh

**Gold, 30 menit**

![Volume Profile LVN di gold, 30 menit](images/gold-30m.png)

**BTCUSD, 30 menit**

![Volume Profile LVN di BTCUSD, 30 menit](images/btcusd-30m.png)

**Hyperliquid (HYPE), 15 menit**

![Volume Profile LVN di HYPE, 15 menit](images/hype-15m.png)

## Tanya jawab

**Apakah repaint?**
Leg live bisa berubah sampai swing-nya sah, dan bisa dimatikan. Swing baru sah setelah lookback terlewati (bawaan 15 bar), jadi profile yang sah muncul setelah pergerakannya selesai. Kalau harga lalu melewati swing yang sudah sah sebelum ada swing lawan, leg itu digambar ulang sampai titik ekstrem barunya.

**Simbolku tidak punya data volume. Tetap bisa?**
Bisa. Profile memakai jumlah candle di setiap harga sebagai gantinya.

**Profile terlalu sedikit atau terlalu banyak.**
Kecilkan Swing Lookback supaya swing lebih banyak, besarkan supaya lebih sedikit.

**Ada alert?**
Tidak ada di versi ini.

## Masukan

Ada bug atau ide? [Buka issue](../../issues) dengan simbol, timeframe, dan screenshot, atau hubungi [@riannnpr di X](https://x.com/riannnpr). Riwayat perubahan ada di [changelog](CHANGELOG.md).

## Lisensi

© 2026 **riannnpr**. Lisensi [Creative Commons Attribution-NonCommercial 4.0 International](LICENSE) (CC BY-NC 4.0).

- **Boleh** disalin, diedit, dan dibagikan.
- **Wajib** mencantumkan **riannnpr** dan [@riannnpr](https://x.com/riannnpr), menautkan lisensinya, dan menyebutkan perubahannya.
- **Tidak boleh** dijual atau dipakai secara komersial.

## Disclaimer

Indikator ini hanya untuk analisis dan edukasi, bukan saran keuangan. Trading punya risiko, dan keputusan sepenuhnya tanggung jawab masing-masing.
