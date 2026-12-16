# Business Requirements & Scope Baseline

**Project:** PT XYZ — Mobile Lending Application  
**Document:** Solution Analyst Assessment  
**Version:** 1.1  
**Date:** 5 December 2026  
**Status:** Working baseline for Data Requirement Analysis

## 1. Introduction

PT XYZ adalah perusahaan fintech yang ingin memperluas jangkauan pengguna melalui aplikasi pinjaman online. Dokumen ini menetapkan requirement, business rules, regulatory references, keputusan teknis, dan batasan scope sebelum penyusunan logical data model, ERD, arsitektur, API, serta screen design.

### 1.1. Source classification

| Prefix | Source | Meaning |
|---|---|---|
| REQ | Assessment | Requirement eksplisit dari dokumen assessment. |
| DEL | Assessment | Deliverable yang diminta. |
| BR | Business decision | Kebijakan yang ditentukan pengguna atau disepakati dalam pembahasan. |
| REG | Regulatory reference | Ketentuan OJK yang digunakan sebagai referensi desain. |
| TR | Technical decision | Teknologi dan prinsip implementasi. |
| SL | Scope limitation | Batasan pengerjaan assessment. |
| OD | Open decision | Usulan atau keputusan yang belum final. |

Aturan turunan dari assessment diberi referensi REQ terkait. Usulan yang belum dikonfirmasi secara eksplisit dicatat sebagai OD, bukan requirement final. Contoh nominal, skor, dan tarif bukan nilai produksi.

### 1.2. Business model assumption

Produk dirancang sebagai pinjaman konsumtif bagi individu. Jenis izin PT XYZ tidak dijelaskan dalam assessment. Persyaratan borrower mengacu pada regulasi LPBBTI (Layanan Pendanaan Bersama Berbasis Teknologi Informasi), yaitu model layanan yang mempertemukan pemberi dan penerima dana melalui platform elektronik. Sisi pemberi dana dan pengelolaan sumber pendanaan diasumsikan berada di luar scope. Desain ini bukan klaim kepatuhan LPBBTI secara menyeluruh.

## 2. Assessment requirements

Sumber: `Test Assessment - Solution Analyst.pdf`, halaman 1.

| ID | Functional requirement |
|---|---|
| REQ-001 | Registrasi menggunakan data diri, email, nomor telepon, foto diri, dan KTP. |
| REQ-002 | Login menggunakan password. |
| REQ-003 | Login menggunakan biometric apabila perangkat mendukung. |
| REQ-004 | Menampilkan sisa hutang jika ada. |
| REQ-005 | Menampilkan tagihan bulanan jika ada. |
| REQ-006 | Maksimum pinjaman Rp12.000.000. |
| REQ-007 | Maksimum tenor satu tahun. |
| REQ-008 | Pengajuan diproses hingga diterima atau ditolak. |
| REQ-009 | Pengajuan diterima memicu notifikasi melalui email dan nomor telepon terdaftar. |
| REQ-010 | Pengajuan baru tidak diperbolehkan ketika ada proses pengajuan atau pinjaman belum lunas. |

**Interpretasi REQ-010:** kondisi menggunakan OR; salah satu kondisi sudah cukup untuk memblokir pengajuan baru. Ini merupakan interpretasi atas redaksi assessment, bukan kutipan literal.

### 2.1. Mandatory deliverables

| ID | Deliverable |
|---|---|
| DEL-001 | High Level Design Architecture. |
| DEL-002 | Screen Flow dan ERD. |
| DEL-003 | API Detail Design menggunakan UML, ERD, flowchart atau alat desain relevan. |
| DEL-004 | Screen Behavior Detail Design berdasarkan Screen Flow. |

## 3. Actors and application scope

| Role | Application | Responsibility |
|---|---|---|
| BORROWER | Mobile Android/iOS | Registrasi, login, pengajuan, persetujuan perjanjian, pembatalan sebelum keputusan, pembayaran, pelunasan, riwayat, profil. |
| APPROVER | Back Office Web | Meninjau pengajuan, dokumen, hasil penilaian; approve/reject. |
| ADMIN | Back Office Web | Mengelola konfigurasi bisnis dan jadwal reminder. |

| ID | Business rule |
|---|---|
| BR-USR-001 | Tiga role: BORROWER, APPROVER, ADMIN. |
| BR-USR-002 | Borrower menggunakan mobile Android atau iOS. |
| BR-USR-003 | Approver dan Admin menggunakan Back Office Web. |
| BR-USR-004 | Detail UI Back Office di luar scope. |
| BR-USR-005 | Akun internal sudah tersedia; tidak ada registrasi publik untuk role internal. |
| BR-USR-006 | Satu NIK hanya dapat memiliki satu akun Borrower. |
| BR-USR-007 | Email dan nomor HP unik sebagai login identifier. |
| BR-USR-008 | Admin mengelola kebijakan, bukan mengubah transaksi finansial atau keputusan approval secara langsung. |
| BR-USR-009 | Borrower dapat melihat riwayat seluruh pengajuan dan pinjaman miliknya. |

## 4. Business rules

### 4.1. Registration and profile

| ID | Business rule |
|---|---|
| BR-REG-001 | Borrower melakukan registrasi secara mandiri. |
| BR-REG-002 | Foto KTP wajib. |
| BR-REG-003 | Foto selfie wajib. |
| BR-REG-004 | Foto selfie sambil memegang KTP wajib. |
| BR-REG-005 | Tidak ada face matching dalam scope. |
| BR-REG-006 | Informasi pekerjaan diisi saat registrasi. |
| BR-REG-007 | Borrower dapat memperbarui data profil yang diizinkan. |
| BR-REG-008 | NIK dan data identitas utama tidak dapat diubah mandiri. |
| BR-REG-009 | Rekening pencairan baru diisi saat pengajuan. |
| BR-REG-010 | Perubahan profil tidak mengubah snapshot historis pengajuan. |

| Data group | Attributes / documents | Edit policy |
|---|---|---|
| Account | Email, nomor HP, password | Dapat diubah; email/HP tetap unik; konfirmasi password sebagai pendekatan awal tanpa OTP. |
| Identity | NIK, nama sesuai KTP, tempat/tanggal lahir, jenis kelamin, nama gadis ibu kandung | Tidak dapat diubah mandiri. |
| Personal profile | Status pernikahan, pendidikan terakhir | Dapat diubah. |
| Address | Alamat KTP dan domisili | Domisili dapat diubah; alamat KTP memerlukan verifikasi dokumen. |
| Employment | Jenis pekerjaan, perusahaan, jabatan, lama bekerja, informasi kontak tempat kerja jika relevan | Dapat diubah. |
| Financial profile | Penghasilan bruto bulanan, sumber penghasilan, bukti penghasilan | Dapat diubah; bukti yang sesuai diperlukan. |
| Documents | KTP, selfie, selfie dengan KTP, bukti penghasilan | Dokumen identitas tidak dapat diubah langsung; pembaruan bukti penghasilan diakomodasi. |
| Other information | NPWP jika relevan/ada, kontak darurat jika digunakan | Detail kebutuhan field ditentukan pada Data Requirement Analysis; kontak darurat mengikuti ketentuan persetujuan. |

Dokumen dan data yang digunakan saat pengajuan harus dapat ditelusuri melalui snapshot atau referensi versi yang immutable. Verifikasi keaslian identitas bukan fungsi credit scoring. Mekanisme verifikasi yang memadai masih perlu dipastikan (OD-004).

### 4.2. Authentication and session

| ID | Business rule |
|---|---|
| BR-AUT-001 | Login menggunakan email atau nomor HP dan password. |
| BR-AUT-002 | OTP login dan registrasi di luar scope. |
| BR-AUT-003 | Biometric login tersedia jika perangkat mendukung dan pengguna telah mendaftarkan credential. |
| BR-AUT-004 | Satu akun hanya memiliki satu active session. |
| BR-AUT-005 | Login Device B ditolak jika session Device A masih aktif. |
| BR-AUT-006 | Device B dapat login setelah session A berakhir (misalnya logout). |
| BR-AUT-007 | Tidak ada session takeover atau force logout oleh login baru. |
| BR-AUT-008 | Biometric credential terikat pada perangkat; login biometric tidak melewati pengecekan active session. |
| BR-AUT-009 | Detail durasi session, recovery perangkat hilang, dan timeout tidak ditentukan dalam assessment. |

Session tetap harus memiliki mekanisme berakhir; durasi bukan parameter bisnis yang ditetapkan pada baseline ini. Tanpa OTP, kepemilikan kontak belum terverifikasi.

### 4.3. Loan product and policy versioning

| ID | Business rule |
|---|---|
| BR-CFG-001 | Satu produk pinjaman konsumtif. |
| BR-CFG-002 | Menggunakan versioned loan policy. |
| BR-CFG-003 | Hanya satu versi kebijakan berlaku untuk pengajuan baru pada satu waktu. |
| BR-CFG-004 | Admin dapat membuat/mengaktifkan versi baru. |
| BR-CFG-005 | Perubahan kebijakan tidak berlaku surut terhadap transaksi lama. |
| BR-CFG-006 | Ketentuan yang disepakati saat pengajuan berlaku sepanjang pinjaman, termasuk biaya pelunasan. |
| BR-CFG-007 | Maksimum nominal yang dikonfigurasi tidak melebihi Rp12 juta (REQ-006). |
| BR-CFG-008 | Maksimum tenor tidak melebihi 12 periode, masing-masing 30 hari (REQ-007). |
| BR-CFG-009 | Perubahan policy memiliki audit trail. |

#### Loan Policy Configuration

| Parameter | Unit / constraint | Default |
|---|---|---|
| MIN_LOAN_AMOUNT | IDR; positif, <= maksimum | TBD |
| MAX_LOAN_AMOUNT | IDR; <= Rp12.000.000 | TBD |
| MIN_TENOR | Periode; >= 1 | TBD |
| MAX_TENOR | Periode; <= 12 | TBD |
| INTEREST_RATE | Persentase flat per 30 hari | TBD |
| ADMIN_FEE | IDR tetap; dipotong saat pencairan | TBD |
| LATE_FEE | IDR tetap per cicilan; tunduk pada batas regulasi | TBD |
| MIN_CREDIT_SCORE | Mengikuti skala provider | TBD |
| SETTLEMENT_ADMIN_FEE | IDR tetap | TBD |
| SETTLEMENT_FEE_RATE | Persentase sisa pokok | TBD |

Metadata versioning: policy ID, version number, effective from/to, status, created by/at, activated by/at. Aktivasi versi baru dan penonaktifan versi lama harus atomik. Tarif dan biaya harus divalidasi terhadap regulatory limits; admin fee juga tidak boleh menghabiskan nominal pencairan. Tidak ada `APPLICATION_EXPIRY_DAYS`.

### 4.4. Loan application and approval

| ID | Business rule |
|---|---|
| BR-APP-001 | Maksimal satu pengajuan berjalan per Borrower. |
| BR-APP-002 | Pengajuan baru ditolak jika terdapat pinjaman belum lunas atau approved application yang belum selesai dicairkan. |
| BR-APP-003 | Credit scoring dilakukan setiap pengajuan. |
| BR-APP-004 | Menggunakan External Credit Scoring / Credit Information Service. |
| BR-APP-005 | Skor di bawah minimum policy menyebabkan automatic rejection. |
| BR-APP-006 | Pengajuan yang memenuhi eligibility rules diteruskan ke Approver. |
| BR-APP-007 | Keputusan akhir dilakukan manual sebelum pencairan. |
| BR-APP-008 | Approver hanya dapat approve atau reject. |
| BR-APP-009 | Approver tidak dapat mengubah nominal atau tenor. |
| BR-APP-010 | Pengajuan yang ditolak dapat diajukan kembali tanpa mandatory cooldown. |
| BR-APP-011 | Borrower dapat membatalkan pengajuan sebelum keputusan akhir. |
| BR-APP-012 | Cancellation berdasarkan status, bukan batas waktu. |
| BR-APP-013 | Tidak ada expiration pengajuan maupun expiration job. |
| BR-APP-014 | Pengajuan yang telah disubmit tidak dapat diedit. |
| BR-APP-015 | Kendala teknis external service tidak langsung dianggap penolakan bisnis. |
| BR-APP-016 | Riwayat pengajuan tidak ditimpa saat pengajuan ulang. |
| BR-APP-017 | Pengajuan menyimpan snapshot profil/dokumen, hasil scoring, dan policy terkait. |

#### Application state and permissions

| Status | Cancellation | Approver decision | Meaning |
|---|---|---|---|
| SUBMITTED | Yes | No | Pengajuan diterima. |
| SCORING_IN_PROGRESS | Yes | No | Pemeriksaan kredit berlangsung. |
| SCORING_FAILED | Yes | No | Kegagalan teknis, dapat diproses ulang. |
| PENDING_APPROVAL | Yes | Yes | Menunggu keputusan manual. |
| APPROVED | No | No | Disetujui; lanjut pencairan. |
| REJECTED | No | No | Ditolak sistem atau Approver. |
| CANCELLED | No | No | Dibatalkan Borrower. |

Tidak ada status EXPIRED. Pengajuan terminal REJECTED/CANCELLED memungkinkan pengajuan baru apabila seluruh syarat terpenuhi. Approval, cancellation, dan hasil scoring tidak boleh saling menimpa akibat race condition. Pengajuan pending tanpa batas waktu merupakan trade-off penyederhanaan.

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED
    SUBMITTED --> SCORING_IN_PROGRESS
    SCORING_IN_PROGRESS --> SCORING_FAILED
    SCORING_FAILED --> SCORING_IN_PROGRESS: Retry
    SCORING_IN_PROGRESS --> REJECTED: Eligibility failed
    SCORING_IN_PROGRESS --> PENDING_APPROVAL: Eligibility passed
    PENDING_APPROVAL --> APPROVED
    PENDING_APPROVAL --> REJECTED
    SUBMITTED --> CANCELLED
    SCORING_IN_PROGRESS --> CANCELLED
    SCORING_FAILED --> CANCELLED
    PENDING_APPROVAL --> CANCELLED
    APPROVED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
```

#### External Credit Scoring and eligibility

| Data | Usage |
|---|---|
| Credit score | Dibandingkan dengan minimum score pada loan policy. |
| Risk category | Informasi pendukung Approver, jika tersedia. |
| Existing monthly repayment | Dasar kalkulasi kemampuan membayar bersama cicilan baru. |
| Active LPBBTI provider count | Validasi jumlah penyelenggara setelah pinjaman baru. |
| Provider reference, status, timestamp | Traceability dan penanganan kegagalan. |

Loan Service menentukan eligibility berdasarkan data provider, pendapatan terverifikasi, dan policy. Provider tidak menentukan final approval. Skor yang lolos belum menjamin kelayakan. Hasil pemeriksaan disimpan per pengajuan di Oracle; tidak diasumsikan semua data tersedia dari satu provider. Data yang tidak tersedia tidak boleh dianggap nol. Integrasi masih konseptual, bukan kontrak API resmi.

### 4.5. Loan agreement

| ID | Business rule |
|---|---|
| BR-AGR-001 | Perjanjian dibuat untuk setiap pengajuan. |
| BR-AGR-002 | Borrower dapat membaca dan mengunduh perjanjian. |
| BR-AGR-003 | Perjanjian mencakup nominal, tenor, bunga, biaya, pencairan, jadwal cicilan, denda, pelunasan, hak/kewajiban dan pembatalan. |
| BR-AGR-004 | Persetujuan dilakukan secara digital; ketentuan disajikan sebelum submission. |
| BR-AGR-005 | Menggunakan External Electronic Signature Service dengan sertifikat elektronik untuk perjanjian yang diwajibkan. |
| BR-AGR-006 | Template perjanjian memiliki versioning. |
| BR-AGR-007 | Dokumen yang telah ditandatangani tidak ditimpa. |
| BR-AGR-008 | Bukti consent, waktu, referensi tanda tangan dan integritas dokumen disimpan. |

Registrasi juga mencakup persetujuan syarat layanan dan pemrosesan data. Risk statement disajikan sebelum pendanaan. Penandatanganan sebelum submission merupakan pendekatan desain; kontrak berlaku sesuai kondisi approval/pencairan dan ketentuan para pihak. Mekanisme verifikasi internal provider tidak dirancang di sini.

### 4.6. Bank account and disbursement

| ID | Business rule |
|---|---|
| BR-DSB-001 | Rekening tujuan pencairan diisi saat pengajuan. |
| BR-DSB-002 | Bank bebas selama didukung provider. |
| BR-DSB-003 | Nama pemilik rekening harus sesuai nama Borrower pada KTP. |
| BR-DSB-004 | Validasi kepemilikan melalui external bank account inquiry. |
| BR-DSB-005 | Rekening pencairan tidak dapat diubah setelah submission. |
| BR-DSB-006 | Jika masih dapat dibatalkan, perubahan rekening dilakukan dengan cancel dan pengajuan baru. |
| BR-DSB-007 | Pencairan setelah final approval dan perjanjian terpenuhi. |
| BR-DSB-008 | Biaya administrasi dipotong pada pencairan. |
| BR-DSB-009 | Pinjaman aktif dan jadwal cicilan dibentuk setelah pencairan berhasil. |
| BR-DSB-010 | Kegagalan pencairan bukan rejection pengajuan. |

Rekening pencairan berbeda dari sumber pembayaran cicilan. Pembayaran cicilan melalui VA terpusat dan tidak diwajibkan menggunakan rekening pencairan. Data rekening dapat disimpan sebagai snapshot pengajuan tanpa fitur daftar rekening tersimpan. Retry pencairan tidak boleh menghasilkan transfer duplikat; status transaksi sebelumnya harus direkonsiliasi.

### 4.7. Interest and fees

| ID | Business rule |
|---|---|
| BR-INT-001 | Fixed flat interest. |
| BR-INT-002 | Bunga ditetapkan per periode 30 hari. |
| BR-INT-003 | Bunga reguler dihitung dari pokok awal. |
| BR-INT-004 | Suku bunga dapat diatur Admin. |
| BR-INT-005 | Biaya administrasi menggunakan nominal tetap. |
| BR-INT-006 | Biaya administrasi dapat diatur Admin. |
| BR-INT-007 | Tarif dan biaya mengikuti policy yang disepakati. |
| BR-INT-008 | Seluruh bunga dan biaya ditampilkan sebelum persetujuan. |

```text
P = original principal; n = number of periods; r = interest rate per period (decimal)
Periodic interest = P * r
Periodic principal = P / n
Periodic installment = (P / n) + (P * r)
Net disbursement = P - administration fee
```

Contoh ilustratif: Rp12 juta, 12 periode, bunga 1% per periode, admin fee Rp100.000 menghasilkan dana diterima Rp11.900.000, cicilan Rp1.120.000, total cicilan Rp13.440.000. Bukan default atau hasil validasi kepatuhan. Pembulatan rupiah harus konsisten dan selisih pokok diselesaikan pada cicilan terakhir.

### 4.8. Installment and payment

| ID | Business rule |
|---|---|
| BR-PAY-001 | Cicilan dibentuk setelah pencairan berhasil. |
| BR-PAY-002 | Periode cicilan 30 hari kalender. |
| BR-PAY-003 | Jatuh tempo pertama 30 hari setelah pencairan. |
| BR-PAY-004 | Tenor maksimal 12 periode atau 360 hari. |
| BR-PAY-005 | Menggunakan satu Payment Gateway. |
| BR-PAY-006 | Pembayaran menggunakan Virtual Account. |
| BR-PAY-007 | Pembayaran wajib satu cicilan penuh termasuk denda yang berlaku. |
| BR-PAY-008 | Tidak menerima pembayaran sebagian. |
| BR-PAY-009 | Tidak membayar beberapa cicilan dalam satu transaksi, kecuali pelunasan dipercepat. |
| BR-PAY-010 | Cicilan tertua yang belum lunas dibayar terlebih dahulu. |
| BR-PAY-011 | Pembayaran sebelum jatuh tempo diperbolehkan. |
| BR-PAY-012 | Pembayaran awal/terlambat tidak menggeser due date berikutnya. |
| BR-PAY-013 | Status pembayaran diperbarui setelah konfirmasi provider yang valid. |
| BR-PAY-014 | Pinjaman lunas setelah seluruh kewajiban selesai. |

`DueDate(n) = DisbursementDate + 30 * n calendar days`. Gunakan tanggal dan cutoff WIB. UI menjelaskan tenor sebagai periode 30 hari, bukan tanggal bulanan tetap. Usulan satu invoice aktif per pinjaman dicatat sebagai OD-006; expiry invoice berbeda dari application expiry.

### 4.9. Late payment

| ID | Business rule |
|---|---|
| BR-LTE-001 | Cicilan melewati due date menjadi overdue. |
| BR-LTE-002 | Denda berupa nominal tetap. |
| BR-LTE-003 | Denda sekali per cicilan terlambat, bukan akumulasi harian. |
| BR-LTE-004 | Nominal dapat diatur Admin. |
| BR-LTE-005 | Keterlambatan mulai pukul 00.00 WIB sehari setelah due date. |
| BR-LTE-006 | Cicilan yang telah dibayar tepat waktu tidak dikenakan denda baru. |
| BR-LTE-007 | Denda mengikuti policy awal, tunduk pada batas regulasi. |

Denda tetap tidak boleh langsung dibebankan melebihi batas harian yang berlaku pada hari pertama keterlambatan. Algoritma validasi/capping final perlu ditentukan (OD-005). Scheduler tidak boleh membebankan denda yang sama dua kali; waktu pembayaran aktual dari provider digunakan untuk rekonsiliasi callback terlambat.

### 4.10. Early settlement

| ID | Business rule |
|---|---|
| BR-EST-001 | Pelunasan dipercepat dapat dilakukan setelah pencairan berhasil. |
| BR-EST-002 | Tidak ada minimum jumlah cicilan yang harus dibayar. |
| BR-EST-003 | Tidak boleh terdapat tunggakan saat pelunasan. |
| BR-EST-004 | Tunggakan diselesaikan terlebih dahulu secara reguler. |
| BR-EST-005 | Seluruh sisa pokok harus dibayar. |
| BR-EST-006 | Bunga periode mendatang tidak ditagihkan. |
| BR-EST-007 | Bunga berjalan yang belum dibayar diperhitungkan; prorata harian merupakan metode yang direkomendasikan, bukan ketentuan OJK yang seragam (OD-001). |
| BR-EST-008 | Biaya administrasi pelunasan berupa nominal tetap. |
| BR-EST-009 | Biaya pelunasan berupa persentase dari sisa pokok. |
| BR-EST-010 | Kedua biaya dapat diatur Admin. |
| BR-EST-011 | Biaya mengikuti policy awal pinjaman. |
| BR-EST-012 | Tidak memerlukan manual approval. |
| BR-EST-013 | Menggunakan Payment Gateway yang sama. |
| BR-EST-014 | Tidak ada pelunasan sebagian. |
| BR-EST-015 | Jadwal cicilan awal tetap disimpan; bunga yang dihapus tercatat. |

```text
Settlement amount = outstanding principal + unpaid accrued interest
                    + settlement admin fee
                    + outstanding principal * settlement fee rate
Proposed daily interest = original principal * periodic interest rate / 30
```

Bunga yang telah dibayar di muka tidak boleh ditagihkan ulang. Perlakuan kelebihan bunga yang telah dibayar untuk periode mendatang perlu didefinisikan pada desain kalkulasi. Usulan quote berlaku hingga akhir hari WIB; invoice/quote yang expired tidak berkaitan dengan expiration pengajuan. Setelah settlement terkonfirmasi, installment tersisa ditutup sebagai SETTLED dan loan menjadi PAID_OFF. Contoh angka tidak ditetapkan sebagai tarif aktual.

### 4.11. Notification policy

| ID | Event | Trigger |
|---|---|---|
| BR-NTF-001 | LOAN_APPROVED | Pengajuan disetujui. |
| BR-NTF-002 | LOAN_REJECTED | Automatic/manual rejection. |
| BR-NTF-003 | DISBURSEMENT_SUCCESS | Dana berhasil dicairkan. |
| BR-NTF-004 | PAYMENT_REMINDER | Jadwal pengingat jatuh tempo terpenuhi. |
| BR-NTF-005 | PAYMENT_SUCCESS | Pembayaran terkonfirmasi. |
| BR-NTF-006 | PAYMENT_OVERDUE | Cicilan menjadi terlambat. |
| BR-NTF-007 | LOAN_PAID_OFF | Pelunasan reguler atau dipercepat berhasil. |
| BR-NTF-008 | Channels | Mendukung email, SMS, push; approval wajib email dan SMS. |
| BR-NTF-009 | Reminder count | Jumlah pengingat dapat diatur Admin. |
| BR-NTF-010 | Reminder schedule | Hari sebelum due date dan waktu kirim dapat diatur. |
| BR-NTF-011 | Unpaid only | Tidak mengirim reminder jika cicilan sudah selesai. |
| BR-NTF-012 | Latest schedule | Reminder mengikuti konfigurasi terbaru, bukan versi kontrak pinjaman. |
| BR-NTF-013 | Independent delivery | Kegagalan notifikasi tidak membatalkan transaksi bisnis. |
| BR-NTF-014 | Delivery history | Riwayat pengiriman per channel dan retry. |

#### Payment reminder configuration (agreed)

Satu record untuk setiap jadwal aktif; jumlah reminder berasal dari jumlah record aktif, bukan kolom `REMINDER_COUNT`.

| Reminder ID (example) | Days before due | Send time (WIB) | Status |
|---|---:|---|---|
| RMD-001 | 7 | 09:00 | ACTIVE |
| RMD-002 | 3 | 09:00 | ACTIVE |
| RMD-003 | 1 | 09:00 | ACTIVE |
| RMD-004 | 0 | 09:00 | ACTIVE |

Jadwal di atas contoh, bukan default yang wajib. Scheduler sederhana memproses reminder dan overdue; tidak ada expiration scheduler untuk pengajuan. Gunakan idempotency berdasarkan installment, occurrence reminder, dan channel. Perubahan konfigurasi tidak boleh menghasilkan reminder duplikat tanpa sengaja.

#### Proposed channel mapping (OD-003)

| Event | Email | SMS | Push |
|---|---|---|---|
| LOAN_APPROVED | Yes | Yes | Yes |
| LOAN_REJECTED | Yes | Yes | Yes |
| DISBURSEMENT_SUCCESS | Yes | Yes | Yes |
| PAYMENT_REMINDER | No | Yes | Yes |
| PAYMENT_SUCCESS | Yes | No | Yes |
| PAYMENT_OVERDUE | Yes | Yes | Yes |
| LOAN_PAID_OFF | Yes | Yes | Yes |

Pengaturan channel per event oleh Admin merupakan usulan, belum keputusan final. Alasan penolakan ditampilkan melalui aplikasi; notifikasi tidak perlu memuat data kredit sensitif. Tidak ada event application expired.

## 5. Regulatory requirements and reference mapping

Regulasi diterapkan sebagai referensi untuk borrower pinjaman konsumtif dengan asumsi LPBBTI. Jenis izin PT XYZ, kontrak provider, implementasi kepatuhan lengkap, dan perubahan regulasi setelah baseline perlu dikonfirmasi sebelum production. Persyaratan di bawah tidak dimaksudkan sebagai legal opinion.

| ID | Regulatory reference / design constraint | Implementation mapping |
|---|---|---|
| REG-001 | Borrower individu WNI | Identitas. |
| REG-002 | Domisili Indonesia | Data alamat. |
| REG-003 | Usia minimal 18 tahun atau sudah menikah | Tanggal lahir dan status pernikahan. KTP saja tidak cukup. |
| REG-004 | Penghasilan bruto rata-rata minimal Rp3 juta per bulan | Validasi penghasilan. |
| REG-005 | Bukti penghasilan yang valid | Slip gaji, mutasi rekening atau bukti yang sesuai. |
| REG-006 | Kebenaran bukti penghasilan dipastikan | Verifikasi dokumen; detail OD-004. |
| REG-007 | Gawai milik sendiri | Pernyataan dan verifikasi yang memadai; single session saja tidak membuktikan kepemilikan. |
| REG-008 | Maksimum tiga penyelenggara LPBBTI | Informasi kredit eksternal, termasuk PT XYZ setelah pendanaan. |
| REG-009 | Rasio kemampuan membayar maksimum 30% sejak 2026 untuk konsumtif | Total kewajiban pokok/manfaat ekonomi kepada seluruh kreditur terhadap pendapatan. |
| REG-010 | Penilaian risiko dan kemampuan membayar | Credit assessment. |
| REG-011 | Verifikasi identitas dan kebenaran dokumen sesuai ketentuan | Pemeriksaan identitas; credit scoring bukan pengganti KYC. |
| REG-012 | Informasi risiko layanan pendanaan | Risk disclosure. |
| REG-013 | Pemahaman risiko dan ketentuan pendanaan | Risk statement dan agreement confirmation. |
| REG-014 | Tanda tangan elektronik dengan sertifikat untuk perjanjian yang dicakup Pasal 154 POJK 40/2024 | Integrasi penyedia tanda tangan elektronik. |
| REG-015 | Informasi alasan ketidaklayakan calon penerima dana | Rejection reason. |
| REG-016 | Informasi terkait transaksi penyaluran dan penerimaan pendanaan | Notifikasi dan detail transaksi; cakupan rinci perlu validasi kepatuhan. |
| REG-017 | Pelindungan data pribadi termasuk penggunaan data scoring | Pembatasan akses dan penggunaan data. |
| REG-018 | Batas manfaat ekonomi pendanaan | Validasi bunga dan biaya yang termasuk cakupan. |
| REG-019 | Batas denda keterlambatan | Validasi fixed late fee. |
| REG-020 | Akumulasi manfaat ekonomi dan denda maksimal 100% pokok pendanaan | Validasi total biaya. |

### 5.1. Regulatory financial limits

Referensi: SEOJK 19/SEOJK.06/2025, Romawi XIII, XIV, dan XV.

| Parameter | Reference value |
|---|---|
| Minimum age | 18 tahun atau sudah menikah |
| Minimum gross monthly income | Rp3.000.000 |
| Maximum repayment ratio | 30% sejak 2026 (konsumtif) |
| Maximum LPBBTI providers | 3 |
| Economic benefit cap, tenor <= 6 bulan | 0,3% per hari kalender |
| Economic benefit cap, tenor > 6 bulan | 0,2% per hari kalender |
| Late fee cap, tenor <= 6 bulan | 0,3% per hari kalender |
| Late fee cap, tenor > 6 bulan | 0,2% per hari kalender |
| Aggregate economic benefit and late fee cap | 100% nilai pendanaan |

Manfaat ekonomi meliputi bunga dan biaya yang tercakup regulasi, bukan hanya interest rate. Perhitungan menggunakan basis yang ditentukan OJK; klasifikasi biaya pelunasan dan capping denda wajib diperiksa. Nilai regulasi adalah referensi kontrol, bukan nilai default yang bebas diubah Admin. Validasi terhadap perubahan regulasi perlu dilakukan sebelum production.

### 5.2. Official references

- [POJK 40 Tahun 2024 — LPBBTI](https://ojk.go.id/id/regulasi/Pages/POJK-40-Tahun-2024-Layanan-Pendanaan-Bersama-Berbasis-Teknologi-Informasi.aspx), termasuk Pasal 143 dan 154 (perjanjian dan tanda tangan), Pasal 153 (jalur dana), serta ketentuan manfaat ekonomi.
- [SEOJK 19/SEOJK.06/2025 — Penyelenggaraan LPBBTI](https://ojk.go.id/id/regulasi/Pages/SEOJK-19-SEOJK06-2025-Penyelenggaraan-LPBBTI.aspx), terutama Romawi IX, XI, XIII–XV dan ketentuan peralihan.
- [POJK 8 Tahun 2026 — Pelaporan dan Permintaan Data Transaksi Pendanaan](https://ojk.go.id/id/regulasi/Pages/POJK-8-Tahun-2026-Pelaporan-dan-Permintaan-Data-Transaksi-Pendanaan-oleh-Penyelenggara-LPBBTI.aspx), dicatat sebagai dependensi kepatuhan di luar desain rinci.
- UU Nomor 4 Tahun 2023 tentang Pengembangan dan Penguatan Sektor Keuangan merupakan landasan regulasi sektor terkait.

## 6. Technical requirements

### 6.1. Technology stack

| Technology | Responsibility | Decision status |
|---|---|---|
| Microservices | Backend domain separation dengan jumlah service terbatas | Agreed |
| Oracle Database | Primary source of truth untuk data akun, konfigurasi, transaksi finansial, audit bisnis, outbox dan metadata dokumen | Agreed |
| MongoDB | Database dokumen untuk kebutuhan non-finansial yang akan ditentukan pada Data Requirement Analysis | Technology selected; ownership TBD |
| Redis | Token, active session dan revocation/validasi session | Agreed |
| Amazon S3 / S3-compatible object storage | File KTP, selfie, selfie dengan KTP, bukti penghasilan, template dan perjanjian elektronik | S3 selected; provider/deployment TBD |
| RabbitMQ | Asynchronous notification processing | Agreed |
| Transactional Outbox | Reliable publish event setelah commit data bisnis | Agreed |
| Grafana Loki | Centralized technical log storage/query | Baseline recommendation |
| Grafana | Visualisasi dan monitoring log | Agreed |
| REST API | Synchronous communication | Agreed |
| External notification providers | Email, SMS, mobile push (FCM/APNs) | Conceptual integration |

MongoDB ditambahkan atas keputusan terbaru. Belum ada pemetaan collection yang disepakati. Kandidat penggunaan yang dapat dievaluasi adalah notification read model atau operational notification document; tidak otomatis menggantikan Oracle untuk transaksi, audit, atau Loki untuk technical logging. Hindari menyimpan source of truth ganda. S3 adalah object storage, bukan database relasional; Oracle menyimpan object key, metadata, versi/integritas dokumen, serta relasi bisnis. Bucket privat, akses terotorisasi dan enkripsi diperlukan; pemilihan AWS atau implementasi kompatibel S3 belum final.

### 6.2. Technical design rules

| ID | Technical requirement |
|---|---|
| TR-001 | Microservices dengan boundary domain dan data ownership jelas; jumlah service belum ditentukan. |
| TR-002 | Oracle menjadi primary source of truth data bisnis dan keuangan. |
| TR-003 | Redis menangani token/session dan single active session. |
| TR-004 | RabbitMQ digunakan untuk notification processing. |
| TR-005 | Transactional Outbox menjaga event tetap tersedia ketika broker gagal. |
| TR-006 | REST API untuk komunikasi synchronous antarservice. |
| TR-007 | Technical logs terpusat; Grafana untuk visualisasi dan Loki sebagai rekomendasi backend log. |
| TR-008 | Audit bisnis dan status history yang kritis disimpan di Oracle. |
| TR-009 | File sensitif disimpan di private S3; metadata dan referensi di Oracle. |
| TR-010 | Password menggunakan secure password hashing. |
| TR-011 | Backend tidak menyimpan fingerprint/face biometric mentah. |
| TR-012 | Backend menegakkan business rules dan authorization akses data milik pengguna. |
| TR-013 | Pembentukan/pelepasan active session atomik; JWT tidak cukup tanpa pengecekan status session. |
| TR-014 | Validasi dan pembentukan pengajuan menggunakan concurrency control. |
| TR-015 | Transisi status, khususnya approval/cancel, bersifat atomik. |
| TR-016 | Callback payment/disbursement terverifikasi dan idempotent; nominal dan referensi dicocokkan. |
| TR-017 | Notification retry, acknowledgement dan deduplication per event/channel. |
| TR-018 | Password, token, NIK lengkap, dokumen, dan data kredit sensitif tidak dicatat sembarangan dalam technical log. |
| TR-019 | Scheduler sederhana menangani reminder dan overdue; bukan application expiry. |
| TR-020 | MongoDB masuk dalam stack; domain, collection dan ownership ditentukan pada desain data (OD-007). |
| TR-021 | Komunikasi melalui HTTPS; akses file S3 privat melalui otorisasi atau signed URL terbatas. |

Usulan pemisahan schema Oracle per service akan diputuskan setelah data modeling. Tidak perlu menetapkan bahasa, framework, Kubernetes, atau jumlah service saat ini.

### 6.3. External integrations

| Integration | Purpose |
|---|---|
| External Credit Scoring / Credit Information | Skor, risiko dan informasi kewajiban kredit; dapat melibatkan lebih dari satu sumber berwenang. |
| External Banking | Account inquiry, validasi rekening dan pencairan. |
| Payment Gateway | Closed-amount VA, status dan callback pembayaran. |
| Electronic Signature | Penandatanganan perjanjian dan referensi sertifikat. |
| Email / SMS Provider | Pengiriman notifikasi. |
| Push Notification Provider | Android/iOS push notifications. |

Provider diperlakukan sebagai black box. Desain mencakup kontrak konseptual, status, referensi, kegagalan dan integritas transaksi; bukan algoritma atau sistem internal provider.

## 7. Business process overview

```mermaid
flowchart TD
    A[Registration and login] --> B{Basic eligibility and no open loan/application?}
    B -->|No| X[Show reason]
    B -->|Yes| C[Input loan amount and tenor]
    C --> D[Simulation and bank account validation]
    D --> E[Risk statement and digital agreement]
    E --> F[Submit application]
    F --> G[External credit assessment]
    G --> H{Score and eligibility passed?}
    H -->|No| I[Auto rejection]
    H -->|Yes| J[Pending manual approval]
    J -->|Reject| I
    J -->|Cancel| K[Cancelled]
    J -->|Approve| L[Approved]
    L --> M[Disbursement]
    M -->|Success| N[Active loan and installment schedule]
    N --> O{Payment type}
    O -->|Regular| P[Pay oldest installment]
    P --> Q{All obligations paid?}
    Q -->|No| N
    Q -->|Yes| R[Paid off]
    O -->|Early settlement| S{Overdue exists?}
    S -->|Yes| P
    S -->|No| T[Calculate and pay settlement]
    T --> R
```

Diagram ini adalah ringkasan business flow. State SCORING_FAILED, pembatalan selama scoring, retry/reconciliation pencairan, notifikasi, dan exception payment dijelaskan pada rules terkait dan diperinci dalam API design.

## 8. Scope limitations

| ID | Area | Out of scope / limitation |
|---|---|---|
| SL-001 | Customer application | Customer web; hanya Android dan iOS. |
| SL-002 | Back Office | Detail screen flow/behavior dan UI internal; role, data dan API tetap dicakup. |
| SL-003 | Internal users | Provisioning/registrasi Admin dan Approver. |
| SL-004 | Authentication | OTP login/registrasi, detail token/session lifetime, lost-device recovery. |
| SL-005 | Identity | Face matching, liveness detection, detail integrasi Dukcapil dan perubahan identitas khusus. |
| SL-006 | Application | Expiration pengajuan, expiry job, cooldown pengajuan ulang. |
| SL-007 | Product | Multiple loan products, multiple active loans. |
| SL-008 | Credit scoring | Algoritma/engine credit scoring internal. |
| SL-009 | Payment | Pembangunan payment gateway/banking internal; partial payment. |
| SL-010 | Loan management | Restructuring, refinancing, partial settlement. |
| SL-011 | Collection | Debt collection system. |
| SL-012 | Security | Detail desain API rate limiting. |
| SL-013 | Infrastructure | Kafka, detail deployment, provisioning dan sizing infrastruktur. RabbitMQ tetap in scope. |
| SL-014 | Regulatory operations | Aplikasi Lender, detail escrow, regulatory reporting, KYC/AML dan kepatuhan operasional lengkap. |
| SL-015 | Implementation | Tidak membangun aplikasi berjalan atau source code production; fokus pada empat deliverable desain. |

Validasi penghasilan minimum dan repayment capacity **termasuk** desain karena keputusan terbaru mengikuti referensi regulasi. Ini menggantikan batasan lama yang mengecualikan minimum income validation. Pengecualian detail KYC/AML bukan izin mengabaikan kewajiban regulasi di production. Scheduler reminder dan overdue tetap diperlukan walaupun expiry pengajuan dihapus.

## 9. Open decisions and assumptions

| ID | Decision / limitation | Proposed direction |
|---|---|---|
| OD-001 | Metode bunga berjalan pelunasan belum dikonfirmasi final | Prorata harian dari bunga flat per 30 hari; bukan satu metode wajib di Indonesia. |
| OD-002 | Nilai default nominal, tenor minimum, bunga, fee, denda dan skor | Ditentukan kemudian; skala skor mengikuti provider. |
| OD-003 | Mapping channel selain approval serta pengelolaan channel oleh Admin | Gunakan mapping usulan pada §4.11 atau fixed mapping untuk penyederhanaan. |
| OD-004 | Provider dan metode verifikasi identitas/penghasilan, kepemilikan perangkat dan rekening | Approver dapat meninjau dokumen; metode verifikasi yang sah dan sumber data belum dipilih. |
| OD-005 | Validasi cap regulasi denda, bunga, biaya pelunasan dan perlakuan bunga dibayar di muka | Detail calculation dan policy validation pada design berikutnya. |
| OD-006 | Satu invoice aktif per loan, masa berlaku quote/VA, pembayaran terlambat terhadap callback | Usulan satu invoice aktif; quote settlement berlaku hingga akhir hari WIB; perlu kontrak gateway. |
| OD-007 | Tanggung jawab MongoDB | Evaluasi notification document/read model; jangan menduplikasi source of truth Oracle. |
| OD-008 | Jenis izin PT XYZ, sumber dana, escrow dan kontrak provider | LPBBTI sebagai regulatory reference, bukan klaim model izin final. |
| OD-009 | Permanent disbursement failure dan rekonsiliasi | Definisikan terminal resolution agar Borrower tidak terkunci tanpa batas. |
| OD-010 | S3 deployment | AWS S3 atau S3-compatible; region, akses, retention, dan deployment belum dipilih. |
| OD-011 | Detail session expiration dan lost-device recovery | Di luar scope rinci; session tidak boleh permanen. |
| OD-012 | Boundary microservice, Oracle schema, Mongo collections | Diputuskan setelah logical data modeling. |

## 10. Next deliverables

1. Data Requirement Analysis: master, configuration, transactional, historical, temporary, dan supporting data.
2. Logical Data Model dan Data Ownership.
3. Microservices Decomposition dan High Level Architecture.
4. Physical ERD / Data Dictionary (Oracle), MongoDB collection design, Redis key model, S3 object mapping.
5. API Detail Design dan integration contracts.
6. Screen Flow dan Screen Behavior untuk mobile Borrower.
7. Requirement Traceability Matrix dan final consistency review.

## 11. Revision notes

- Mengonsolidasikan keputusan pembahasan sebelumnya dengan ID baseline yang dipertahankan.
- Menghapus application expiration, status EXPIRED, dan job terkait; tidak menambahkan cooldown atau API rate limiting.
- Mempertahankan single active session tanpa takeover, versioned policy, tujuh notification event dan configurable reminder.
- Memasukkan MongoDB dan S3 berdasarkan keputusan terbaru; fungsi MongoDB belum dipastikan.
- Memisahkan requirement assessment, kebijakan bisnis, rujukan regulasi, keputusan teknis dan usulan terbuka.
