# PT XYZ · Mobile Lending Application

Solution design untuk assessment **Solution Analyst**. Rancangan mencakup aplikasi mobile untuk Borrower dan Back Office untuk Approver serta Admin, dari registrasi dan pengajuan kredit hingga pencairan, pembayaran cicilan, dan pelunasan.

## Prototipe Figma

| Peran | Prototipe versi terakhir | Alur yang dapat dicoba |
| --- | --- | --- |
| Borrower · Mobile | [Buka prototipe dari layar Masuk](https://www.figma.com/proto/q5ftmRq3dMZKqoncc3Fs0l?node-id=18-13&starting-point-node-id=18%3A13) | Daftar atau masuk, siapkan pengajuan, verifikasi rekening, tandatangani perjanjian, pantau status, lalu bayar cicilan setelah dana cair. |
| Approver · Back Office | [Buka prototipe dari Antrean Pengajuan](https://www.figma.com/proto/ZTbVIAOMSTspSV01DgEpjj?node-id=1-167&starting-point-node-id=1%3A167) | Buka antrean, tinjau snapshot dan dokumen pemohon, lalu setujui atau tolak pengajuan. |
| Borrower · Wireflow | [Lihat wireflow di Figma](https://www.figma.com/design/q5ftmRq3dMZKqoncc3Fs0l?node-id=1-350) | Ikuti perpindahan layar untuk registrasi, pengajuan, status, pembayaran, dan pelunasan. |

Kedua prototipe memakai contoh pengajuan `ORD-000123`. Tombol pemeriksaan status di prototipe menyimulasikan hasil keputusan, pencairan, dan pembayaran. Pada rancangan sistem, tombol tersebut hanya membaca status terbaru dari server.

## Deliverable assessment

| Deliverable | Artefak | Isi |
| --- | --- | --- |
| **DEL-001 · High Level Design Architecture** | [PT-XYZ-Architecture-Revised.drawio](PT-XYZ-Architecture-Revised.drawio) | Arsitektur Mobile App dan Back Office, service, integrasi provider, kepemilikan data, serta logging. |
| **DEL-002 · Screen Flow** | [PT-XYZ-Screen-Flow-Revised.drawio](PT-XYZ-Screen-Flow-Revised.drawio) | Alur Borrower dan Approver dengan percabangan keputusan, pencairan, pembatalan, dan pembayaran. |
| **DEL-002 · ERD** | [PT-XYZ-Data-Model-Revised.drawio](PT-XYZ-Data-Model-Revised.drawio) | ERD Oracle dan pemetaan MongoDB, Redis, serta S3. |
| **DEL-003 · API Detail Design** | [PT-XYZ-API-Specifications.docx](PT-XYZ-API-Specifications.docx) | Endpoint Identity, Lending, dan Notification, contoh request dan response, serta kontrak event RabbitMQ. |
| **DEL-004 · Screen Behavior Detail Design** | [PT-XYZ-Use-Case-Scenarios.docx](PT-XYZ-Use-Case-Scenarios.docx) | Perilaku layar, kondisi awal dan akhir, tindakan pengguna, skenario alternatif, error, serta pemetaan `REQ-001`–`REQ-010`. |
| **Pendukung · Use Case Diagram** | [PT-XYZ-Use-Case-Revised.drawio](PT-XYZ-Use-Case-Revised.drawio) | Ringkasan Borrower, Approver, dan Admin, termasuk hubungan dengan provider eksternal. |

File diagram dapat dibuka di [diagrams.net](https://app.diagrams.net/). Letakkan README dan berkas pada tabel di folder yang sama agar tautan relatif dapat dibuka.

## Aturan utama rancangan

- Borrower mendaftar dengan data diri, email, nomor HP, selfie, dan dokumen identitas. Login mendukung password serta biometric pada perangkat yang mendukung, dengan satu sesi aktif per akun.
- Nominal maksimum adalah **Rp12.000.000** dan tenor maksimum **12 periode × 30 hari**. Pengajuan baru diblokir saat ada pengajuan berjalan, pencairan belum selesai, atau pinjaman belum lunas.
- Satu `ORDER_ID` digunakan sejak persiapan. Submit mengubah `IS_SUBMITTED` menjadi `1` dan menyimpan snapshot serta versi dokumen yang menjadi dasar review Approver.
- Persetujuan memicu email dan SMS ke kontak terdaftar. Pinjaman dan jadwal cicilan baru terbentuk setelah bank mengonfirmasi pencairan berhasil. Hasil pencairan tercatat terpisah dari keputusan kredit.
- Borrower dapat melihat sisa pokok dan tagihan. Pembayaran melalui Virtual Account diperbarui setelah konfirmasi provider tervalidasi.

## Ringkasan arsitektur

Mobile App dan Back Office mengakses API Gateway. **Identity Service** mengelola akun dan sesi. **Lending Service** menangani pengajuan, keputusan, pencairan, dan pembayaran. **Notification Service** memproses pemberitahuan dari event RabbitMQ.

Data bisnis dan riwayat tersimpan di OracleDB, sesi dan challenge biometric di Redis, serta file dokumen di S3. Log Collector mengirim log teknis ke MongoDB secara asinkron agar gangguan logging tidak menghambat transaksi kredit.
