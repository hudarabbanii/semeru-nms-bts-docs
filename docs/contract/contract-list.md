# Contract List

Menampilkan list semua kontrak yang pernah aktif di NMS BTS

![](../assets/img/046.png){ width="602" loading=lazy }

Detail Button

| **Fitur** | **Keterangan** |
|---|---|
| ![](../assets/img/047.png){ width="159" loading=lazy } | Digunakan untuk filter list kontrak berdasarkan nomor kontrak |
| ![](../assets/img/048.png){ width="159" loading=lazy } | Digunakan untuk filter list kontrak berdasarkan penyedia yang bertanggung jawab |
| ![](../assets/img/049.png){ width="160" loading=lazy } | Digunakan untuk filter list kontrak berdasarkan tipe kontrak addendum or not. Addendum mengindikasi bahwa adanya kontrak baru yang diakibatkan dari perubahan pada kontrak utama |
| ![](../assets/img/050.png){ width="134" loading=lazy } | Digunakan untuk pengaplikasian kontrak pada masing-masing site. Jika ada kontrak baru maka wajib dilakukan import untuk masing-masing site |
| ![](../assets/img/051.png){ width="78" loading=lazy } | Digunakan untuk download report score sla dan total penagihan yang dibayarkan pada masing-masing site berdasarkan periode yang dipilih |
| ![](../assets/img/052.png){ width="137" loading=lazy } | Digunakan untuk download report list dokumen penagihan pada periode dan tahap sla tertentu. Fitur ini sama seperti Export Summary pada menu Contract Application |
| ![](../assets/img/053.png){ width="96" loading=lazy } | Digunakan untuk menambahkan kontrak baru |
| ![](../assets/img/054.png){ width="77" loading=lazy } | Digunakan untuk melihat info score sla dan total penagihan masing-masing berdasarkan kontrak yang dipilih |
| ![](../assets/img/055.png){ width="76" loading=lazy } | Digunakan untuk update info kontrak |
| ![](../assets/img/056.png){ width="79" loading=lazy } | Digunakan untuk delete kontrak tersebut |

## New Contract { #new-contract }

Digunakan untuk menambahkan kontrak baru

![](../assets/img/057.png){ width="553" loading=lazy }

Langkah-langkah menambahkan kontrak baru:

- Klik button Add New untuk memunculkan form data
- Lengkapi form data

| Isian | Keterangan |
|---|---|
| Nomor Kontrak | Nomor dari kontrak. Format nomor kontrak di input dalam bentuk text |
| Penyedia | Penyedia yang bertanggung jawab pada kontrak |
| Kontrak Type | Tipe penyedia kontrak |
| Type | Lokasi kontrak |
| Start Date Kontrak | Tanggal awal berlaku kontrak |
| End Date Kontrak | Tanggal berakhir kontrak |
| Kontrak Referensi | Optional yang berisi kontrak utama pada kontrak adendum |

- Klik save untuk menyimpan semua informasi kontrak
- Perlu di note untuk start and end date kontrak harus dipastikan, karena untuk perubahan tanggal berlaku kontrak hanya bisa manual dari database

## Edit Contract { #edit-contract }

Digunakan untuk update perubahan pada kontrak. Namun info yang bisa di update hanya terbatas pada nomor kontrak, penyedia dan kontrak type.

Langkah-langkah edit kontrak sama seperti langkah-langkah menambahkan kontrak baru.

![](../assets/img/058.png){ width="602" loading=lazy }

## Manage SLA { #manage-sla }

Digunakan untuk melihat informasi terkait rata-rata score SLA dan total penagihan dari kontrak dan site-site yang berada dalam kontrak tersebut.

![](../assets/img/059.png){ width="602" loading=lazy }

### Summary { #summary }

Untuk melihat detail info kontrak beserta total tagihan yang harus dibayarkan ke penyedia kontrak.

| **Nama Row** | **Keterangan** |
|---|---|
| No Kontrak | Nomor Kontrak |
| No Kontrak Referensi | Kontrak utama pada kontrak addendum |
| Tanggal Kontrak | Tanggal awal berlaku kontrak |
| Tipe Kontrak | Tipe penyedia jasa |
| Penyedia | Penyedia jasa dari kontrak |
| Provinsi Group | Lokasi kontrak |
| Score SLA | Threshold SLA untuk pembayaran maksimal. Ketika rata SLA > threshold maka tagihan akan dibayarkan 100% |
| Current Scoring | Rata-rata SLA selama kontrak berlaku |
| Total Site | Total site yang terdapat pada kontrak |
| Pembayaran | Total tagihan yang dibayarkan ke penyedia selama kontrak berlaku |

### Report { #report }

Untuk melihat total tagihan kontrak yang dibayar tiap bulannya untuk masing tahapan SLA (Tahap 1, 2, atau 3)

![](../assets/img/060.png){ width="529" loading=lazy }

| **Fitur** | **Keterangan** |
|---|---|
| Doc Penagihan | Digunakan untuk download dokumen penagihan dan upload dokumen penagihan yang sudah ditandatangani |
| Attachment | Digunakan untuk download file permohonan dokumen penagihan |
| Export Lampiran | Digunakan untuk download file lampiran yang ada pada dokumen penagihan |
| Export SLA | Digunakan untuk download detail SLA pada masing-masing site |

### Scoring { #scoring }

Untuk melihat score SLA tahap 1 yang diperoleh dan besar tagihan yang harus dibayarkan ke penyedia pada masing-masing dalam kontrak tersebut

![](../assets/img/061.png){ width="602" loading=lazy }

### Site { #site }

Untuk melihat detail kontrak pada masing-masing site

![](../assets/img/062.png){ width="602" loading=lazy }

| **Nama Kolom** | **Keterangan** |
|---|---|
| Name | Nama Site |
| Harga Perbulan | Total harga yang harus dibayarkan ketika score SLA mencapai 100% |
| Tanggal Integrasi Real | Tanggal integrasi berdasarkan realita di lapangan |
| Tanggal Integrasi Kontrak | Tanggal integrasi berdasarkan ketentuan di dalam kontrak |
| On Air BTS | Tanggal On Air BTS |
| Tanggal Mulai Layanan | Tanggal site mulai memberikan layanan internet berdasarkan ketentuan di dalam kontrak |
| Tanggal Akhir Layanan | Tanggal site berakhir memberikan layanan internet berdasarkan ketentuan di dalam kontrak |

## Import Contract { #import-contract }

Berfungsi sebagai site contract master yang berguna untuk update atau menambahkan Kontrak baru pada masing-masing site. Ketika ada Kontrak baru maka wajib menambahkan pada setiap site.

Langkah-langkah penggunaan site contract master

- Sebelum menambahkan atau update, wajib download template site contract master, supaya data yang di update merupakan data terbaru.
- Setelah itu ada beberapa hal yang bisa dilakukan dengan ketentuan sebagai berikut
    - Menambahkan kontrak baru

Langkah-langkah yang harus dilakukan

    - Tambahkan Site ID sesuai dengan site yang sudah terdaftar sebelumnya. Tambahkan nomor kontrak terbaru berdasarkan site
    - Tambahkan Update Mark dengan value yes dan Delete = no
    - Tambahkan tanggal layanan sesuai dengan tanggal layanan kontrak
    - Tambahkan semua info kontrak yang tersedia sesuai dengan kontrak. Kemungkinan info lainnya akan sama seperti kontrak sebelumnya
    - Perlu di note kalau semua format text penambahan raw data harus sama seperti kontrak sebelumnya dan tidak ada kolom yang kosong

![](../assets/img/063.png){ width="602" loading=lazy }

    - Update tanggal layanan
        - Kalau update tanggal layanan hanya sebatas perubahan maka yang perlu dilakukan update tanggal dengan format yang sama dan update Update Mark menjadi yes.
        - Kalau tanggal layanan ada yang skip beberapa hari, maka format ditunjukkan pada gambar dibawah

![](../assets/img/064.png){ width="602" loading=lazy }

- Setelah semua perubahan sudah dilakukan pada template excel, maka dilanjutkan dengan upload file dan tunggu beberapa menit.
- Ketika semua log muncul periksa hal berikut
    - Apakah ada raw data yang error. Jika ada periksa raw tersebut pada excel berdasarkan posisi raw yang error dan lakukan perbaikan. Selanjutnya upload kembali.
    - Periksa semua perubahan yang dilakukan apakah sudah sesuai atau belum.
- Ketika semua log sudah aman, maka dilanjutkan dengan submit. Sistem akan memproses semua perubahan yang dilakukan dalam beberapa menit.
- Update master site contract akan trigger re-process pada perhitungan SLA tahap 1.
