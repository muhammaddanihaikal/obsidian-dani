# Ringkasan Uji Pengurangan Unit & Kombinasi Stok — BSN (4 Des 2026)

**Rujukan Lengkap:** [[LAPORAN-TEST-KOMBINASI-STOK-DAN-MULTI-NASABAH-2026-12-04]]

---

## Yang Sudah Aman
1. **Pengurangan manual stok 0 terkunci:** Di Portal Internal & Developer, tombol pengurangan manual otomatis nonaktif saat sisa stok **0**.
2. **Batas antrean pengurangan manual ganda:** Pengajuan pengurangan manual paralel terkunci di batas sisa stok (contoh **2/2** di **BSNS-10009**), tidak bisa ajukan melebihi sisa.
3. **Balapan multi-nasabah & batal otomatis (*auto-cancel*):** Saat 1 nasabah mencapai **Booked** (atau pengurangan manual disetujui hingga stok **0**), tiket/lead saingan otomatis dibatalkan sistem dengan alasan `"Stok aset habis"`.
4. **Pelepasan kuota saat ditolak / batal:** Tiket yang **Ditolak** atau **Batal** sebelum **Booked** tidak memotong kuota unit.
5. **Sinkronisasi ke Investor & Histori Mutasi Internal:** Transaksi **Booked** tercatat di menu **Investor** dan tab **Histori Mutasi** Internal.

---

## Yang Masih Issue
1. **Stok 0 masih bisa dibeli hingga Booked / Akad:** Pengajuan dari External maupun **Buat Tiket Aset Baru** Internal tidak diblokir saat stok **0** (**JPMS-10014** tembus **Booked** menjadi **3/2 terjual**, **BSNS-10006** lolos sampai **Akad**).
2. **Approval pengurangan manual tetap lolos di sisa stok 0 (*oversell*):** Pengajuan **Blok M-02** pada **BSNS-10009** tetap bisa disetujui saat sisa stok **0**, sehingga tercatat **3 Unit** terjual dari **2 Unit** rilis.
3. **Tombol Tolak Pengurangan Unit gagal:** Aksi menolak pengurangan manual di **Approval Aset Baru** gagal tersimpan (**HTTP 400**).
4. **Alasan batal stok habis keliru di portal nasabah:** Tiket yang batal otomatis karena stok habis tampil di akun nasabah sebagai penolakan kredit (**DSR threshold** / **KOL > 2**) dengan status **Refund 100% Selesai**.
5. **Tabel & status unit belum sinkron setelah terjual:**
   - **Internal:** Tabel **Aset Baru** tetap menampilkan stok utuh, status **Publish** tidak otomatis nonaktif saat stok **0**, dan unit habis tidak masuk **Sold out Aset**.
   - **External:** Katalog/detail unit stok **0** tetap aktif dan sisa unit tidak langsung terpotong.
   - **Developer:** Angka terjual & **Histori Mutasi** tidak sinkron dengan tiket **Booked**, serta **Input Lead Baru** otomatis memilih unit stok **0** (**Belum Publish**) dan menampilkan unit **Draft**/**Review**.

---

## Belum Dites Penuh
* Submit akhir **Buat Tiket Aset Baru** Internal pada unit stok **0** (tertahan di 9/11 berkas karena batas teknis tool upload browser).
* Pembatalan mandiri oleh nasabah (**Batal Peminatan**) pada unit sisa **1** sebelum **Booked**.

---

## Pengelompokan Issue Pengurangan Unit & Stok yang Sudah Di-Approve Dani (4 Des 2026)

| No | Portal | Judul Issue | Status Huly | Status Approve |
|---|---|---|---|---|
| 1 | Internal | **Tidak Bisa Melakukan Reject Pengajuan Pengurangan Unit** | Dihapus sementara dari Huly (ex `BSN_I-227`) | ✅ Approved |
| 2 | Developer | **Riwayat Pengajuan Pengurangan Unit Belum Masuk ke Riwayat Aktivitas Aset** | Draf siap naik (menunggu ACC Huly) | ✅ Approved |
| 3 | Developer | **Pengurangan Unit Disetujui Tercatat ke Terjual Bukan Memotong Total Unit dan Sisa Stok** | Draf siap naik (menunggu ACC Huly) | ✅ Approved |
| 4 | Developer & Internal | **Total Unit Langsung Berubah Sebelum Edit Stok Disetujui** | Draf siap naik (menunggu ACC Huly) | ✅ Approved |
| 5 | Internal | **Stok Unit pada Edit Aset Bisa Diubah Lebih Kecil dari Jumlah Terjual** | Draf siap naik (menunggu ACC Huly) | ✅ Approved |
