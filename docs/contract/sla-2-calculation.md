# SLA 2 Calculation

Berikut ini adalah flow dari SLA 2 Calculation:

![](../assets/img/065.png){ width="624" loading=lazy }

Jika gambar kurang jelas, silakan buka link berikut:

[:material-file-image: PMS NMS - Perhitungan SLA 2.jpg](https://drive.google.com/file/d/1QKvrMpcGJhlaee0-aLO-VA1oYYz2N8Ae/view?usp=drive_link)

Fitur ini digunakan untuk menghitung SLA downtime yang ingin ditagihkan. Sebelumnya melakukan pengajuan perhitungan SLA perlu dipastikan bahwa site yang ditagihkan pada periode tertentu wajib memiliki Trouble Ticket.

![](../assets/img/066.png){ width="602" loading=lazy }

Detail Kolom

| **Nama Kolom** | **Keterangan** |
|---|---|
| Site ID | Unik ID Site |
| Name | Nama Site |
| Penyedia | Penyedia perangkat Router/Power |
| Root Cause | Permasalahan yang terjadi pada site yang dilihat dari Trouble Ticket |
| Year Month | Periode SLA yang ingin ditagihkan |
| Status | Merupakan status Trouble Ticket pada site ketika melakukan pengajuan SLA Tahap 2. Ada beberapa status yang mungkin didapatkan:<br>• **OK** – Trouble Ticket dalam kondisi aman dan SLA secara langsung di kalkulasi<br>• **Can’t Claim** – Trouble Ticket tidak dapat ditagihkan karena:<br>&nbsp;&nbsp;&nbsp;&nbsp;◦ Tanggal yang ditagihkan di luar dari Trouble Ticket<br>&nbsp;&nbsp;&nbsp;&nbsp;◦ Permasalahan terjadi pada penyedia yang bersangkutan<br>• **Double Problem** – Permasalahan terjadi pada kedua penyedia Power dan Router sehingga PMU harus menentukan range tanggal yang bisa ditagihkan berdasarkan log ticket<br>• **Open TT** – Trouble Ticket masih open dan dalam progress menyelesaikan permasalahan sehingga PMU harus menentukan range tanggal yang bisa ditagihkan berdasarkan log ticket<br>• **Rejected** – PMU melakukan penolakan pada penagihan SLA Tahap 2 yang diajukan penyedia |
| Total Downtime | Total downtime yang bisa ditagihkan oleh penyedia. Maksimal downtime yang bisa ditagihkan yaitu 1209600 second (14 hari) |
| Score Tahap 2 | Score SLA yang bisa ditagihkan penyedia pada tahap 2 |
| Benchmark Status | Menampilkan status benchmark yang wajib diisi penyedia ketika ingin melakukan pengajuan SLA tahap 2. Benchmark merupakan rata-rata value Ping/LVD berdasarkan penyedia yang mengajukan Router/Power |
| Action | • **Delete** – Untuk menghapus pengajuan SLA tahap 2 yang sudah ditambahkan<br>• **Benchmark Log Score** – Untuk melihat score benchmark yang sudah ditambahkan penyedia<br>• **Revision or Drop** – Action ini hanya bisa dilakukan oleh PMU<br>&nbsp;&nbsp;&nbsp;&nbsp;◦ **Revision** – Untuk pengajuan revisi pada pengajuan SLA<br>&nbsp;&nbsp;&nbsp;&nbsp;◦ **Drop/Reject** – Untuk menolak pengajuan SLA tahap 2<br>• **Calculate** – Untuk menghitung total downtime dan score SLA pada pengajuan SLA oleh penyedia. Action ini hanya bisa dilakukan oleh PMU<br>• **Approve** – Untuk menyetujui total downtime dan score SLA hasil perhitungan. Ada 2 kali approve yaitu dari sisi penyedia dan PMU<br>• **Lock SLA** – Untuk mengunci score SLA sehingga masuk dalam dokumen penagihan. Jika PMU belum lock SLA pada site tersebut maka site tersebut tidak akan masuk dalam dokumen penagihan<br>• **Evidence** – Untuk melihat raw data hasil perhitungan total downtime dan score SLA |

Detail Button

| **Fitur/Button** | **Keterangan** |
|---|---|
| ![](../assets/img/067.png){ width="147" loading=lazy } | Digunakan untuk filter list SLA tahap 2 berdasarkan site (Site ID or Site Name) |
| ![](../assets/img/068.png){ width="147" loading=lazy } | Digunakan untuk filter list SLA tahap 2 berdasarkan periode pengajuan |
| ![](../assets/img/069.png){ width="148" loading=lazy } | Digunakan untuk filter list SLA tahap 2 berdasarkan penyedia yang mengajukan penagihan |
| ![](../assets/img/070.png){ width="78" loading=lazy } | Digunakan untuk membuat pengajuan penagihan SLA tahap 2 |
| ![](../assets/img/071.png){ width="72" loading=lazy } | Digunakan untuk download report list penagihan SLA tahap 2 |

**Pengajuan SLA Tahap 2**

Langkah-langkah membuat pengajuan SLA Tahap 2

- Klik button Add New, kemudian input data sesuai form yang sudah disediakan

![](../assets/img/072.png){ width="570" loading=lazy }

| Isian | Keterangan |
|---|---|
| Provider | Hanya muncul pada user group Admin. Digunakan untuk memilih penyedia yang melakukan pengajuan penagihan |
| Site | Memilih site yang ingin ditagihkan |
| Year & Month | Memilih periode penagihan |
| Start Date | Memilih tanggal awal penagihan. Maksimal tanggal yang boleh ditagihkan yaitu 3 bulan dari tanggal melakukan pengajuan |
| End Date | Memilih tanggal akhir pengajuan |

- Setelah itu form lengkap diisi, kemudian klik save dan akan muncul form benchmark yang wajib diisi.
    - Jika benchmark belum diisi maka pada table list SLA akan muncul status empty pada kolom benchmark status yang mengakibatkan SLA tidak bisa dikalkulasi.
    - Benchmark merupakan rata-rata per hari sensor Ping/LVD.
    - Ketika score benchmark kurang dari threshold maka downtime pada hari tersebut tidak dapat ditagihkan.
- Setelah form benchmark lengkap diisi berserta sudah upload file lalu klik save.

Perhitungan SLA Tahap 2

Proses perhitungan SLA hanya bisa dilakukan oleh user yang mempunyai hak akses seperti PMU, Admin.

Proses perhitungan SLA berbeda tergantung status

- Status **OK** – Sistem secara otomatis akan melakukan perhitungan tanpa adanya action tambahan karena semuanya aman.
- Status **Double Problem** dan **Open TT** – PMU wajib memilih range tanggal dari log Trouble Ticket yang bisa ditagihkan oleh penyedia. Kalau proses ini belum dilakukan maka proses perhitungan SLA juga tidak bisa dilakukan.

Beberapa ketentuan pada perhitungan SLA

- Sebelum melakukan perhitungan sistem akan melakukan pengecekan pada SLA tahap 1. Jika score SLA sudah melebihi threshold (95.5) maka sistem akan otomatis menolak pengajuan penagihan SLA tahap 2 (mengeluarkan total downtime = 0).
- Tanggal awal penagihan merupakan tanggal yang paling besar antar tanggal open TT dan tanggal awal inputan user.
- Tanggal akhir penagihan merupakan tanggal yang paling kecil antara tanggal close TT dan tanggal akhir inputan user.
- Ketika site down pada tanggal awal penagihan, maka tanggal awal penagihan akan mundur sampai ketemu status up.
- Ketika Trouble Ticket lebih dari satu pada site di periode tersebut maka akan diambil satu TT dengan total downtime terbesar.
- Maksimal total downtime yang dapat ditagihkan yaitu 14 hari (1209600 second).
