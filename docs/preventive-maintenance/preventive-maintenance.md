# Preventive Maintenance

Menampilkan data PM1 dan PM2 pada masing-masing site berdasarkan tahun yang dipilih.

![](../assets/img/101.png){ width="602" loading=lazy }

Detail Kolom

| **Nama Kolom** | **Keterangan** |
|---|---|
| Site Name | Nama site |
| Year | Tahun pelaksanaan PM |
| Provider | Penyedia perangkat pada site |
| Status PM1 | Status terakhir pada PM1<br>• Not Yet – Site belum di approved penyedia<br>• Approved Penyedia<br>• Approved PMU Power<br>• Approved PMU Tower<br>• Approved PMU Staff<br>• Approved Director<br>• Approved Bakti |
| Status Site PM1 | Digunakan untuk menentukan Status Site saat PM1 |
| Plan PM1 | Digunakan untuk menentukan tanggal pelaksanaan PM1 |
| PM1 | Fitur untuk download file PM1 yang sudah diupload penyedia |
| Status PM2 | Status terakhir pada PM2 |
| Status Site PM2 | Digunakan untuk menentukan Status Site saat PM2 |
| Plan PM2 | Digunakan untuk menentukan tanggal pelaksanaan PM2 |
| PM2 | Fitur untuk download file PM2 yang sudah diupload penyedia |
| Log | Untuk melihat log approval pada masing-masing tipe PM |
| Backup | Fitur untuk download file PM yang sudah dibackup |
| Action | Fitur untuk update status PM |

Detail Button

| **Fitur/Button** | **Keterangan** |
|---|---|
| ![](../assets/img/102.png){ width="125" loading=lazy } | Digunakan untuk filter data PM berdasarkan nama site |
| ![](../assets/img/103.png){ width="154" loading=lazy } | Digunakan untuk filter data PM berdasarkan tahun pelaksanaan |
| ![](../assets/img/104.png){ width="154" loading=lazy } | Digunakan untuk filter data PM berdasarkan penyedia perangkat pada site |
| ![](../assets/img/105.png){ width="155" loading=lazy } | Digunakan untuk filter data PM berdasarkan status terakhir |
| ![](../assets/img/106.png){ width="154" loading=lazy } | Digunakan untuk filter data PM berdasarkan tipe PM (PM1 atau PM2) |
| ![](../assets/img/107.png){ width="155" loading=lazy } | Digunakan untuk filter data PM berdasarkan site yang punya file backup atau tidak |
| ![](../assets/img/108.png){ width="87" loading=lazy } | Digunakan untuk upload file dengan status approved penyedia. Prosesnya dengan melengkapi form yang sudah disediakan dan biasanya dilakukan oleh user penyedia |
| ![](../assets/img/109.png){ width="98" loading=lazy } | Digunakan untuk update status PM secara berbarengan/banyak. Proses nya sama dengan melengkapi form yang sudah disediakan |
| ![](../assets/img/110.png){ width="92" loading=lazy } | Digunakan untuk update tanggal plan PM secara berbarengan/banyak. Prosesnya dengan upload file yang didapat dari download template |
| ![](../assets/img/111.png){ width="63" loading=lazy } | Digunakan untuk download file export dari data PM berdasarkan tahun pelaksanaan yang dipilih |

## Approval { #approval }

![](../assets/img/112.png){ width="471" loading=lazy }

!!! tip "Lebih mudah dengan video"
    Lihat [Video panduan](#video-panduan) di bagian bawah halaman ini untuk contoh proses approval PM dan approval jadwal PM.

- Proses approval pada masing-masing instansi sudah disesuaikan berdasarkan status PM sebelumnya dan proses approval nya hanya dapat dilakukan oleh user yang bersangkutan (atau user yang diberi hak akses).
- Urutan tahapan proses approval:
1. Approval Penyedia
    - Proses approval diawali dengan status **approval penyedia**. Status PM suatu site dapat di update menjadi **approved penyedia** ketika masing-masing penyedia sudah melakukan upload file pada site tersebut.
    - Proses ini hanya bisa dilakukan oleh user penyedia dengan klik button upload file dan melengkapi form yang sudah disediakan.
1. Approval PMU Tower / Power
    - Setelah status PM berubah menjadi **approved penyedia**, maka masing-masing PMU Tower dan PMU Power wajib melakukan approval.
    - Urutan approval PMU Tower dan PMU Power bebas
    - Jika approval baru dilakukan oleh PMU Tower maka status PM berubah menjadi **approved PMU Tower**, dan begitu sebaliknya jika approval baru dilakukan oleh PMU Power maka status PM berubah menjadi **approved PMU Power**
    - Jika kedua PMU sudah melakukan approval, maka status PM akan berubah menjadi **approved PMU Staff**
1. Approval Director
    - Proses approval director hanya dapat dilakukan ketika tahapan status PM sudah sampai pada approved PMU Staff.
    - Proses ini hanya dapat dilakukan oleh user director (atau user yang diberikan hak akses) dan status PM akan berubah menjadi **approved Director**.
1. Approval Bakti
    - Proses approval bakti hanya dapat dilakukan ketika tahapan status PM sudah sampai pada approved Director.
    - Proses **approved Bakti** merupakan proses approval terakhir dan hanya dapat dilakukan oleh user bakti (atau user yang diberikan hak akses).
1. Rejected
    - Proses rejected dapat dilakukan oleh PMU Power atau PMU Tower atau Director atau Bakti.
    - Ketika suatu instansi melakukan rejected, maka status PM akan di reset ke awal (tanpa status), sehingga penyedia wajib melakukan upload file/dokumen.

- Proses approval dapat dilakukan secara single atau multi site.
    - Proses approval pada single site dapat dilakukan dengan klik button **Update PM Status** pada kolom action dan kemudian melengkapi form yang sudah disediakan.![](../assets/img/113.png){ width="292" loading=lazy }

Penjelasan:

- Tahapan pertama harus memilih tipe PM yang ingin di approved apakah PM1 atau PM2.
- Setelah itu wajib memilih status yang ingin diterapkan apakan approved atau rejected. Pilihan status sudah disesuaikan berdasarkan status PM terakhir (saat ini) dengan ketentuan:

| **Status Terakhir** | **Pilihan Approval** | **Pilihan Rejected** |
|---|---|---|
| Approved Penyedia | Approved PMU Power<br>Approved PMU Tower | Rejected PMU Power<br>Rejected PMU Tower |
| Approved PMU Power | Approved PMU Tower | Rejected PMU Tower |
| Approved PMU Tower | Approved PMU Power | Rejected PMU Tower |
| Approved PMU Staff | Approved Director | Rejected Director |
| Approved Director | Approved Bakti | Rejected Bakti |

- Setelah itu optional pada pemberian note dan klik submit untuk menyimpan perubahan status PM.
    - Proses approval pada multisite dapat dilakukan dengan klik button **Bulk Approval** dan kemudian melengkapi form yang sudah disediakan.

![](../assets/img/114.png){ width="525" loading=lazy }

Detail Form

| **Nama Fitur/Form** | **Keterangan** |
|---|---|
| Year | Memilih tahun PM |
| PM | Memilih tipe PM yang ingin di update (PM1 atau PM2) |
| Target Status | Memilih target status approval/rejected |
| Sites | Memilih spesifik site yang ingin di update |
| Note | Memberikan note pada PM ketika update status |

## Video panduan { #video-panduan }

### Approval PM

Contoh proses update status approval PM (± 45 detik).

<video controls preload="metadata" playsinline width="100%" src="../../assets/video/pm-approval.mp4"></video>

### Approval jadwal PM

Contoh proses approval jadwal (plan) PM (± 2,5 menit).

<video controls preload="metadata" playsinline width="100%" src="../../assets/video/pm-scheduling-approval.mp4"></video>
