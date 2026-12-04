# Ringkasan Issue Pengurangan Unit & Sinkronisasi Stok (3–4 Des 2026)

Rangkuman hasil uji **Pengurangan Unit** (`3 Des 2026`) dan **Kombinasi Stok & Multi-Nasabah** (`4 Des 2026`), beserta retest issue terkait pengurangan unit.

| No | Portal / Menu | Judul Issue | Inti Masalah | Status |
|---|---|---|---|---|
| 1 | Internal — Approval Aset Baru | Aksi Tolak Pengurangan Unit Gagal Simpan dan Info Sisa Stok Berubah | Klik **Tolak** gagal (HTTP 400 pesan alasan wajib diisi), dan sisa stok riwayat lama ikut berubah ke stok terbaru | Pending Huly (`Approval Aset Baru / 05`) |
| 2 | Internal — Aset Baru | Stok Tabel Daftar Aset Tidak Berkurang setelah Tiket Booked dan Proyeksi Salah | Stok di tabel & kartu atas tidak berkurang saat tiket **Booked**, dan **Proyeksi Sisa Stok** gagal memotong | Pending Huly (`Aset Baru / 14`) |
| 3 | Internal — Aset Baru & Sold out Aset | Status Publish Tetap Aktif dan Aset Tidak Masuk Sold Out saat Stok Nol | Saat stok **0**, status **Publish** tetap aktif dan aset tidak pindah ke menu **Sold out Aset** | Pending Huly (`Aset Baru / 15`) |
| 4 | Internal — Tiket Aset Baru | Transaksi Tetap Lolos saat Stok Unit Habis dan Total Terjual Melebihi Kuota | Pengajuan stok **0** lolos hingga **Booked** / **Akad** & approval manual sisa **0** tembus **3/2 terjual** (oversell) | Pending Huly (`Tiket Aset Baru / 06`) |
| 5 | External — Detail Aset | Unit Stok Nol Tidak Tampilkan Penanda Habis dan Tombol Peminatan Tetap Aktif | Unit stok **0** di katalog tidak punya penanda habis dan tombol **Ajukan Peminatan Unit** masih aktif | Open di Huly (`HULY-156`) |
| 6 | External — Detail Aset | Stok Unit Detail Aset Tampil Strip dan Ready Stock Muncul saat Stok Nol | Kolom **Stok Unit** tampil `-`; saat stok **0**, badge **READY STOCK** & tombol pengajuan tetap muncul | Pending Huly (`Detail Aset / 04`) |
| 7 | External — Daftar Peminatan | Pembatalan Otomatis karena Stok Habis Menampilkan Alasan Penolakan Kredit | Tiket yang batal otomatis akibat stok habis malah menampilkan alasan skor kredit palsu (**DSR threshold**) | Pending Huly (`Daftar Peminatan / 03`) |
| 8 | Developer — Aset Saya & Dashboard | Form Pengurangan Aktif di Draf, Tab Publish Keliru, dan Leads Kosong | Tombol pengurangan aktif di aset **Draft**, tab **Publish** muat aset belum tayang, dan ringkasan tulis **0 Leads** | Pending Huly (`List Aset Saya / 02`) |
| 9 | Developer — Leads Saya | Form Input Lead Memilih Unit Stok Nol dan Menampilkan Unit Belum Tayang | Form **Input Lead Baru** otomatis pilih unit stok **0** (**Belum Publish**) dan modal **Ubah Unit** tampilkan **Draft** & **Review** | Pending Huly (`Leads Saya / 01`) |
| 10 | Developer — Detail Aset | Histori Mutasi Kosong & Jumlah Terjual Tidak Sinkron Tiket Booked | **Histori Mutasi & Rekonsiliasi** kosong & tombol riwayat nonaktif meski sudah disetujui; terjual abaikan **Booked** | Belum didraf (butuh tangkapan layar ulang) |
| 11 | Internal — Approval Aset Baru | File Bukti pada Approval Pengurangan Unit Tidak Bisa Dibuka | File bukti pengesahan pengurangan unit sudah bisa diklik dan dibuka lewat pratinjau PDF | Done di Huly (`BSN_I-174`) |

*Catatan tambahan issue stok lama terkait (sudah di Huly, masih **Open**): `BSN_I-169` (total card **Stok Unit Tersedia** ikut menghitung aset **Draf**) dan `BSN_I-172` (simpan **Draf** saat stok **0** tetap lolos).*
