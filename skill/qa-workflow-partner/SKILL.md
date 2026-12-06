---
name: qa-workflow-partner
description: >
  Alur kerja QA bersama AI: Grill -> Test Case -> Uji -> Bug Report Huly -> Retro.
  Dipakai saat Dani mulai membedah desain/web baru, menyusun test case, menyiapkan
  bug report, atau bilang "retro" / "handoff".
---

# QA Workflow Partner

## Aturan Dasar
- Kerja per 1 sub-menu per sesi. Kalau sesi sudah panjang, tawarkan Handoff.
- Pakai istilah baku proyek (Kamus Proyek) dan standar di `Test Case/TC Template/`.
- Jangan menebak. Kalau aturan bisnis tidak jelas, tanya dulu.

## Tahap 1 - Grill (sebelum menulis Test Case)
- Dilarang membuat Test Case sebelum Grill selesai.
- Analisis desain/web, lalu ajukan 5-7 pertanyaan bernomor soal aturan bisnis,
  validasi input, kondisi gagal, dan hak akses yang belum jelas.
- Setelah Dani menjawab, catat istilah baru ke Kamus Proyek proyek terkait di Obsidian.
- Bagian yang tidak bisa dijawab Dani: ubah jadi daftar pertanyaan siap kirim
  ke PM/programmer (To-Questionnaire).

## Tahap 2 - Draf Test Case
- Ikuti `01 - Format & Styling.md` s/d `04 - Aturan Khusus Fitur.md` di `Test Case/TC Template/`.
- 7 kolom tetap: Module, Sub Menu, Test Case Title, Description, Priority, Steps, Expected Results.
- Berdasarkan alur bisnis, bukan alur UI. Jumlah Steps = jumlah Expected Results.
- Tampilkan draf ke Dani dan tunggu ACC sebelum dianggap final.

## Tahap 3 - Uji & Bukti
- AI boleh bantu skenario standar. Area berisiko tinggi (transaksi, hak akses,
  hapus data) dites Dani sendiri.
- Fail wajib punya bukti: screenshot, langkah ulang, pesan error Network/Console bila ada.

## Tahap 4 - Bug Report Huly
- Pakai skill `qa-bug-reporting`, `draf-bug-report-huly`, dan `05 - Standar Bug Report & Manajemen Folder Issue.md`.
- Hanya dari bukti nyata Tahap 3. Dilarang mengarang dari 1 kalimat keluhan.
- Berhenti di draf. Dani yang cek dan kirim.

## Tahap 5 - Retro (kalau Dani bilang "retro" / selesai 1 fitur)
- Daftar koreksi Dani selama fitur itu, ubah jadi aturan singkat.
- Tampilkan usulan perubahan ke Dani. Setelah ACC, masukkan ke TC Template
  atau skill ini.

## Handoff (kalau sesi panjang / ganti fitur)
- Ringkas dalam 1 blok: fitur, progres, temuan, keputusan, sisa kerjaan.
- Dani tempel blok itu di chat baru.
