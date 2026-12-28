# PT XYZ · Kamus data dan contoh transaksi

[Beranda proyek](README.md) · [ERD](Data-Model.drawio) · [Arsitektur](Architecture.drawio) · [Spesifikasi API](API-Specifications.docx)

**OracleDB menyimpan data master, konfigurasi, transaksi, dan riwayat bisnis. MongoDB menyimpan log teknis.** Jika nasabah bertanya apakah cicilannya sudah dibayar, petugas memeriksa transaksi dan alokasi di OracleDB. Jika tim teknis ingin tahu mengapa konfirmasi pembayaran lambat, mereka menelusuri log di MongoDB.

[Peta penyimpanan](#peta-penyimpanan) · [Contoh pinjaman](#contoh-pinjaman) · [Kamus OracleDB](#kamus-oracledb) · [Log MongoDB](#log-mongodb) · [Redis dan S3](#redis-dan-s3) · [Event RabbitMQ](#event-rabbitmq) · [Data di layar](#data-di-layar)

## Peta penyimpanan

| Komponen | Bentuk data | Pengelola dan kegunaan |
| --- | --- | --- |
| **OracleDB** | 28 tabel relasional dalam tiga skema pada satu instans | Identity, Lending, dan Notification mengelola data bisnis masing-masing. Status transaksi dan riwayat di sini menjadi acuan aplikasi. |
| **MongoDB** | Satu koleksi `technical_logs`, satu dokumen per kejadian teknis | Log Collector mengumpulkan log API Gateway dan layanan secara asinkron dari `stdout` untuk penelusuran masalah. |
| **Redis** | Dua pola kunci dengan masa berlaku (TTL) | Identity menyimpan sesi aktif dan tantangan (*challenge*) sekali pakai untuk autentikasi biometrik. |
| **Amazon S3** | Berkas privat, satu objek untuk setiap versi berkas | Lending menyimpan foto dan dokumen. OracleDB menyimpan metadata, versi, serta lokasi objek. |
| **RabbitMQ** | Pesan berisi event bisnis | Lending menerbitkan event setelah transaksi berhasil. Notification menerima pesan dan menyimpan hasil pengiriman di OracleDB. |

**Cara memilih sumber data**

| Pertanyaan | Data yang diperiksa |
| --- | --- |
| Siapa yang menyetujui pengajuan dan kapan? | OracleDB · `ORDER_EVENT_HISTORY`, khususnya `CREATED_BY` dan `CREATED_AT` pada event persetujuan. |
| Berapa penghasilan yang dilihat Approver saat menilai pengajuan lama? | OracleDB · `APPLICATION_BORROWER_SNAPSHOT`. Profil saat ini dapat berubah setelah pengajuan dikirim. |
| Slip gaji versi mana yang dipakai saat pengajuan? | OracleDB · `APPLICATION_DOCUMENT` → `DOCUMENT.OBJECT_KEY` → berkas di S3. |
| Apakah SMS sudah terkirim? | OracleDB · `NOTIFICATION_DELIVERY` untuk kanal `SMS`. Durasi panggilan ke penyedia dapat ditelusuri di MongoDB. |
| Apakah akun masih memiliki sesi aktif? | Redis · `auth:active-session:{userId}`. Status akun permanen ada di `USER_ACCOUNT`. |

## Contoh pinjaman

Rina Putri adalah peminjam fiktif. Contoh mengikuti jalur pengajuan yang disetujui dan berhasil dicairkan pada 5 Desember 2026. ID utama dan nominal mengikuti contoh API. Nilai pelengkap, waktu proses, dan kode yang tidak ditetapkan dalam kontrak hanya ilustrasi. Identitas sensitif ditampilkan sebagai penanda atau disamarkan.

| Tahap | Perubahan data | Hasil |
| --- | --- | --- |
| 1. Registrasi | Identity membuat `USR-00042`. Lending melengkapi profil `B00042`, alamat, pekerjaan, dokumen, dan persetujuan. | Akun berubah dari `PENDING_REGISTRATION` menjadi `ACTIVE` setelah kelengkapan dikonfirmasi. |
| 2. Persiapan | Lending membuat `ORD-000123` dengan kebijakan `POL-003`, memverifikasi rekening `VER-01`, dan mencatat perjanjian `AGR-01`. | `IS_SUBMITTED = 0`. Status bisnis dan waktu submit masih kosong. |
| 3. Pengiriman | Lending memeriksa ulang pengajuan aktif, menyimpan snapshot dan versi dokumen, lalu mencatat riwayat dalam satu transaksi. | Order yang sama menjadi `SUBMITTED` dengan `IS_SUBMITTED = 1`. |
| 4. Keputusan | Setelah penilaian lolos, Approver menyetujui pengajuan. Lending menyimpan keputusan, riwayat, dan event `EVT-451`. | `APPROVED` memicu email dan SMS. Jadwal cicilan belum terbentuk. |
| 5. Pencairan | Bank mengonfirmasi `DIS-01` berhasil. Lending membuat `LN-001` dan enam baris `INSTALLMENT`. | Pokok Rp6.000.000 dikurangi biaya admin Rp100.000 menghasilkan dana bersih **Rp5.900.000**. |
| 6. Pembayaran | Rina membayar tagihan `INV-001` untuk cicilan `INS-01`. Penyedia mengonfirmasi transaksi `PG-001`. | Lending mencatat `PAY-01` satu kali, mengalokasikan pembayaran, dan memperbarui status tagihan serta cicilan. |

### Mengapa cicilan Rp1.060.000 hanya mengurangi pokok Rp1.000.000?

Kebijakan contoh menetapkan bunga flat 1% dari pokok awal per 30 hari. Pokok dibagi rata selama enam periode. Pembayaran pertama pada 4 Januari 2027 tercatat sebagai satu transaksi dengan dua baris alokasi.

| PAYMENT_ID | INSTALLMENT_ID | ALLOCATION_TYPE | ALLOCATED_AMOUNT |
| --- | --- | --- | ---: |
| PAY-01 | INS-01 | PRINCIPAL | 1000000 |
| PAY-01 | INS-01 | INTEREST | 60000 |

- Total yang diterima penyedia = Rp1.000.000 + Rp60.000 = **Rp1.060.000**.
- Sisa pokok = Rp6.000.000 − Rp1.000.000 = **Rp5.000.000**.
- Lima cicilan sesuai jadwal awal masih berjumlah **Rp5.300.000**, termasuk bunga untuk lima periode. Nilai pelunasan dipercepat dihitung terpisah sesuai kebijakan.

| Cicilan | Jatuh tempo (WIB) | Pokok | Bunga | Status setelah pembayaran pertama |
| --- | --- | ---: | ---: | --- |
| INS-01 | 4 Januari 2027 | Rp1.000.000 | Rp60.000 | PAID |
| INS-02 | 3 Februari 2027 | Rp1.000.000 | Rp60.000 | UNPAID |
| INS-03 | 5 Maret 2027 | Rp1.000.000 | Rp60.000 | UNPAID |
| INS-04 | 4 April 2027 | Rp1.000.000 | Rp60.000 | UNPAID |
| INS-05 | 4 Mei 2027 | Rp1.000.000 | Rp60.000 | UNPAID |
| INS-06 | 3 Juni 2027 | Rp1.000.000 | Rp60.000 | UNPAID |

### Bagaimana jika proses terhenti?

| Kondisi alternatif | Catatan bisnis yang menjadi acuan |
| --- | --- |
| Pengajuan dibatalkan atau ditolak | `LOAN_APPLICATION` dan `ORDER_EVENT_HISTORY` mencatat `CANCELLED` atau `REJECTED`. Tidak ada pinjaman yang dibentuk. |
| Bank belum memastikan hasil transfer | Keputusan tetap `APPROVED`. `DISBURSEMENT` berstatus `RECONCILING`. Sistem memeriksa referensi awal dan menahan pengajuan baru. |
| Bank mengonfirmasi gagal final | `FAILED_FINAL` tercatat pada pencairan beserta alasannya di riwayat. Tidak ada cicilan. Pengajuan baru diperbolehkan jika tidak ada kewajiban lain. |
| Penyedia mengirim konfirmasi pembayaran yang sama dua kali | Dua permintaan dapat muncul di log. Referensi `PG-001` yang sama hanya menghasilkan satu transaksi sah dan satu rangkaian alokasi. |
| Semua kewajiban telah dibayar | `LOAN.LOAN_STATUS` menjadi `PAID_OFF` dan waktu pelunasan dicatat. Jadwal serta riwayat pembayaran tetap tersedia. |

## Kamus OracleDB

Setiap baris ringkasan menjelaskan arti satu tabel. Buka rincian di bawah tiap kelompok untuk melihat nama kolom, kunci, bentuk nilai, dan contoh data. Pengelompokan mengikuti fungsi bisnis di ERD. Pemetaan tabel ke layanan mengikuti tanggung jawab pada arsitektur dan API.

- **PK** adalah kunci utama. Jika beberapa kolom dalam tabel diberi tanda PK, kombinasinya membentuk satu kunci.
- **FK** merujuk ke data lain. **UK** menandai nilai unik. **opt** menandai relasi opsional di ERD. Referensi antar skema perlu dibedakan dari hak akses langsung ke tabel layanan lain.
- **Bentuk nilai** menjelaskan tipe logis. Panjang kolom, tipe fisik Oracle, dan seluruh aturan wajib isi masih perlu ditentukan dalam desain fisik. Tanda **—** berarti ERD tidak memberi penanda kunci.
- Nominal memakai rupiah bulat. Nilai persen `1` berarti 1%. Nomor identitas, rekening, dan telepon diperlakukan sebagai teks agar angka nol di depan tetap terjaga. Waktu dengan akhiran `Z` menggunakan UTC. Jatuh tempo dan batas hari pembayaran mengikuti WIB.

### Kolom audit bersama

Rincian setiap tabel menyebutkan kolom audit yang berlaku. Arti dan bentuk nilainya dirangkum satu kali di sini. Nilai berikut mengilustrasikan pencatatan satu order.

| Kolom | Bentuk nilai | Contoh | Arti |
| --- | --- | --- | --- |
| `CREATED_AT` | Waktu | `2026-12-05T03:00:00Z` | Waktu pembuatan baris. |
| `CREATED_BY` | ID aktor | `USR-00042` | Pengguna atau proses pembuat baris. |
| `UPDATED_AT` | Waktu | `2026-12-05T04:00:00Z` | Waktu perubahan terakhir. |
| `UPDATED_BY` | ID aktor | `USR-APP-01` | Pengguna atau proses yang melakukan perubahan terakhir. |

Riwayat perubahan status yang lengkap dapat ditelusuri melalui `ORDER_EVENT_HISTORY`. Kolom `UPDATED_AT` dan `UPDATED_BY` hanya menjelaskan perubahan terakhir.

### Akun dan profil

Identity mengelola akun dan kredensial. Lending mengelola profil, alamat, pekerjaan, serta persetujuan. Satu `USER_ID` dapat memiliki satu profil Borrower. Akun Approver dan Admin menggunakan `USER_ACCOUNT` dengan role masing-masing.

| Tabel | Layanan | Jenis data | Fungsi |
| --- | --- | --- | --- |
| `ROLE` | Identity | Master | Mendefinisikan peran dan status aktifnya, misalnya Borrower, Approver, atau Admin. |
| `USER_ACCOUNT` | Identity | Akun | Menyimpan identitas login, kontak, hash password, peran, dan status satu akun. |
| `BORROWER_PROFILE` | Lending | Profil | Menghubungkan akun dengan identitas peminjam. NIK unik untuk setiap Borrower. |
| `BORROWER_ADDRESS` | Lending | Profil | Menyimpan satu alamat per jenis untuk setiap peminjam, misalnya KTP atau domisili. |
| `BORROWER_EMPLOYMENT` | Lending | Profil | Menyimpan pekerjaan dan penghasilan terkini untuk penilaian kemampuan membayar. |
| `DEVICE_CREDENTIAL` | Identity | Akses | Menghubungkan akun dengan kunci publik perangkat untuk memverifikasi tanda tangan saat login. |
| `BORROWER_CONSENT` | Lending | Persetujuan | Mencatat jenis persetujuan, versi ketentuan, dan kapan Borrower menyetujuinya. |

<details>
<summary>Rincian kolom dan contoh nilai untuk 7 tabel akun dan profil</summary>

#### ROLE

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `ROLE_CODE` | PK | Teks | `BORROWER` | Kode peran akun |
| `ROLE_NAME` | — | Teks | `Borrower` | Nama peran di aplikasi |
| `IS_ACTIVE` | — | 0 atau 1 | `1` | Status aktif, 1 untuk aktif dan 0 untuk nonaktif |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### USER_ACCOUNT

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `USER_ID` | PK | Teks | `USR-00042` | Identitas akun di USER_ACCOUNT |
| `ROLE_CODE` | FK | Teks | `BORROWER` | Kode peran akun |
| `EMAIL` | UK | Teks | `rina@example.test` | Alamat email peminjam |
| `PHONE_NUMBER` | UK | Teks | `+62812••••1204` | Nomor HP terdaftar |
| `PASSWORD_HASH` | — | Teks | `<hash-password>` | Hasil hashing password |
| `ACCOUNT_STATUS` | — | Teks | `ACTIVE` | Status aktivasi akun |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### BORROWER_PROFILE

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `BORROWER_ID` | PK | Teks | `B00042` | Identitas peminjam di BORROWER_PROFILE |
| `USER_ID` | FK UK | Teks | `USR-00042` | Identitas akun di USER_ACCOUNT |
| `NIK` | UK | Teks | `<NIK-dummy>` | Nomor induk kependudukan |
| `FULL_NAME` | — | Teks | `Rina Putri` | Nama sesuai KTP |
| `BIRTH_PLACE` | — | Teks | `Jakarta` | Tempat lahir |
| `BIRTH_DATE` | — | Tanggal | `1995-01-20` | Tanggal lahir |
| `GENDER` | — | Teks | `F` | Kode jenis kelamin |
| `MOTHER_MAIDEN_NAME` | — | Teks | `<nama-dummy>` | Nama gadis ibu kandung |
| `MARITAL_STATUS` | — | Teks | `SINGLE` | Status perkawinan |
| `EDUCATION_LEVEL` | — | Teks | `S1` | Pendidikan terakhir |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### BORROWER_ADDRESS

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `BORROWER_ID` | PK FK | Teks | `B00042` | Identitas peminjam di BORROWER_PROFILE |
| `ADDRESS_TYPE` | PK | Teks | `KTP` | Jenis alamat, KTP atau DOMICILE |
| `ADDRESS_LINE` | — | Teks | `Jl. Contoh 10` | Rincian jalan dan nomor rumah |
| `PROVINCE` | — | Teks | `DKI Jakarta` | Provinsi |
| `CITY_REGENCY` | — | Teks | `Jakarta Selatan` | Kota atau kabupaten |
| `DISTRICT` | — | Teks | `Kebayoran Baru` | Kecamatan |
| `SUBDISTRICT` | — | Teks | `Senayan` | Kelurahan atau desa |
| `POSTAL_CODE` | — | Teks | `<kode-pos>` | Kode pos alamat |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### BORROWER_EMPLOYMENT

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `BORROWER_ID` | PK FK | Teks | `B00042` | Identitas peminjam di BORROWER_PROFILE |
| `EMPLOYMENT_TYPE` | — | Teks | `EMPLOYEE` | Kategori pekerjaan |
| `COMPANY_NAME` | — | Teks | `PT Contoh` | Nama pemberi kerja |
| `JOB_TITLE` | — | Teks | `Staf` | Jabatan |
| `EMPLOYMENT_START_DATE` | — | Tanggal | `2022-01-01` | Tanggal mulai bekerja |
| `WORK_PHONE_NUMBER` | — | Teks | `<telepon-kantor>` | Kontak tempat kerja |
| `INCOME_SOURCE` | — | Teks | `SALARY` | Sumber penghasilan |
| `GROSS_MONTHLY_INCOME` | — | Rupiah | `8000000` | Penghasilan bruto per bulan |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### DEVICE_CREDENTIAL

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `CREDENTIAL_ID` | PK | Teks | `CRED-01` | Identitas kredensial terdaftar |
| `USER_ID` | FK | Teks | `USR-00042` | Identitas akun di USER_ACCOUNT |
| `DEVICE_ID` | — | Teks | `dev-01` | Identitas instalasi aplikasi |
| `PUBLIC_KEY` | — | Teks | `<kunci-publik>` | Kunci untuk memverifikasi tanda tangan perangkat |
| `SIGNATURE_ALGORITHM` | — | Teks | `ES256` | Algoritma verifikasi tanda tangan |
| `CREDENTIAL_STATUS` | — | Teks | `ACTIVE` | Status penggunaan kredensial |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### BORROWER_CONSENT

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `CONSENT_ID` | PK | Teks | `CONS-01` | Identitas satu persetujuan |
| `BORROWER_ID` | FK | Teks | `B00042` | Identitas peminjam di BORROWER_PROFILE |
| `CONSENT_TYPE` | — | Teks | `TERMS_OF_SERVICE` | Kategori ketentuan yang disetujui |
| `TERMS_VERSION` | — | Teks | `TC-01` | Versi ketentuan yang dibaca pengguna |
| `ACCEPTED_AT` | — | Waktu | `2026-12-04T02:20:00Z` | Waktu persetujuan |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`.

</details>

### Dokumen dan kebijakan

Satu dokumen baru mendapat versi dan lokasi berkas sendiri. Ketika Admin mengaktifkan kebijakan baru, pengajuan lama tetap merujuk ke versi awalnya. Jadwal pengingat mengikuti konfigurasi aktif terbaru.

| Tabel | Layanan | Jenis data | Fungsi |
| --- | --- | --- | --- |
| `DOCUMENT_TYPE` | Lending | Master | Mendefinisikan jenis berkas dan lingkup pemiliknya. |
| `DOCUMENT` | Lending | Metadata | Mencatat satu versi berkas di S3, ukuran, hash, serta status ketersediaannya. |
| `LOAN_POLICY` | Lending | Konfigurasi | Menetapkan batas produk, tarif, biaya, dan ambang skor untuk satu versi kebijakan. |
| `REMINDER_SCHEDULE` | Lending | Konfigurasi | Menentukan satu waktu pengingat relatif terhadap tanggal jatuh tempo. |

<details>
<summary>Rincian kolom dan contoh nilai untuk 4 tabel dokumen dan kebijakan</summary>

#### DOCUMENT_TYPE

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `DOCUMENT_TYPE_CODE` | PK | Teks | `SAL` | Kode jenis dokumen di DOCUMENT_TYPE |
| `DOCUMENT_TYPE_NAME` | — | Teks | `Bukti penghasilan` | Nama jenis dokumen |
| `OWNER_SCOPE` | — | Teks | `BORROWER` | Lingkup pemilik dokumen |
| `IS_ACTIVE` | — | 0 atau 1 | `1` | Status aktif, 1 untuk aktif dan 0 untuk nonaktif |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### DOCUMENT

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `DOCUMENT_ID` | PK | Teks | `SAL-B00042-001` | Identitas satu versi berkas di DOCUMENT |
| `DOCUMENT_TYPE_CODE` | FK | Teks | `SAL` | Kode jenis dokumen di DOCUMENT_TYPE |
| `BORROWER_ID` | FK opt | Teks | `B00042` | Identitas peminjam di BORROWER_PROFILE |
| `VERSION_NO` | — | Bilangan bulat | `1` | Nomor versi berkas |
| `OBJECT_KEY` | — | Teks | `borrowers/B00042/SAL/SAL-B00042-001.pdf` | Lokasi objek privat di S3 |
| `CONTENT_TYPE` | — | Teks | `application/pdf` | Jenis media berkas |
| `FILE_SIZE_BYTES` | — | Bilangan bulat | `150000` | Ukuran berkas dalam byte |
| `CONTENT_HASH` | — | Teks | `<sha256>` | Sidik digital untuk memeriksa integritas berkas |
| `DOCUMENT_STATUS` | — | Teks | `AVAILABLE` | Status verifikasi dan ketersediaan berkas |
| `AVAILABLE_AT` | — | Waktu | `2026-12-04T02:15:00Z` | Waktu berkas siap digunakan |
| `IS_DELETED` | — | 0 atau 1 | `0` | Penanda penghapusan logis |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### LOAN_POLICY

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `POLICY_ID` | PK | Teks | `POL-003` | Identitas versi kebijakan di LOAN_POLICY |
| `VERSION_NO` | UK | Bilangan bulat | `3` | Urutan versi kebijakan |
| `POLICY_STATUS` | — | Teks | `ACTIVE` | Status pemberlakuan versi |
| `EFFECTIVE_FROM` | — | Waktu | `2026-12-01T00:00:00Z` | Awal masa berlaku |
| `EFFECTIVE_TO` | — | Waktu | `null` | Akhir masa berlaku jika telah ditetapkan |
| `MIN_LOAN_AMOUNT` | — | Rupiah | `1000000` | Batas bawah pokok pinjaman |
| `MAX_LOAN_AMOUNT` | — | Rupiah | `12000000` | Batas atas pokok pinjaman |
| `MIN_TENOR_PERIODS` | — | Bilangan bulat | `1` | Jumlah periode minimum |
| `MAX_TENOR_PERIODS` | — | Bilangan bulat | `12` | Jumlah periode maksimum |
| `INTEREST_RATE_PER_PERIOD_PCT` | — | Persen | `1` | Bunga flat atas pokok awal per periode |
| `ADMIN_FEE_AMOUNT` | — | Rupiah | `100000` | Biaya administrasi yang dipotong dari pencairan |
| `LATE_FEE_AMOUNT` | — | Rupiah | `5000` | Tarif denda per cicilan terlambat |
| `MIN_CREDIT_SCORE` | — | Bilangan bulat | `600` | Ambang skor untuk penilaian awal |
| `SETTLEMENT_ADMIN_FEE_AMOUNT` | — | Rupiah | `50000` | Biaya administrasi tetap untuk pelunasan awal |
| `SETTLEMENT_FEE_RATE_PCT` | — | Persen | `0` | Tarif tambahan atas sisa pokok |
| `ACTIVATED_AT` | — | Waktu | `2026-12-01T00:00:00Z` | Waktu aktivasi kebijakan |
| `ACTIVATED_BY` | — | Teks | `USR-ADM-01` | Admin yang mengaktifkan kebijakan |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### REMINDER_SCHEDULE

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `REMINDER_SCHEDULE_ID` | PK | Teks | `REM-03` | Identitas aturan pengingat |
| `DAYS_BEFORE_DUE` | — | Bilangan bulat | `3` | Jumlah hari sebelum jatuh tempo |
| `SEND_TIME_WIB` | — | Jam WIB | `09:00` | Jam pengiriman dalam WIB |
| `IS_ACTIVE` | — | 0 atau 1 | `1` | Status aktif, 1 untuk aktif dan 0 untuk nonaktif |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

</details>

### Pengajuan dan perjanjian

Satu `ORDER_ID` dipakai dari persiapan hingga keputusan. Setelah submit, perubahan gaji atau dokumen pada profil tidak mengubah data yang ditinjau Approver.

| Tabel | Layanan | Jenis data | Fungsi |
| --- | --- | --- | --- |
| `LOAN_APPLICATION` | Lending | Transaksi | Mencatat satu pengajuan beserta nominal, tenor, versi kebijakan, dan status terkini. |
| `APPLICATION_BORROWER_SNAPSHOT` | Lending | Riwayat | Membekukan data Borrower yang menjadi dasar peninjauan saat submit. |
| `APPLICATION_DOCUMENT` | Lending | Relasi | Mengikat satu order ke satu versi berkas. Satu order dapat menggunakan beberapa dokumen. |
| `LOAN_AGREEMENT` | Lending | Perjanjian | Mencatat template, hasil tanda tangan elektronik, dan dokumen final untuk satu order. |

<details>
<summary>Rincian kolom dan contoh nilai untuk 4 tabel pengajuan dan perjanjian</summary>

#### LOAN_APPLICATION

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `ORDER_ID` | PK | Teks | `ORD-000123` | Identitas pengajuan di LOAN_APPLICATION |
| `BORROWER_ID` | FK | Teks | `B00042` | Identitas peminjam di BORROWER_PROFILE |
| `POLICY_ID` | FK | Teks | `POL-003` | Identitas versi kebijakan di LOAN_POLICY |
| `REQUESTED_AMOUNT` | — | Rupiah | `6000000` | Pokok yang diminta peminjam |
| `TENOR_PERIODS` | — | Bilangan bulat | `6` | Jumlah periode, masing-masing 30 hari |
| `APPLICATION_STATUS` | — | Teks | `APPROVED` | Keputusan atau status proses pengajuan |
| `SUBMITTED_AT` | — | Waktu | `2026-12-05T03:15:00Z` | Waktu peminjam mengirim pengajuan |
| `STATUS_CHANGED_AT` | — | Waktu | `2026-12-05T04:00:00Z` | Waktu terakhir status pengajuan berubah |
| `IS_SUBMITTED` | — | 0 atau 1 | `1` | 0 saat persiapan, 1 setelah pengiriman |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### APPLICATION_BORROWER_SNAPSHOT

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `ORDER_ID` | PK FK | Teks | `ORD-000123` | Identitas pengajuan di LOAN_APPLICATION |
| `NIK` | — | Teks | `<NIK-dummy>` | Nomor induk kependudukan |
| `FULL_NAME` | — | Teks | `Rina Putri` | Nama sesuai KTP |
| `BIRTH_DATE` | — | Tanggal | `1995-01-20` | Tanggal lahir |
| `EMAIL` | — | Teks | `rina@example.test` | Alamat email peminjam |
| `PHONE_NUMBER` | — | Teks | `+62812••••1204` | Nomor HP terdaftar |
| `KTP_ADDRESS` | — | Teks | `Jl. Contoh 10` | Alamat KTP ketika pengajuan dikirim |
| `DOMICILE_ADDRESS` | — | Teks | `Jl. Ilustrasi 20` | Alamat domisili ketika pengajuan dikirim |
| `EMPLOYMENT_TYPE` | — | Teks | `EMPLOYEE` | Kategori pekerjaan |
| `COMPANY_NAME` | — | Teks | `PT Contoh` | Nama pemberi kerja |
| `JOB_TITLE` | — | Teks | `Staf` | Jabatan |
| `EMPLOYMENT_START_DATE` | — | Tanggal | `2022-01-01` | Tanggal mulai bekerja |
| `INCOME_SOURCE` | — | Teks | `SALARY` | Sumber penghasilan |
| `GROSS_MONTHLY_INCOME` | — | Rupiah | `8000000` | Penghasilan bruto per bulan |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`.

#### APPLICATION_DOCUMENT

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `ORDER_ID` | PK FK | Teks | `ORD-000123` | Identitas pengajuan di LOAN_APPLICATION |
| `DOCUMENT_ID` | PK FK | Teks | `SAL-B00042-001` | Identitas satu versi berkas di DOCUMENT |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`.

#### LOAN_AGREEMENT

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `AGREEMENT_ID` | PK | Teks | `AGR-01` | Identitas perjanjian |
| `ORDER_ID` | FK UK | Teks | `ORD-000123` | Identitas pengajuan di LOAN_APPLICATION |
| `TEMPLATE_DOCUMENT_ID` | FK | Teks | `TPL-LOAN-001` | Versi template di DOCUMENT |
| `SIGNED_DOCUMENT_ID` | FK opt | Teks | `AGR-B00042-001` | Versi dokumen final di DOCUMENT |
| `SIGNATURE_PROVIDER_REF` | — | Teks | `SIG-01` | Referensi penyedia tanda tangan elektronik |
| `AGREEMENT_STATUS` | — | Teks | `SIGNED` | Status penandatanganan |
| `SIGNED_AT` | — | Waktu | `2026-12-05T03:12:00Z` | Waktu tanda tangan dikonfirmasi |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

</details>

### Verifikasi dan keputusan

Satu pengajuan dapat memiliki beberapa upaya verifikasi rekening dan penilaian kredit. Setiap perubahan status bisnis menambahkan baris riwayat. Contoh riwayat di bawah menampilkan keputusan persetujuan.

| Tabel | Layanan | Jenis data | Fungsi |
| --- | --- | --- | --- |
| `BANK_ACCOUNT_VERIFICATION` | Lending | Verifikasi | Mencatat satu pemeriksaan rekening tujuan dan hasil pencocokan nama pemilik. |
| `CREDIT_ASSESSMENT` | Lending | Penilaian | Menyimpan skor, kewajiban, dan hasil kelayakan untuk satu percobaan penilaian. |
| `ORDER_EVENT_HISTORY` | Lending | Riwayat bisnis | Merekam satu kejadian pengajuan atau pencairan, pelaku, perubahan status, dan alasannya. |

<details>
<summary>Rincian kolom dan contoh nilai untuk 3 tabel verifikasi dan keputusan</summary>

#### BANK_ACCOUNT_VERIFICATION

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `VERIFICATION_ID` | PK | Teks | `VER-01` | Identitas pemeriksaan di BANK_ACCOUNT_VERIFICATION |
| `ORDER_ID` | FK | Teks | `ORD-000123` | Identitas pengajuan di LOAN_APPLICATION |
| `BANK_CODE` | — | Teks | `BANK-X` | Kode bank tujuan |
| `ACCOUNT_NUMBER` | — | Teks | `••••1204` | Nomor rekening tujuan, disamarkan dalam contoh |
| `ACCOUNT_HOLDER_NAME` | — | Teks | `Rina Putri` | Nama pemilik yang dilaporkan bank |
| `NAME_MATCH_RESULT` | — | Teks | `MATCH` | Hasil pencocokan dengan identitas pemohon |
| `PROVIDER_REFERENCE` | — | Teks | `INQ-01` | Referensi pemeriksaan rekening di bank |
| `VERIFICATION_STATUS` | — | Teks | `VERIFIED` | Status pemeriksaan rekening |
| `VERIFIED_AT` | — | Waktu | `2026-12-05T03:05:00Z` | Waktu rekening terverifikasi |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### CREDIT_ASSESSMENT

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `ASSESSMENT_ID` | PK | Teks | `ASMT-01` | Identitas upaya penilaian |
| `ORDER_ID` | FK | Teks | `ORD-000123` | Identitas pengajuan di LOAN_APPLICATION |
| `ATTEMPT_NO` | — | Bilangan bulat | `1` | Urutan percobaan untuk pengajuan ini |
| `PROVIDER_REFERENCE` | — | Teks | `SCR-01` | Referensi penyedia informasi kredit |
| `CREDIT_SCORE` | — | Bilangan bulat | `720` | Skor dari penyedia |
| `RISK_CATEGORY` | — | Teks | `LOW` | Kategori risiko dari hasil penilaian |
| `EXISTING_MONTHLY_REPAYMENT` | — | Rupiah | `500000` | Kewajiban bulanan yang sudah berjalan |
| `PROPOSED_MONTHLY_REPAYMENT` | — | Rupiah | `1060000` | Cicilan yang diusulkan untuk pengajuan ini |
| `ACTIVE_PROVIDER_COUNT` | — | Bilangan bulat | `1` | Jumlah penyelenggara aktif yang dilaporkan |
| `ASSESSMENT_STATUS` | — | Teks | `SUCCESS` | Status teknis pengambilan dan pemrosesan data |
| `ELIGIBILITY_RESULT` | — | Teks | `PASSED` | Hasil evaluasi kelayakan awal |
| `RESULT_REASON` | — | Teks | `null` | Alasan hasil penilaian bila ada |
| `ASSESSED_AT` | — | Waktu | `2026-12-05T03:16:00Z` | Waktu evaluasi |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### ORDER_EVENT_HISTORY

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `EVENT_ID` | PK | Teks | `HIST-04` | Identitas kejadian di riwayat |
| `ORDER_ID` | FK | Teks | `ORD-000123` | Identitas pengajuan di LOAN_APPLICATION |
| `FROM_STATUS` | — | Teks | `PENDING_APPROVAL` | Status sebelum perubahan |
| `TO_STATUS` | — | Teks | `APPROVED` | Status sesudah perubahan |
| `REASON_CODE` | — | Teks | `null` | Kode alasan jika diperlukan |
| `REASON_DETAIL` | — | Teks | `null` | Penjelasan alasan jika diperlukan |
| `EVENT_TYPE` | — | Teks | `APPROVED` | Jenis perubahan bisnis yang dicatat |
| `SOURCE_REFERENCE` | — | Teks | `REQ-DEC-01` | Referensi proses yang memicu perubahan |
| `DISBURSEMENT_ID` | FK opt | Teks | `null` | Terisi untuk event yang berkaitan dengan pencairan |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`.

</details>

### Pencairan dan pinjaman

Lending membentuk pinjaman dan jadwal sekali saja setelah bank mengonfirmasi pencairan. Contoh `SET-01` adalah penawaran pelunasan tanggal 10 Desember yang dibiarkan kedaluwarsa. Rina tetap membayar cicilan reguler pada Januari.

| Tabel | Layanan | Jenis data | Fungsi |
| --- | --- | --- | --- |
| `DISBURSEMENT` | Lending | Transaksi | Mencatat instruksi transfer ke rekening terverifikasi, nominal bersih, dan hasil bank. |
| `LOAN` | Lending | Transaksi | Menyimpan pinjaman yang terbentuk setelah pencairan berhasil dan status pelunasannya. |
| `INSTALLMENT` | Lending | Jadwal | Merinci pokok, bunga, denda, dan jatuh tempo satu periode cicilan. |
| `EARLY_SETTLEMENT` | Lending | Penawaran | Membekukan komponen dan total pelunasan dipercepat sampai batas waktu tertentu. |

<details>
<summary>Rincian kolom dan contoh nilai untuk 4 tabel pencairan dan pinjaman</summary>

#### DISBURSEMENT

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `DISBURSEMENT_ID` | PK | Teks | `DIS-01` | Identitas pencairan di DISBURSEMENT |
| `ORDER_ID` | FK | Teks | `ORD-000123` | Identitas pengajuan di LOAN_APPLICATION |
| `VERIFICATION_ID` | FK | Teks | `VER-01` | Identitas pemeriksaan di BANK_ACCOUNT_VERIFICATION |
| `IDEMPOTENCY_KEY` | UK | Teks | `<kunci-transfer-01>` | Kunci stabil untuk pengulangan instruksi yang sama |
| `PRINCIPAL_AMOUNT` | — | Rupiah | `6000000` | Pokok awal sebelum potongan biaya |
| `ADMIN_FEE_AMOUNT` | — | Rupiah | `100000` | Biaya administrasi yang dipotong dari pencairan |
| `NET_DISBURSEMENT_AMOUNT` | — | Rupiah | `5900000` | Dana bersih yang diterima Borrower |
| `PROVIDER_REFERENCE` | — | Teks | `BANK-01` | Referensi transfer dari bank |
| `DISBURSEMENT_STATUS` | — | Teks | `SUCCESS` | Hasil atau tahapan proses transfer |
| `REQUESTED_AT` | — | Waktu | `2026-12-05T04:01:00Z` | Waktu instruksi dikirim |
| `DISBURSED_AT` | — | Waktu | `2026-12-05T04:02:00Z` | Waktu pencairan berhasil |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### LOAN

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `LOAN_ID` | PK | Teks | `LN-001` | Identitas pinjaman di LOAN |
| `ORDER_ID` | FK UK | Teks | `ORD-000123` | Identitas pengajuan di LOAN_APPLICATION |
| `DISBURSEMENT_ID` | FK UK | Teks | `DIS-01` | Identitas pencairan di DISBURSEMENT |
| `PRINCIPAL_AMOUNT` | — | Rupiah | `6000000` | Pokok awal sebelum potongan biaya |
| `LOAN_STATUS` | — | Teks | `ACTIVE` | Status pinjaman setelah pencairan |
| `DISBURSED_AT` | — | Waktu | `2026-12-05T04:02:00Z` | Waktu pencairan berhasil |
| `PAID_OFF_AT` | — | Waktu | `null` | Waktu semua kewajiban selesai |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### INSTALLMENT

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `INSTALLMENT_ID` | PK | Teks | `INS-01` | Identitas cicilan di INSTALLMENT |
| `LOAN_ID` | FK | Teks | `LN-001` | Identitas pinjaman di LOAN |
| `INSTALLMENT_NO` | — | Bilangan bulat | `1` | Nomor urut cicilan dalam pinjaman |
| `DUE_DATE` | — | Tanggal | `2027-01-04` | Tanggal jatuh tempo dalam WIB |
| `PRINCIPAL_AMOUNT` | — | Rupiah | `1000000` | Pokok untuk periode ini |
| `INTEREST_AMOUNT` | — | Rupiah | `60000` | Bunga untuk periode ini |
| `LATE_FEE_AMOUNT` | — | Rupiah | `0` | Denda aktual untuk periode ini |
| `LATE_FEE_APPLIED_AT` | — | Waktu | `null` | Waktu pembebanan denda bila terlambat |
| `WAIVED_INTEREST_AMOUNT` | — | Rupiah | `0` | Bunga yang dibebaskan saat pelunasan |
| `INSTALLMENT_STATUS` | — | Teks | `PAID` | Status cicilan pertama setelah pembayaran |
| `SETTLED_AT` | — | Waktu | `2027-01-04T03:00:02Z` | Waktu penyelesaian cicilan |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### EARLY_SETTLEMENT

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `SETTLEMENT_ID` | PK | Teks | `SET-01` | Identitas penawaran di EARLY_SETTLEMENT |
| `LOAN_ID` | FK | Teks | `LN-001` | Identitas pinjaman di LOAN |
| `OUTSTANDING_PRINCIPAL` | — | Rupiah | `6000000` | Sisa pokok saat penawaran dibuat |
| `ACCRUED_INTEREST_AMOUNT` | — | Rupiah | `10000` | Bunga berjalan yang masih harus dibayar |
| `SETTLEMENT_ADMIN_FEE_AMOUNT` | — | Rupiah | `50000` | Biaya administrasi tetap untuk pelunasan awal |
| `SETTLEMENT_FEE_AMOUNT` | — | Rupiah | `0` | Biaya berdasarkan persentase sisa pokok |
| `TOTAL_SETTLEMENT_AMOUNT` | — | Rupiah | `6060000` | Total penawaran termasuk bunga dan biaya |
| `QUOTED_AT` | — | Waktu | `2026-12-10T04:02:00Z` | Waktu penawaran dihitung |
| `EXPIRES_AT` | — | Waktu | `2026-12-10T16:59:59Z` | Batas waktu penawaran |
| `SETTLEMENT_STATUS` | — | Teks | `EXPIRED` | Status penawaran yang tidak digunakan |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

</details>

### Pembayaran

Satu invoice menagih satu cicilan atau satu penawaran pelunasan. `PAYMENT_TRANSACTION` mencatat uang yang diterima dan `PAYMENT_ALLOCATION` menjelaskan penggunaannya. Contoh rincian alokasi menampilkan bagian pokok dari dua baris pembayaran pertama.

| Tabel | Layanan | Jenis data | Fungsi |
| --- | --- | --- | --- |
| `PAYMENT_INVOICE` | Lending | Tagihan | Menghubungkan tagihan dengan nomor VA, jumlah yang harus dibayar, dan masa berlaku. |
| `PAYMENT_TRANSACTION` | Lending | Transaksi | Mencatat referensi unik penyedia, nominal, waktu bayar, dan waktu konfirmasi diterima. |
| `PAYMENT_ALLOCATION` | Lending | Rincian transaksi | Membagi satu pembayaran ke pokok, bunga, denda, atau biaya terkait. |

<details>
<summary>Rincian kolom dan contoh nilai untuk 3 tabel pembayaran</summary>

#### PAYMENT_INVOICE

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `INVOICE_ID` | PK | Teks | `INV-001` | Identitas tagihan di PAYMENT_INVOICE |
| `LOAN_ID` | FK | Teks | `LN-001` | Identitas pinjaman di LOAN |
| `INVOICE_TYPE` | — | Teks | `INSTALLMENT` | Jenis tagihan cicilan atau pelunasan |
| `INSTALLMENT_ID` | FK opt | Teks | `INS-01` | Identitas cicilan di INSTALLMENT |
| `SETTLEMENT_ID` | FK opt | Teks | `null` | Rujukan ke penawaran khusus invoice pelunasan |
| `INVOICE_AMOUNT` | — | Rupiah | `1060000` | Nilai penuh yang harus dibayar |
| `VA_NUMBER` | — | Teks | `880000000123` | Nomor Virtual Account ilustratif |
| `PROVIDER_INVOICE_REF` | — | Teks | `VA-01` | Referensi tagihan dari penyedia pembayaran |
| `INVOICE_STATUS` | — | Teks | `PAID` | Status setelah pembayaran tervalidasi |
| `ISSUED_AT` | — | Waktu | `2027-01-04T02:50:00Z` | Waktu penerbitan tagihan |
| `EXPIRES_AT` | — | Waktu | `2027-01-04T16:59:59Z` | Batas waktu pembayaran invoice |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### PAYMENT_TRANSACTION

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `PAYMENT_ID` | PK | Teks | `PAY-01` | Identitas transaksi di PAYMENT_TRANSACTION |
| `INVOICE_ID` | FK | Teks | `INV-001` | Identitas tagihan di PAYMENT_INVOICE |
| `PROVIDER_TRANSACTION_REF` | UK | Teks | `PG-001` | Referensi pembayaran unik dari penyedia |
| `PAID_AMOUNT` | — | Rupiah | `1060000` | Nominal uang yang diterima |
| `PAYMENT_STATUS` | — | Teks | `SUCCESS` | Hasil pembayaran yang dikonfirmasi |
| `PROVIDER_PAID_AT` | — | Waktu | `2027-01-04T03:00:00Z` | Waktu bayar menurut penyedia, acuan keterlambatan |
| `CALLBACK_RECEIVED_AT` | — | Waktu | `2027-01-04T03:00:02Z` | Waktu sistem menerima konfirmasi |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### PAYMENT_ALLOCATION

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `ALLOCATION_ID` | PK | Teks | `ALC-01` | Identitas baris alokasi |
| `PAYMENT_ID` | FK | Teks | `PAY-01` | Identitas transaksi di PAYMENT_TRANSACTION |
| `INSTALLMENT_ID` | FK opt | Teks | `INS-01` | Identitas cicilan di INSTALLMENT |
| `ALLOCATION_TYPE` | — | Teks | `PRINCIPAL` | Komponen yang dibayar |
| `ALLOCATED_AMOUNT` | — | Rupiah | `1000000` | Nilai pembayaran untuk komponen tersebut |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`.

</details>

### Notifikasi dan event

Lending menulis `OUTBOX_EVENT` bersama keputusan. Notification menggunakan `SOURCE_EVENT_ID` untuk mengenali pesan yang sudah diproses. Satu persetujuan menghasilkan satu notifikasi dengan pengiriman email dan SMS terpisah. Contoh rincian menampilkan kanal SMS.

| Tabel | Layanan | Jenis data | Fungsi |
| --- | --- | --- | --- |
| `NOTIFICATION` | Notification | Pemberitahuan | Mencatat pesan untuk satu peminjam berdasarkan event sumber yang unik. |
| `NOTIFICATION_DELIVERY` | Notification | Riwayat pengiriman | Merekam tujuan, hasil, dan jumlah percobaan per kanal untuk satu notifikasi. |
| `OUTBOX_EVENT` | Lending | Integrasi | Menyimpan event yang akan diteruskan ke RabbitMQ beserta status publikasinya. |

<details>
<summary>Rincian kolom dan contoh nilai untuk 3 tabel notifikasi dan event</summary>

#### NOTIFICATION

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `NOTIFICATION_ID` | PK | Teks | `NTF-01` | Identitas pemberitahuan di NOTIFICATION |
| `SOURCE_EVENT_ID` | UK | Teks | `EVT-451` | ID event asal yang diterima dari RabbitMQ |
| `BORROWER_ID` | FK | Teks | `B00042` | Identitas peminjam di BORROWER_PROFILE |
| `EVENT_TYPE` | — | Teks | `loan.application.approved` | Jenis event integrasi |
| `ORDER_ID` | FK opt | Teks | `ORD-000123` | Identitas pengajuan di LOAN_APPLICATION |
| `LOAN_ID` | FK opt | Teks | `null` | Diisi jika event menyangkut pinjaman yang sudah terbentuk |
| `INSTALLMENT_ID` | FK opt | Teks | `null` | Diisi jika event menyangkut cicilan tertentu |
| `TITLE` | — | Teks | `Pengajuan disetujui` | Judul pemberitahuan |
| `MESSAGE_BODY` | — | Teks | `Pengajuan ORD-000123 disetujui. Pantau pencairan di aplikasi.` | Isi pesan kepada peminjam |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`.

#### NOTIFICATION_DELIVERY

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `DELIVERY_ID` | PK | Teks | `DEL-02` | Identitas pengiriman pada satu kanal |
| `NOTIFICATION_ID` | FK | Teks | `NTF-01` | Identitas pemberitahuan di NOTIFICATION |
| `CHANNEL` | — | Teks | `SMS` | Kanal pengiriman |
| `RECIPIENT_ADDRESS` | — | Teks | `+62812••••1204` | Alamat atau nomor tujuan, disamarkan dalam contoh |
| `DELIVERY_STATUS` | — | Teks | `DELIVERED` | Status dari penyedia pengiriman |
| `ATTEMPT_COUNT` | — | Bilangan bulat | `1` | Jumlah percobaan pada kanal ini |
| `PROVIDER_REFERENCE` | — | Teks | `SMS-77` | Referensi pengiriman dari penyedia |
| `LAST_ATTEMPT_AT` | — | Waktu | `2026-12-05T04:00:03Z` | Waktu percobaan pengiriman terakhir |
| `SENT_AT` | — | Waktu | `2026-12-05T04:00:04Z` | Waktu pesan dikirim |
| `LAST_ERROR_CODE` | — | Teks | `null` | Kode kegagalan terakhir jika ada |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

#### OUTBOX_EVENT

| Kolom | Kunci | Bentuk nilai | Contoh | Keterangan |
| --- | --- | --- | --- | --- |
| `EVENT_ID` | PK | Teks | `EVT-451` | ID stabil untuk publikasi dan deduplikasi |
| `EVENT_TYPE` | — | Teks | `loan.application.approved` | Jenis event integrasi |
| `AGGREGATE_TYPE` | — | Teks | `LOAN_APPLICATION` | Jenis objek bisnis yang menghasilkan event |
| `AGGREGATE_ID` | — | Teks | `ORD-000123` | ID objek sumber |
| `EVENT_PAYLOAD` | — | JSON | [Payload persetujuan](#event-rabbitmq) | Isi pesan yang dipublikasikan |
| `PUBLISH_STATUS` | — | Teks | `PUBLISHED` | Status publikasi ke broker |
| `ATTEMPT_COUNT` | — | Bilangan bulat | `1` | Jumlah upaya publikasi |
| `NEXT_RETRY_AT` | — | Waktu | `null` | Jadwal pengulangan jika publikasi gagal |
| `PUBLISHED_AT` | — | Waktu | `2026-12-05T04:00:01Z` | Waktu publikasi dikonfirmasi |

Kolom audit mencakup `CREATED_AT`, `CREATED_BY`, `UPDATED_AT`, `UPDATED_BY`.

</details>

## Log MongoDB

Log Collector menyimpan dokumen di koleksi `technical_logs`. Berikut contoh catatan teknis saat Lending menangani konfirmasi pembayaran pertama. Waktu di contoh JSON ditulis dalam ISO 8601.

```json
{
  "_id": "LOG-0001",
  "timestamp": "2027-01-04T03:00:02.184Z",
  "service": "lending-service",
  "eventName": "payment.callback.processed",
  "severity": "INFO",
  "requestId": "REQ-PAY-01",
  "orderId": "ORD-000123",
  "eventId": "PAY-E01",
  "provider": "payment-gateway",
  "durationMs": 184,
  "errorCode": null,
  "message": "Konfirmasi pembayaran selesai diproses"
}
```

- `requestId` menelusuri satu permintaan. `orderId` menghubungkan beberapa kejadian teknis dengan pengajuan yang sama.
- `eventId` di atas berasal dari callback pembayaran. Event persetujuan memiliki ID sendiri, yaitu `EVT-451`. `deviceId` dan `channel` dapat ditambahkan bila relevan.
- `durationMs` mengukur waktu pemrosesan. Untuk memastikan uang sudah dialokasikan, periksa `PAYMENT_TRANSACTION` dan `PAYMENT_ALLOCATION` di OracleDB.
- Batasi isi log pada informasi teknis yang diperlukan. Hindari password, token, NIK lengkap, isi dokumen, URL privat bertanda tangan, dan isi mentah permintaan yang memuat data sensitif.

## Redis dan S3

### Redis untuk akses sementara

Identity menggunakan kunci `auth:active-session:USR-00042` untuk memeriksa sesi aktif. Contoh nilai logisnya saat Rina masuk dengan password ditampilkan dalam JSON.

```json
{
  "sessionId": "SES-01",
  "deviceId": "dev-01",
  "loginMethod": "PASSWORD",
  "createdAt": "2026-12-05T02:55:00Z"
}
```

Pada percobaan masuk dengan biometrik, kunci `auth:challenge:CH-01` menyimpan tantangan sementara.

```json
{
  "purpose": "BIOMETRIC_LOGIN",
  "credentialId": "CRED-01",
  "userId": "USR-00042",
  "nonce": "<nilai-acak-sekali-pakai>"
}
```

Sesi berakhir saat logout atau TTL habis. Durasi sesi masih perlu ditetapkan. API §2.6 memberi contoh TTL tantangan 120 detik. Tantangan hanya dipakai sekali. Kunci privat tetap di perangkat, sedangkan OracleDB menyimpan kunci publik di `DEVICE_CREDENTIAL`.

### Amazon S3 untuk berkas

Lending memberi setiap versi berkas lokasi tersendiri. Berikut contoh enam jenis berkas dalam bucket privat.

| Isi berkas | Contoh `DOCUMENT.OBJECT_KEY` |
| --- | --- |
| KTP | `borrowers/B00042/KTP/KTP-B00042-001.jpg` |
| Swafoto | `borrowers/B00042/SLF/SLF-B00042-001.jpg` |
| Swafoto bersama KTP | `borrowers/B00042/SKT/SKT-B00042-001.jpg` |
| Bukti penghasilan | `borrowers/B00042/SAL/SAL-B00042-001.pdf` |
| Template perjanjian | `templates/loan-agreement/TPL-LOAN-001.pdf` |
| Perjanjian bertanda tangan | `borrowers/B00042/applications/ORD-000123/AGR/AGR-B00042-001.pdf` |

Saat Rina mengunggah slip gaji baru, Lending membuat `SAL-B00042-002`. Pengajuan lama tetap merujuk ke `SAL-B00042-001` melalui `APPLICATION_DOCUMENT`. Akses baca diberikan melalui URL sementara setelah pemeriksaan hak akses.

## Event RabbitMQ

Lending menyimpan event di `OUTBOX_EVENT` bersama perubahan keputusan, lalu menerbitkannya ke exchange `lending.events` setelah transaksi OracleDB berhasil. Berikut contoh pesan sesuai API §4.1.

```json
{
  "eventId": "EVT-451",
  "eventType": "loan.application.approved",
  "orderId": "ORD-000123",
  "borrowerId": "B00042",
  "occurredAt": "2026-12-05T04:00:00Z"
}
```

Notification membaca pesan dari antrean `notification.events` dan menyimpan `NOTIFICATION.SOURCE_EVENT_ID = EVT-451`. Setelah penyimpanan berhasil, layanan mengirim konfirmasi penerimaan ke RabbitMQ. Pengiriman ulang event yang sama tidak membuat notifikasi ganda.

| NOTIFICATION_ID | DELIVERY_ID | CHANNEL | DELIVERY_STATUS | ATTEMPT_COUNT |
| --- | --- | --- | --- | ---: |
| NTF-01 | DEL-01 | EMAIL | DELIVERED | 1 |
| NTF-01 | DEL-02 | SMS | DELIVERED | 1 |

Jika SMS gagal sesudah email berhasil, hanya pengiriman SMS yang diulang. Sumber kontak saat data peminjam berubah antara submit dan persetujuan masih perlu dikonfirmasi.

[Aturan bisnis](solution-analyst-requirements.md) mencakup tujuh pemicu pemberitahuan, yaitu persetujuan, penolakan, pencairan berhasil, pengingat, pembayaran berhasil, keterlambatan, dan pelunasan. Spesifikasi API memberikan contoh payload eksplisit untuk persetujuan.

## Data di layar

Lending menyusun respons dari beberapa sumber data. Tabel berikut menunjukkan asal informasi yang ditampilkan setelah pembayaran pertama.

| Informasi | Sumber dan cara menentukan | Hasil contoh |
| --- | --- | --- |
| Sisa pokok | `LOAN.PRINCIPAL_AMOUNT` dikurangi total alokasi pokok dari pembayaran yang sudah terkonfirmasi untuk pinjaman tersebut. | Rp5.000.000 |
| Tagihan berikutnya | Cicilan tertua di `INSTALLMENT` yang belum lunas, termasuk bunga dan denda yang berlaku. | Rp1.060.000 pada 3 Februari 2027 |
| Status beranda | Status pengajuan, pencairan, dan pinjaman menurut API §3.7. | `ACTIVE_LOAN` |
| Boleh mengajukan kembali | Periksa pengajuan berjalan, pencairan yang belum selesai, dan pinjaman belum lunas. Satu kondisi saja cukup untuk memblokir. | `canApply = false` |
| Boleh membatalkan | Periksa status pengajuan. Pembatalan hanya tersedia sebelum keputusan akhir. | `canCancel = false` |
| Bukti pembayaran | Cocokkan `PAYMENT_INVOICE` dengan transaksi terkonfirmasi dan rincian alokasinya. | `INV-001` lunas melalui `PAY-01` |

Untuk menelusuri perilaku layar, lihat [UC-04, UC-08, dan UC-12 sampai UC-14](Use-Case-Scenario.docx). Untuk struktur dan relasi, buka [Data-Model.drawio](Data-Model.drawio) melalui [draw.io](https://app.diagrams.net/).
