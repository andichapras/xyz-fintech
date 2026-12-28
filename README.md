# PT XYZ · Mobile Lending Application

PT XYZ ingin memperluas jangkauan layanan pinjaman melalui aplikasi mobile. Rancangan ini memungkinkan nasabah mengajukan pinjaman hingga **Rp12.000.000**, memantau keputusan dan pencairan, serta melihat sisa utang dan membayar cicilan.

Repositori ini berisi rancangan solusi dan prototipe untuk [Test Assessment – Solution Analyst](Test%20Assessment%20-%20Solution%20Analyst.pdf). Tujuh user story pada soal dijabarkan menjadi sepuluh kebutuhan fungsional (`REQ-001`–`REQ-010`) dan empat tugas desain.

[Prototipe Figma](#prototipe-figma) · [Alur pinjaman](#alur-pinjaman) · [Arsitektur dan data](#arsitektur-dan-data) · [Dokumen assessment](#dokumen-assessment) · [Pemetaan kebutuhan](#pemetaan-kebutuhan)

## Pengguna dan ruang lingkup

| Pengguna | Aplikasi | Tanggung jawab |
| --- | --- | --- |
| **Borrower** | Mobile Android dan iOS | Mendaftar, mengajukan pinjaman, memantau status, melihat tagihan, dan membayar cicilan atau melunasi pinjaman. |
| **Approver** | Back Office Web | Meninjau data pemohon, dokumen, dan hasil penilaian kelayakan. Menyetujui atau menolak pengajuan tanpa mengubah nominal dan tenor. |
| **Admin** | Back Office Web | Mengelola versi kebijakan pinjaman dan jadwal pengingat pembayaran. Keputusan kredit tetap menjadi kewenangan Approver untuk pengajuan yang lolos penilaian awal. |

Fokus assessment adalah pengalaman Borrower di aplikasi mobile. Rancangan Back Office menjelaskan bagaimana petugas memproses pengajuan dan mengelola kebijakan yang memengaruhi pengalaman tersebut.

## Prototipe Figma

Gunakan contoh pengajuan `ORD-000123` untuk mengikuti proses dari dua sisi.

1. **[Borrower · Mulai dari layar Masuk](https://www.figma.com/proto/q5ftmRq3dMZKqoncc3Fs0l?node-id=18-13&starting-point-node-id=18%3A13)** — Daftar atau masuk, pilih nominal dan tenor, verifikasi rekening, lalu tanda tangani dan kirim pengajuan.
2. **[Approver · Buka Antrean Pengajuan](https://www.figma.com/proto/ZTbVIAOMSTspSV01DgEpjj?node-id=1-167&starting-point-node-id=1%3A167)** — Tinjau data dan dokumen yang tersimpan saat pengajuan dikirim, lalu setujui atau tolak pengajuan.
3. **Kembali ke prototipe Borrower** untuk memeriksa status keputusan, melihat pencairan, dan mencoba pembayaran cicilan.

[Lihat peta perpindahan layar Borrower di Figma](https://www.figma.com/design/q5ftmRq3dMZKqoncc3Fs0l?node-id=1-350) untuk menelusuri percabangan alur.

> Tombol pemeriksaan status di prototipe menyimulasikan hasil keputusan, pencairan, dan pembayaran. Dalam rancangan sistem, tombol tersebut hanya membaca status terbaru dari server.

## Alur pinjaman

### 1. Registrasi dan akses akun

Borrower mengisi data diri, email, nomor HP, pekerjaan, dan penghasilan, lalu mengunggah KTP, swafoto, swafoto bersama KTP, dan bukti penghasilan. Registrasi yang terputus dapat dilanjutkan dengan akun yang sama. Setelah akun aktif, Borrower dapat masuk dengan password atau biometrik yang telah didaftarkan pada perangkat yang mendukung. Setiap akun memiliki maksimal satu sesi aktif.

### 2. Simulasi dan pengajuan

Borrower memilih nominal dan tenor. Aplikasi menampilkan bunga, biaya, dana bersih, cicilan, dan total pembayaran sebelum Borrower menyetujui perjanjian.

| Contoh simulasi | Nilai |
| --- | ---: |
| Pokok pinjaman | Rp6.000.000 |
| Tenor | 6 periode × 30 hari |
| Bunga flat per periode | 1% dari pokok awal |
| Biaya administrasi yang dipotong saat pencairan | Rp100.000 |
| Dana yang diterima Borrower | **Rp5.900.000** |
| Cicilan per periode | **Rp1.060.000** |
| Total enam cicilan | **Rp6.360.000** |

Angka di atas mengikuti contoh pada spesifikasi API §3.8. Tarif dan biaya bersifat ilustratif.

Sistem membuat satu `ORDER_ID` sejak tahap persiapan. Setelah rekening terverifikasi dan perjanjian ditandatangani, Borrower mengirim pengajuan. Sistem memeriksa ulang kelayakan pengajuan baru, mengubah `IS_SUBMITTED` menjadi `1`, lalu menyimpan salinan data pemohon (*snapshot*), referensi versi dokumen, dan riwayat dalam satu transaksi.

### 3. Penilaian, keputusan, dan pencairan

Sistem menilai kelayakan berdasarkan data pemohon, kebijakan pinjaman, dan informasi kredit dari penyedia eksternal. Pengajuan yang tidak memenuhi syarat ditolak. Pengajuan yang lolos masuk ke antrean Approver. Jika penyedia mengalami gangguan, sistem mencatat `SCORING_FAILED` agar penilaian dapat diulang.

Borrower dapat membatalkan pengajuan sebelum keputusan akhir. Jika pembatalan dan keputusan terjadi bersamaan, sistem hanya menerima perubahan pertama yang valid dan meminta pihak lain memuat ulang status.

**Persetujuan kredit dan pencairan dana memiliki status terpisah.** Setelah keputusan `APPROVED` tersimpan, sistem memproses notifikasi email dan SMS ke kontak terdaftar serta memulai pencairan melalui bank.

| Hasil pencairan | Dampak bagi Borrower |
| --- | --- |
| `PENDING`, `RECONCILING`, atau `RETRYABLE` | Pengajuan tetap disetujui. Tagihan belum terbentuk dan pengajuan baru masih diblokir. Jika hasil transfer belum pasti, sistem memeriksa referensi bank semula sebelum mencoba kembali. |
| `SUCCESS` | Sistem membentuk satu pinjaman aktif beserta jadwal cicilan. |
| `FAILED_FINAL` | Setelah bank memastikan dana tidak ditransfer, riwayat tetap menampilkan persetujuan dan alasan kegagalan pencairan. Borrower dapat mengajukan kembali jika tidak ada kewajiban lain. |

### 4. Tagihan dan pelunasan

Beranda menampilkan sisa pokok, tagihan tertua yang belum dibayar, dan tanggal jatuh tempo. Borrower membayar satu cicilan penuh melalui Virtual Account (VA), termasuk denda jika ada. Sistem memperbarui saldo setelah memvalidasi konfirmasi pembayaran dari penyedia.

Pada contoh di atas, cicilan pertama terdiri dari Rp1.000.000 pokok dan Rp60.000 bunga. Setelah pembayaran terkonfirmasi, **sisa pokok menjadi Rp5.000.000**. Borrower juga dapat melunasi pinjaman lebih awal jika tidak ada tunggakan. Setelah semua kewajiban selesai, status pinjaman menjadi `PAID_OFF`.

## Arsitektur dan data

Aplikasi mobile dan Back Office mengakses layanan melalui **API Gateway**. Tiga layanan berbagi satu instans OracleDB dengan skema terpisah sesuai tanggung jawab masing-masing.

| Layanan | Tanggung jawab | Integrasi dan penyimpanan |
| --- | --- | --- |
| **Identity Service** | Registrasi, aktivasi akun, login, kredensial perangkat, dan sesi | OracleDB untuk akun dan kredensial. Redis untuk sesi aktif dan *challenge* biometrik. |
| **Lending Service** | Profil, dokumen, pengajuan, penilaian, keputusan, pencairan, tagihan, pembayaran, dan kebijakan | OracleDB untuk transaksi dan riwayat. S3 untuk berkas privat. Integrasi dengan penyedia informasi kredit, tanda tangan elektronik, bank, dan payment gateway. |
| **Notification Service** | Memproses event bisnis, mengirim pemberitahuan, dan mencatat hasil per kanal | RabbitMQ untuk menerima event, OracleDB untuk riwayat pengiriman, serta penyedia email, SMS, dan push notification. |

Tiga mekanisme menjaga konsistensi proses saat terjadi gangguan.

- **Pengajuan ganda.** Saat submit, Lending mengunci data Borrower dan memeriksa kembali pengajuan serta pinjaman aktif. Pengulangan permintaan yang sama menggunakan `Idempotency-Key` yang sama.
- **Gangguan notifikasi.** Lending menyimpan keputusan, riwayat, dan event dalam satu transaksi melalui *Transactional Outbox*. Event diteruskan ke RabbitMQ setelah transaksi berhasil. Jika email berhasil dan SMS gagal, hanya SMS yang dikirim ulang.
- **Konfirmasi pembayaran berulang.** Sistem memeriksa referensi transaksi penyedia dan mencatat alokasi pembayaran satu kali agar saldo tidak berkurang dua kali.

Riwayat bisnis tersimpan di OracleDB. Log Collector mengirim log teknis dari API Gateway dan layanan ke MongoDB secara asinkron.

Lihat [Kamus data dan contoh transaksi](Data-Dictionary.md) untuk menelusuri lokasi penyimpanan, isi 28 tabel OracleDB, serta contoh data pengajuan `ORD-000123` sampai pembayaran cicilan pertama.

## Dokumen assessment

Untuk melihat diagram, buka [draw.io (diagrams.net)](https://app.diagrams.net/), pilih **File → Open From → Device**, lalu pilih berkas `.drawio` sesuai kolom **Nama file**. Gunakan tab di bagian bawah editor untuk berpindah halaman diagram.

| Tugas | Dokumen | Nama file | Isi |
| --- | --- | --- | --- |
| Acuan | [Soal assessment](Test%20Assessment%20-%20Solution%20Analyst.pdf) | `Test Assessment - Solution Analyst.pdf` | Tujuh user story dan empat tugas desain. |
| DEL-001 | [High Level Design Architecture](Architecture.drawio) | `Architecture.drawio` | Komponen sistem, integrasi eksternal, kepemilikan data, dan koordinasi registrasi. |
| DEL-002 | [Screen Flow](Screen-Flow.drawio) | `Screen-Flow.drawio` | Enam diagram dari akses akun hingga pembayaran, termasuk pembatalan dan rekonsiliasi pencairan. |
| DEL-002 | [Entity Relationship Diagram (ERD)](Data-Model.drawio) | `Data-Model.drawio` | Relasi data Oracle sepanjang siklus pinjaman serta pemetaan MongoDB, Redis, dan S3. |
| DEL-003 | [API Specifications](API-Specifications.docx) | `API-Specifications.docx` | 44 operasi HTTP dengan contoh request, respons, dan error, serta satu kontrak event RabbitMQ. |
| DEL-004 | [Use Case Scenario dan Screen Behavior](Use-Case-Scenario.docx) | `Use-Case-Scenario.docx` | 16 skenario interaksi, alur alternatif, dan referensi API. |
| Pendukung | [Business Requirements & Scope Baseline](solution-analyst-requirements.md) | `solution-analyst-requirements.md` | Sumber kebutuhan, aturan bisnis, asumsi, dan batasan awal. |
| Pendukung | [Use Case Diagram](Use-Case.drawio) | `Use-Case.drawio` | Hubungan antara pengguna, fitur, dan penyedia eksternal. |
| Pendukung | [Kamus data dan contoh transaksi](Data-Dictionary.md) | `Data-Dictionary.md` | Lokasi penyimpanan, fungsi tabel, contoh data, dan perhitungan sisa pokok. |

## Pemetaan kebutuhan

Tabel ini menghubungkan tujuh user story pada soal dengan skenario dan bagian spesifikasi API yang relevan.

| Kebutuhan | ID requirement | Skenario | Bagian API |
| --- | --- | --- | --- |
| Registrasi dan unggah dokumen | REQ-001 | UC-01 | §2.1–2.3, §3.1, §3.4–3.5 |
| Login dengan password atau biometrik | REQ-002–003 | UC-02, UC-03 | §2.4, §2.6–2.9 |
| Melihat sisa utang dan tagihan | REQ-004–005 | UC-04, UC-12 | §3.7, §3.22–3.23 |
| Batas nominal dan tenor | REQ-006–007 | UC-05, UC-07 | §3.8–3.9, §3.13 |
| Pengajuan diterima atau ditolak | REQ-008 | UC-07, UC-08, UC-10, UC-11 | §1.2, §3.13–3.16, §3.18–3.20 |
| Notifikasi persetujuan melalui email dan SMS | REQ-009 | UC-08, UC-15 | §3.20, §4.1–4.2 |
| Pembatasan pengajuan baru | REQ-010 | UC-04, UC-05, UC-07, UC-08 | §3.7, §3.13–3.14, §3.21–3.22 |

## Asumsi dan batasan

- **Tenor dan jatuh tempo.** Soal menetapkan tenor maksimal satu tahun dan tagihan bulanan. Rancangan menggunakan maksimal 12 periode masing-masing 30 hari (360 hari). Jatuh tempo pertama dihitung 30 hari sejak pencairan. Tanggal jatuh tempo dapat bergeser terhadap tanggal kalender bulanan.
- **Pengajuan baru.** Rancangan menafsirkan REQ-010 dengan logika **OR**. Satu pengajuan berjalan, pencairan yang belum selesai, atau pinjaman yang belum lunas sudah cukup untuk memblokir pengajuan baru. Persiapan yang belum dikirim tidak memblokir.
- **Keputusan desain.** Diagram dan spesifikasi API memperinci beberapa hal yang masih terbuka di baseline awal, termasuk pembagian tiga layanan, penggunaan MongoDB untuk log teknis, dan penyelesaian pencairan gagal final.
- **Batas assessment.** Cakupan pekerjaan adalah desain solusi dan prototipe. Jenis izin PT XYZ, verifikasi identitas dan penghasilan, ketentuan biaya, serta kontrak penyedia perlu dikonfirmasi sebelum implementasi produksi.
