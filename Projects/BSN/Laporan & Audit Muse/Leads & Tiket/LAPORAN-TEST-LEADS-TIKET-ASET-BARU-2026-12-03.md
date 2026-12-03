# Laporan Pengujian End-to-End — Leads Aset Baru, Ticket Aset Baru & Sinkronisasi External

**Tanggal Uji:** 3 Desember 2026 (22:48–23:12 WIB)  
**Environment:** Sandbox (`https://terasrumah-sandbox.zegen.app`)  
**Acuan Rencana:** [PLAN-TEST-LEADS-TIKET-ASET-BARU-2026-12-03.md](file:///var/lib/openbot/OpenBot/Shared/obsidian-dani/Projects/BSN/Laporan%20&%20Audit%20Muse/Leads%20&%20Tiket/PLAN-TEST-LEADS-TIKET-ASET-BARU-2026-12-03.md)  
**Unit Uji:** `BSNS-10004` — *Griya Nusantara Residence - Cluster Cendana - Tipe 45/90* (`PT Griya Nusantara Jaya`, Rp750.000.000)  
**Akun Nasabah Uji:** `customer@terasrumah.dev` (Terasrumah Customer)  

---

## 1. Ringkasan Eksekutif & Status Akhir Data Uji

Seluruh skenario *Happy Path*, jalur negatif (`Batal / Tidak Memenuhi`, `Warm Lead`, `Batal Peminatan`, `Tolak Pengajuan`), pemeriksaan UI Blok A–B, serta dampak lintas modul ke `Stock Management` selesai dijalankan pada 3 Desember 2026. Pembuatan tiket baru kini berjalan otomatis saat Lead diverifikasi, tetapi sinkronisasi data antar-layar masih banyak yang belum selaras dan ditemukan bug kritis pada opsi penolakan Leads.

| ID Pesanan | Nama Uji (Step 2 Checkout) | Waktu Submit | Jalur Uji | Status Akhir Internal Leads | Status Akhir Internal Ticket | Status Akhir External List & Detail |
|---|---|---|---|---|---|---|
| `#ENT-01m8-4967` | **Rama Aditya Pratama** | 22:48 WIB | Happy Path penuh (`Lead → Hot Lead → New → Melengkapi Berkas → Proses → Disetujui → Akad → Booked`) | `Selesai` | `Booked` (`LUNAS`) | List: `Booked` / `Plafon Akad Rp 669.750.000` (89,3%); Detail: `Booked (7/7)` tapi `SP3K Belum Diterbitkan` |
| `#ENT-01m8-3641` | **Dewi Kartika Sari** | 23:02 WIB | Tindak lanjut `Batal / Tidak Memenuhi`, lalu `Tolak Pengajuan` di Ticket | `Batal` | `Ditolak` | List: `Cancel (Refund 100% Selesai)`; Detail: `Dibatalkan` + banner `Tidak Disetujui` (`KOL > 2`) |
| `#ENT-01m8-8288` | **Hendra Kusuma Wijaya** | 23:07 WIB | Tindak lanjut `Warm Lead`, lalu `Tolak Pengajuan` di Ticket | `Batal` | `Ditolak` | List: `Cancel (Refund 100% Selesai)`; Detail: `Dibatalkan` + `Tidak Disetujui` (`KOL > 2`) |
| `#ENT-01m8-2683` | **Terasrumah Customer** | 23:10 WIB | Tombol merah `Batal Peminatan` → `Batalkan Peminatan` di Drawer Leads | `Batal` (tidak bentuk Ticket) | — *(tidak dibuat)* | List: `Cancel (Refund 100% Selesai)`; Detail: `Dibatalkan` + template palsu penolakan SLIK `KOL > 2` |

### Kebersihan Sandbox Setelah Tes
- `BSNS-10004` sudah dikembalikan ke status **Belum Publish** (diverifikasi ulang setelah *reload*).
- Data profil `customer@terasrumah.dev` di `Stock Management → Investor` kembali ke **Terasrumah Customer | 088976972688 | Jl. Ilyasa 3 Nomor 107 | 4 aset**.
- Seluruh tab browser selesai ditutup.

---

## 2. Matriks Sinkronisasi Status Lintas Sistem

| Tahap / Aksi Uji | Internal Leads (`Leads Aset Baru`) | Internal Ticket (`Ticket Aset Baru`) | External `Daftar Peminatan` (List Card & Filter) | External `Detail Peminatan` & Stock/Investor | Kecocokan |
|---|---|---|---|---|---|
| **Submit Checkout Nasabah** (`#ENT-01m8-4967`) | `Tindak Lanjut` (Summary Total `20`, Perlu Tindak Lanjut `10`); Drawer `DP 10%: Rp85.000.000`, `Rp6.380.000/bln`, `Non Performing` | Belum ada tiket (`10`) | Card `Lead`, `DP Minimal: Rp 37.500.000` (5%), semua 5 pill filter tampil `(0)` | `Tahap 1/7 · Lead`; sudah tampil banner `"Informasi Tahapan Selanjutnya: Penerbitan Akad"`, `Cetak SP3K Resmi` nonaktif (`GET .../sp3k` `404`), data KYC mock | **Gagal Sebagian** |
| **Tindak Lanjut: `Hot Lead`** (`#ENT-01m8-4967`) | `Terverifikasi`; drawer tampil kode dummy `#TKT-2024-0891` | Terbentuk di `New (1)` (`/01M8Y9Z3BA3T9YQVBHKQSHCKFD`); judul `[AUTO-QA] Test Peminatan`, pemohon `Dewi Kartika Sari`, `Checklist 0/1 Pending`, `PIC Tiket: -` | Card `New`, `Booking Fee (UTJ): Rp 10.000.000`, filter `Terverifikasi (0)` | `New (2/7)` | **Gagal Sebagian** |
| **`New → Melengkapi Berkas`** | `Processing` | `Melengkapi Berkas` (`0 Selesai · 1 Periksa`); catatan modal tidak masuk log | **Tidak sinkron:** tampil `Diproses — Analisis & Appraisal`, filter `Pesanan Diproses (1)` | `Melengkapi Berkas (3/7)` | **Tidak Sinkron** |
| **`Melengkapi Berkas → Proses`** | `Processing` | `Diproses` (banner klaim berkas 100% lengkap meski checklist masih `0 dari 1 Siap Pending`) | `Diproses — Analisis & Appraisal`, `Pesanan Diproses (1)` | `Diproses (4/7)` | **Sinkron (status)** |
| **`Proses → Disetujui`** | `Processing` | `Disetujui` (klaim `"SP3K Telah Diterbitkan (TTE Sah)"` tanpa upload/TTE SP3K) | **Tidak sinkron:** masih `Diproses — Analisis & Appraisal` | `Disetujui (5/7)`, `Cetak SP3K Resmi` tetap mati (`404`) | **Tidak Sinkron** |
| **`Disetujui → Akad`** | `Processing` | `Akad` | **Tidak sinkron:** masih `Diproses — Analisis & Appraisal` | `Akad (6/7)` | **Tidak Sinkron** |
| **`Akad → Booked`** | `Selesai (7)`, Konversi `35%` | `Booked (7 · 63,64%)`, `LUNAS`; `Nilai Tiket VoA` naik `+Rp750jt` (`Rp.1,80M`) namun MoM `-17,08%` vs `Rp.8,74M` | `Booked`, filter `Berhasil (0)`, `Plafon Akad: Rp 669.750.000` (`89,3%`, bukan `675jt`) | `Selesai (7/7)`, masih `"Penerbitan Akad"`, `SP3K` `404`, card kanan `"SP3K Belum Diterbitkan"`; `Investor` naik `3→4 aset`; `Histori Mutasi` `-1 Unit (Sisa 8)`, tapi tabel `Aset Baru` tetap `10 Stok / 2 Terjual` | **Gagal Kritis** |
| **Tindak Lanjut: `Batal / Tidak Memenuhi`** (`#ENT-01m8-3641`) | Drawer Rangkuman `Batal / Tidak Memenuhi`, **tapi status naik ke `Terverifikasi`** | **Bocor membentuk tiket `New`** (harus tidak dibuat) | Naik ke `New` | Naik ke `New (2/7)` | **Gagal Kritis** |
| **Tindak Lanjut: `Warm Lead`** (`#ENT-01m8-8288`) | Naik ke `Terverifikasi` | Membentuk tiket `New` (`Total 13`) | `New` | `New (2/7)` | **Sinkron** |
| **Aksi Ticket: `Tolak Pengajuan`** (`#ENT-01m8-3641`, `#ENT-01m8-8288`) | `Batal (2)` lalu `Batal (3)` | `Ditolak (1)` lalu `Ditolak (2)` | **Tidak sinkron:** berubah jadi `Cancel — Pembatalan Disetujui (Batal)` + `Refund 100% Selesai`, filter `Tidak Berhasil (0)` | Badge `Dibatalkan` + banner `Tidak Disetujui`; abaikan alasan riil & tampilkan `KOL > 2`, `Plafon Diajukan Rp 750.000.000`, `CIF-9921-00812` | **Gagal Sebagian** |
| **Tombol Merah `Batal Peminatan`** (`#ENT-01m8-2683`) | `Batal (4)` (`17,4%`, drawer `Dibatalkan`) | Tidak membentuk tiket (`Total 13` tetap) | `Cancel (Refund 100% Selesai)` | Badge `Dibatalkan` + keliru menampilkan banner & detail penolakan SLIK `KOL > 2`, `Plafon Rp 750.000.000` | **Gagal Sebagian** |

---

## 3. Hasil Pengujian Fitur UI & Kontrol (Blok A–F)

### Blok A — Menu `Leads Aset Baru`
- **Summary Card & Tab:** Angka pada 4 card ringkasan sinkron mengikuti transaksi baru (`Total 20→23`, `Perlu Tindak Lanjut 10→9`, `Selesai 6→7`, `Batal/Ditolak 1→4`).
- **Search & Filter:** Pencarian ID Pesanan, filter **Pola Penjualan**, filter rentang tanggal, dan reset berjalan, namun saat filter `Primary Main` hanya memunculkan 2 baris, footer pagination tetap tertulis `"Menampilkan 10 dari 2 total leads"`.
- **Sorting & Checkbox:** Hanya kolom `ID PESANAN` dan `KODE ASSET` yang bisa mengurutkan data; kolom `NO`, `PEMINAT`, `WAKTU PEMINATAN`, dan `STATUS LEAD` tidak merespons klik. Checkbox `Select all` bisa tercentang tapi belum tersedia aksi massal.
- **Ubah PIC:** Memilih `Terasrumah Admin` pada `#ENT-01m8-4967` dan menyimpan menutup modal setelah status *loading*, tetapi setelah `Segarkan` PIC tetap kembali ke `User BSN` tanpa log aktivitas.
- **Kebocoran Profil & Dummy Drawer:** Mengisi form Step 2 Checkout dengan nama baru (termasuk draf yang belum disubmit / kena HTTP `409`) otomatis menimpa nama, nomor HP, dan alamat di seluruh riwayat Leads serta tabel `Investor` milik `customer@terasrumah.dev`. Drawer Leads juga tetap menampilkan data dummy `#TKT-2024-0891`, `DP 10% Rp85.000.000`, `Rp6.380.000/bulan`, `Pola Penjualan: -`, dan `Non Performing`.

### Blok B — Menu `Ticket Aset Baru`
- **VoA & Counter Status:** Delapan pill status di panel `Aktivitas Tiket Berjalan` sinkron saat berpindah tahap. Namun persentase perbandingan MoM `Nilai Tiket VoA Desember 2026` tercatat `-17,08%` untuk `Rp.1.800.000.000` vs November `Rp.8.740.000.000` (seharusnya `-79,41%`), dan kolom `Nomor Tiket` masih memakai ID Lead (`ENT-...`).
- **Board Drag-and-Drop & Avatar:** Memindahkan card antar-kolom di Kanban tampak pindah secara visual dan langsung mengunci atribut drag, namun setelah *reload* halaman card kembali ke kolom asal. Ikon avatar PIC di card Board tampil rusak (*broken image*).
- **Filter, Tabel & Menu Card:** Tampilan **Board ↔ Tabel**, filter `Nama Pembeli` & `Unit Bisnis`, dan menu titik tiga berfungsi baik.
- **Create Leads / Buat Tiket:** Tombol di kanan atas `Ticket Aset Baru` berlabel `+ Create Leads`, tetapi membuka form 4-tahap `Buat Tiket Aset Baru` (`/tiket/aset-baru/buat`). Modal `Pilih Unit Properti` dan hitung otomatis DP 10% (`Rp75jt`) & Plafon 90% (`Rp675jt`) berjalan normal, tetapi Step 4 mensyaratkan `0/11 Berkas Siap` (berbeda dengan External yang mensyaratkan `0/10`).
- **Checklist Berkas Awal:** Di halaman Detail Tiket, `Checklist Berkas Awal` hanya menampilkan 1 berkas tindak lanjut (`Pending`), mengabaikan 14 dokumen pengajuan dari External, dan bersifat *read-only* tanpa tombol verifikasi/centang, sementara tombol lanjut tahap tetap terbuka meski checklist masih `Pending`. `PIC Tiket` tampil `-`.

### Blok C & Dampak Duplicate Guard & Stock
- **Duplicate Guard:** `POST /api/system/v2/external/customers/primary/leads` mengembalikan `409 Conflict` selama `BSNS-10004` masih punya `Lead` atau `Ticket` aktif, lalu kembali terbuka setelah tiket mencapai `Booked`, `Ditolak`, atau `Batal`.
- **Dampak Stock `Booked`:** Mutasi di `Detail BSNS-10004` berkurang `-1 Unit` (sisa `8`, terjual `4`) dan `Investor` naik `3 → 4 aset`, tetapi tabel ringkasan `Stock Management → Aset Baru` tidak ter-update (`12 Unit | 83% Stok | 10 Stok | 2 Terjual`).

---

## 4. Status Retest Bug Lama vs Temuan Baru

### A. Status Retest Issue Sebelumnya
| Referensi Bug Lama | Status Retest (3 Des 2026) | Catatan |
|---|---|---|
| `Leads Aset Baru / 01` — Simulasi DP & Angsuran Tidak Sesuai | **Masih Gagal** | Drawer Leads masih tampil `DP 10%: Rp85.000.000` & `Rp6.380.000/bulan` untuk aset `Rp750.000.000`. |
| `Leads Aset Baru / 02` — Card Perlu Tindak Lanjut Tidak Berubah | **Terperbaiki** | Card `PERLU TINDAK LANJUT` kini langsung berubah (`10 → 9`, dll.) seiring tindak lanjut & pengajuan baru. |
| `Leads Aset Baru / 03` — Sorting Hanya di 2 Kolom | **Masih Gagal** | Tetap hanya `ID PESANAN` dan `KODE ASSET` yang berfungsi; 4 kolom lain belum bisa sort. |
| `Tiket Aset Baru / 01` — Tiket Tidak Terbentuk Setelah Lead Ditindaklanjuti | **Terperbaiki (dengan bug baru)** | Tiket kini terbentuk saat `Hot Lead` / `Warm Lead`, namun opsi `Batal / Tidak Memenuhi` ikut bocor membuat tiket. |
| `Tiket Aset Baru / 02` — Nomor Tiket Duplikat di 2 Lead | **Perbaikan Parsial** | Di menu Tiket ID sudah unik (`ENT-...`), tetapi badge tiket di drawer Leads masih hardcoded `#TKT-2024-0891`. |
| `Tiket Aset Baru / 03` — Kolom Nomor Tiket ID Lead & VoA Rp0 | **Perbaikan Parsial** | `Nilai Tiket VoA` sudah tidak `Rp0` (`Rp.1,80M`), namun hitungan MoM keliru (`-17,08%`) & kolom masih isi `ENT-...`. |
| `Daftar Peminatan / 01` — Counter Status Nol, DP 5%, Lead Tampil Akad & Mock | **Masih Gagal** | Kelima pill status tetap `(0)` (kecuali `Pesanan Diproses (1)`), `DP Minimal` `5%` (`Rp37,5jt`), `GET .../sp3k` `404` sampai `Booked`, dan data KYC masih mock. |

### B. Daftar Usulan Bug Baru (Siap ACC untuk Huly)
1. **Usulan 1 (`Leads Aset Baru / 04` — Critical):** `🐞 [BUG] | Opsi Batal atau Tidak Memenuhi di Tindak Lanjut Tetap Membentuk Tiket Baru`
2. **Usulan 2 (`Leads Aset Baru / 05` — High):** `🐞 [BUG] | Input Peminat Checkout Menimpa Data Lama dan Ubah PIC Gagal Tersimpan` *(mencakup pagination `Menampilkan 10 dari 2 total leads`)*
3. **Usulan 3 (`Tiket Aset Baru / 04` — High):** `🐞 [BUG] | Judul Transaksi Memakai AUTO-QA, Nama Pemohon Beda, dan Checklist Berkas Tanpa Aksi`
4. **Usulan 4 (`Tiket Aset Baru / 05` — Medium):** `🐞 [BUG] | Perpindahan Card Board Kembali Setelah Reload dan Hitungan Persentase VoA Salah`
5. **Usulan 5 (`Daftar Peminatan / 02` — High):** `🐞 [BUG] | Status Card Nasabah Menggabungkan Empat Tahap dan Samakan Ditolak Jadi Cancel`
6. **Usulan 6 (`Aset Baru / 16` — High):** `🐞 [BUG] | Ringkasan Stok dan Terjual pada Tabel Tetap Lama Setelah Status Booked`

---

## 5. Daftar Bukti Screenshot Teranotasi (`1920x1080`)
Tersimpan berpasangan `*_orig.png` dan `*_redbox.png` di `tmp_screenshots/leads_tiket/`:
1. `01_leads_overwrite_dan_dummy_drawer_redbox.png` — Row `#ENT-01m8-4967` (`Rama`) vs Drawer (`Dewi`) tertimpa + `DP 10% Rp85.000.000`.
2. `02_leads_filter_pagination_10_dari_2_redbox.png` — Pagination `"Menampilkan 10 dari 2 total leads"` & header tabel kurang tombol sort.
3. `03_leads_batal_jadi_terverifikasi_redbox.png` — Hasil simpan `Batal / Tidak Memenuhi` (`#ENT-01m8-3641`) malah menjadi `Terverifikasi BSN`, `#TKT-2024-0891`, dan `Lihat di Tiket Leads`.
4. `04_tiket_nama_mismatch_dan_checklist_redbox.png` — Judul `[AUTO-QA] Test Peminatan`, nama pemohon `Dewi Kartika Sari`, `Checklist Berkas Awal 0 dari 1 Siap Pending`, `PIC Tiket: -`.
5. `05_tiket_board_voa_dan_create_leads_redbox.png` — `Nilai Tiket VoA` `-17,08%` (`1,80M` vs `8,74M`), tombol `+ Create Leads`, dan avatar card Board rusak.
6. `06_external_list_filter_0_dan_cancel_redbox.png` — 5 filter `(0)` & card `Ditolak`/`Batal` disamakan jadi `Cancel — Pembatalan Disetujui` + `Refund 100% Selesai`.
7. `07_external_booked_sp3k_dan_akad_banner_redbox.png` — Stepper `Booked (7/7)` namun `DOKUMEN RESMI: SP3K Belum Diterbitkan` & data KYC mock.
8. `08_external_ditolak_alasan_palsu_redbox.png` — Pengajuan ditolak tampil badge `Dibatalkan`, alasan generik DSR, `Plafon Diajukan Rp 750.000.000`, `CIF-9921-00812`.
