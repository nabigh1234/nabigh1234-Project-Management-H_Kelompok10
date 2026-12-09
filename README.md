# Website Sistem Pendaftaran Klinik Sehat — Manajemen Proyek dengan Odoo 19 ERP

Repositori ini berisi dokumentasi dan bukti implementasi Capstone Project Manajemen Proyek (Odoo 19 Community Edition) untuk studi kasus pengembangan Website Sistem Pendaftaran Pasien Klinik Sehat.

Proyek dikelola dengan modul standar Odoo 19 Community Edition: Project, Task, Milestone, dan Dependency, lengkap dengan papan Kanban dan Gantt Chart pada satu platform. Perencanaannya didukung Work Breakdown Structure (WBS), Critical Path Method (CPM), RACI Matrix, analisis pemangku kepentingan, cost baseline, dan risk register.

## Identitas Kelompok & Pengampu

- **Mata Kuliah / Kelas:** Project Management — H (Semester 5)
- **Kelompok:** 10
- **Program Studi:** S1 Teknik Informatika, FST UIN Maulana Malik Ibrahim Malang
- **Dosen Pengampu:** Supriyono, M.Kom
- **Periode Proyek:** 5–13 Oktober 2026 (9 hari kalender; durasi minimum hasil CPM 5 hari kerja)

| Peran | Nama | NIM |
|---|---|---|
| Ketua / Project Manager & System Analyst | Ahmad Nabigh Kamaluddin | [ISI NIM] |
| Anggota / Developer & QA Tester | Ahmad Zanuar Dito Ananda | [ISI NIM] |

## Lingkup Proyek

- **Fitur (6):** Home/Informasi Klinik, Pendaftaran Pasien, Jadwal Dokter, Informasi Dokter, Login, serta Database Dokter dan Pasien.
- **Di luar lingkup:** aplikasi mobile native, pembayaran online, integrasi BPJS, dan rekam medis elektronik penuh.
- **Sumber daya:** dua anggota tim, laptop/PC, internet, dan Odoo 19 Community Edition (lisensi gratis).

## Ringkasan Hasil Proyek & Pengujian

Detail lengkap WBS, CPM, RACI, cost baseline, risk register, dan pengujian tersedia pada dokumen proyek: paper JUSTIN (*Analisis Penerapan Manajemen Proyek Odoo 19 pada Pengembangan Website Pendaftaran Klinik Sehat*), Laporan Akhir Implementasi Project Management dengan Odoo 19 ERP, dan LKM Capstone Project Manajemen Proyek. [ISI: tautan ke folder dokumen setelah diunggah ke repositori]

- **Perencanaan (WBS dan Milestone):** WBS empat tingkat terdiri atas satu proyek, empat fase, dan 16 subtask, yang dipetakan ke sembilan task utama dan lima milestone (M1 Analisis Kebutuhan, M2 Perancangan dan Database, M3 Pengembangan Website, M4 Pengujian Sistem, M5 Proyek Selesai).
- **Jadwal (CPM):** durasi minimum 5 hari kerja dengan empat jalur kritis; hanya halaman login yang memiliki float 1 hari (ES 1, LS 2).
- **Biaya:** cost baseline Rp1.250.000, terdiri atas Internet Rp100.000, dokumentasi/laporan Rp50.000, domain Rp0, Odoo 19 Community Rp0, dan tenaga kerja simulasi Rp1.100.000 (11 orang-hari × Rp100.000, tarif asumsi penulis). Biaya non-tenaga kerja aktual Rp150.000 sama dengan baseline, sehingga varians Rp0.
- **Audit Jadwal pada Odoo:** Gantt Chart menjadwalkan proyek pada 5–13 Oktober 2026. Pemeriksaan terhadap predecessor menemukan tiga ketidakselarasan: halaman dokter dan halaman jadwal dokter dijadwalkan sebelum database dokter, dan halaman pendaftaran pasien dijadwalkan sebelum database pasien. Pengujian sistem juga dimulai pada hari yang sama dengan database dokter.
- **Kapasitas Tim:** total usaha sembilan task adalah 11 orang-hari, sehingga tim dua orang memerlukan setidaknya 6 hari kerja. Durasi 5 hari kerja pada CPM adalah batas bawah teoretis karena CPM mengasumsikan sumber daya tidak terbatas.
- **Status Task saat Pencatatan:** satu Done (analisis kebutuhan), satu In Progress (halaman pendaftaran pasien), satu Testing (pengujian sistem), dan enam To Do.
- **Risk Register:** lima risiko (R1–R5), dengan R1 (tanggal task tidak selaras dengan dependency) dan R2 (beban melebihi kapasitas dua anggota) berprobabilitas Tinggi.
- **Pengujian Black-Box:** target 6 fitur Lulus (100%). Hasil: [ISI: jumlah fitur PASS dan FAIL dari pengujian 12–13 Oktober 2026].
- **Kemudahan Penggunaan (SUS, N = 2):** target skor rata-rata ≥ 68. Hasil: [ISI: skor tiap responden dan rata-ratanya].
- **Kinerja Jadwal & Biaya (EVM):** [ISI: SPI dan CPI dari LKM Capstone].

> Bagian bertanda `[ISI: ...]` diisi setelah datanya tersedia dari pengujian dan timesheet Odoo.
