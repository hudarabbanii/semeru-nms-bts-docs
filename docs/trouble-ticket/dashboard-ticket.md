# Dashboard Ticket

## Trouble Ticket { #trouble-ticket }

Menampilkan list data Trouble Ticket (TT) yang sedang open. Trouble Ticket digunakan untuk melaporkan kejadian/masalah yang sedang terjadi pada site. Beberapa ketentuan terkait Trouble Ticket:

- Pembuatan TT hanya dapat dilakukan dari menu dashboard dan menu site list.
- Masing-masing site hanya memiliki 1 TT yang sedang open.
- Ada 5 PIC yang bisa di assign ketika membuat TT yaitu Bakti, Bakti-Project, penyedia power, penyedia router, dan penyedia opsel. Khusus untuk penyedia opsel hanya bisa di assign ketika status site sedang up.
- Trouble Ticket menjadi syarat dalam penagihan SLA tahap 2.

![](../assets/img/163.png){ width="602" loading=lazy }

Detail Kolom

| **Nama Kolom** | **Keterangan** |
|---|---|
| Ticket Count | Menampilkan total tiket yang masih open |
| No Ticket | Menampilkan nomor Trouble Ticket yang terdiri dari 6 digit angka sebagai pembeda dengan Problem Ticket |
| Site ID | Unik ID site |
| Site Name | Nama site |
| VSAT | Penyedia router / vsat |
| TOPO | Penyedia power / topo |
| OPSEL | Penyedia opsel (operator seluler) |
| LC | Penyedia LC |
| Problem | Masalah terakhir yang di assign di tiket |
| Date Down | Tanggal pembuatan tiket |
| Aging | Umur atau lama tiket dibuat sampai sekarang/tutup |
| Ticket Status | Status proses tiket. Ada 3 tipe status tiket:<br>• **New** – menandakan tiket baru dibuat<br>• **In progress** – menandakan sudah adanya update log tiket<br>• **Propose closed** – menandakan adanya permintaan untuk menutup tiket |
| Site Status | Status site terakhir atau sekarang |
| Suspect/PIC | PIC terakhir yang bertanggung jawab |
| PIC Response Time | Durasi respon penyedia ketika ditunjuk sebagai PIC |
| Action | Fitur/button yang mengarah pada log masing-masing tiket |

Detail Button

| **Fitur/Button** | **Keterangan** |
|---|---|
| ![](../assets/img/164.png){ width="151" loading=lazy } | Digunakan untuk filter Trouble Ticket (TT) berdasarkan nomor tiket / unik ID site / nama site / penyedia router, power atau opsel |
| ![](../assets/img/165.png){ width="151" loading=lazy } | Digunakan untuk filter status tiket |
| ![](../assets/img/166.png){ width="152" loading=lazy } | Digunakan untuk filter PIC tiket terakhir yang diassign |
| ![](../assets/img/167.png){ width="152" loading=lazy } | Digunakan untuk filter masalah tiket terakhir yang diassign |
| ![](../assets/img/168.png){ width="152" loading=lazy } | Digunakan untuk filter status site terakhir yang diassign |
| ![](../assets/img/169.png){ width="91" loading=lazy } | Digunakan untuk download report Trouble Ticket yang sedang open. Report tiket yang ingin di download bisa di filter berdasarkan rentang tiket (open - close) |
| ![](../assets/img/170.png){ width="151" loading=lazy } | Digunakan untuk close lebih dari satu tiket. |

### Create Trouble Ticket { #create-trouble-ticket }

Proses pembuatan Trouble Ticket (TT) dapat dilakukan pada menu dashboard dan menu site list. Proses pembuatan tiket dapat dilakukan dengan melengkapi form yang sudah disediakan.

![](../assets/img/171.png){ width="305" loading=lazy }

| **Form** | **Keterangan** |
|---|---|
| Site ID | Unik ID |
| Site Name | Nama site |
| Penyedia VSAT | Penyedia perangkat router |
| Penyedia TOPO | Penyedia perangkat power |
| PIC | Penyedia yang diduga bertanggung jawab. Penyedia opsel dapat dijadikan sebagai PIC ketika status site up |
| Note | Catatan ketika melaporkan site |
| Problem Category | Kategori masalah yang terjadi pada site |
| Problem | Masalah yang terjadi pada site |
| File | File lampiran yang bisa diupload multi item |

### Bulk Close Ticket { #bulk-close-ticket }

![](../assets/img/172.png){ width="602" loading=lazy }

Langkah-langkah dalam menggunakan fitur bulk close ticket:

- Download list tiket dengan status terakhir proposed close dengan klik button **Export Trouble Ticket**.
- Pilih beberapa/semua tiket yang ingin di close dan cek PIC, problem dan note masing-masing tiket.
- Setelah itu upload file yang sudah di ekspor pada form pilih excel dan process import.
- Setelah proses import selesai maka akan muncul detail tiket yang berhasil di close.

![](../assets/img/173.png){ width="559" loading=lazy }

Detail Kolom Task Report:

| **Nama Kolom** | **Keterangan** |
|---|---|
| Request ID | ID generate otomatis sebagai penanda process bulking |
| Date Created | Tanggal melakukan bulking |
| Submitted By | User yang melakukan bulking |
| Status | Status bulking. Ada 2 jenis status bulking:<br>• Success – menandakan semua tiket berhasil di close<br>• Error – menandakan ada beberapa tiket yang gagal di close |
| Ticket Processed | List nomor tiket yang berhasil di close |
| Ticket Unprocessed | List nomor tiket yang gagal di close |

### Detail Ticket { #detail-ticket }

Detail tiket dapat dilihat dengan klik button **See Detail** pada kolom action. Setelah diklik maka akan memunculkan beberapa fitur:

#### Trouble Ticket Logs { #trouble-ticket-logs }

Menampilkan log aktivitas/progres tiket dalam menangani permasalahan yang terjadi pada site. ![](../assets/img/174.png){ width="602" loading=lazy }

| **Nama Row** | **Keterangan** |
|---|---|
| Creator | User yang melakukan update tiket |
| Date Created | Tanggal melakukan update tiket |
| Company | Penyedia yang melakukan update tiket |
| PIC | Penyedia yang bertanggung jawab dalam melakukan perbaikan pada site |
| Site Status | Status site ketika update tiket |
| Target OnAir/OnSIte | Tanggal target permasalahan pada site bisa teratasi |
| On Air | Tanggal permasalahan pada site bisa teratasi |
| Problem | Permasalahan yang sedang terjadi pada site |
| Note | Catatan ketika update tiket |
| Show File | Menampilkan file yang upload ketika update tiket |

Fitur-fitur pada log Trouble Ticket:

- **Close Ticket**

Digunakan untuk menutup tiket karena permasalahan yang terjadi pada site sudah teratasi. Penutupan tiket hanya dapat dilakukan oleh user PMU. Proses penutupan tiket harus melengkapi form yang sudah disediakan ketika klik button **Close Ticket**:

![](../assets/img/175.png){ width="370" loading=lazy }

- **Update Trouble Ticket**

Digunakan untuk update tiket. Proses update tiket harus melengkapi form yang sudah disediakan ketika klik button **Update Trouble Ticket**.

![](../assets/img/176.png){ width="373" loading=lazy }

#### Site Information { #site-information }

Menampilkan info detail site dari tiket tersebut.

![](../assets/img/177.png){ width="602" loading=lazy }

#### Site Status History { #site-status-history }

Menampilkan history status site ketika tiket pertama kali dibuat.

![](../assets/img/178.png){ width="602" loading=lazy }

#### Trouble Ticket History { #trouble-ticket-history }

Menampilkan history tiket yang pernah dibuat pada site tersebut.

![](../assets/img/179.png){ width="602" loading=lazy }

| **Nama Kolom** | **Keterangan** |
|---|---|
| No Ticket | Nomor tiket |
| Site ID | Unik ID site |
| Site Name | Nama site |
| Status | Status terakhir tiket |
| Date Created | Tanggal tiket dibuat |
| Date Closed | Tanggal tiket ditutup |
| Action | Untuk melihat detail log aktivitas tiket |

#### Journal { #journal }

Menampilkan history alasan site ketika dalam keadaan off.

![](../assets/img/180.png){ width="602" loading=lazy }

Journal dapat di update ketika klik button **Update Journal** dan mengisi alasan site off.

## Problem Ticket { #problem-ticket }

Menampilkan list Problem Ticket (PT) yang sedang open. Problem Ticket digunakan untuk melaporkan masalah secara umum dan belum tentu menyebabkan site down.

Perbedaan Problem Ticket dengan Trouble Ticket:

- Pada Trouble Ticket, 1 site hanya memiliki 1 TT yang sedang open sedangkan pada PT bisa lebih dari 1.
- Problem Ticket tidak menjadi syarat pada penagihan SLA.
- Pembuatan PT hanya dapat dilakukan pada menu submenu/tab Problem Ticket.

![](../assets/img/181.png){ width="602" loading=lazy }

Detail Kolom

| **Nama Kolom** | **Keterangan** |
|---|---|
| Ticket Count | Menampilkan total tiket yang masih open |
| No Ticket | Menampilkan nomor Problem Ticket yang terdiri dari 7 digit angka sebagai pembeda dengan Trouble Ticket |
| Site ID | Unik ID site |
| Site Name | Nama site |
| VSAT | Penyedia router / vsat |
| TOPO | Penyedia power / topo |
| OPSEL | Penyedia opsel (operator seluler) |
| LC | Penyedia LC |
| Problem | Masalah terakhir yang di assign di tiket |
| Date Down | Tanggal pembuatan tiket |
| Aging | Umur atau lama tiket dibuat sampai sekarang/tutup |
| Ticket Status | Status proses tiket. Ada 3 tipe status tiket:<br>• **New** – menandakan tiket baru dibuat<br>• **In progress** – menandakan sudah adanya update log tiket<br>• **Propose closed** – menandakan adanya permintaan untuk menutup tiket |
| Site Status | Status site terakhir atau sekarang |
| Suspect/PIC | PIC terakhir yang bertanggung jawab |
| PIC Response Time | Durasi respon penyedia ketika ditunjuk sebagai PIC |
| Action | Fitur/button yang mengarah pada log masing-masing tiket |

Detail Button

| **Fitur/Button** | **Keterangan** |
|---|---|
| ![](../assets/img/182.png){ width="150" loading=lazy } | Digunakan untuk filter Problem Ticket (PT) berdasarkan nomor tiket / unik ID site / nama site / penyedia router, power atau opsel |
| ![](../assets/img/183.png){ width="150" loading=lazy } | Digunakan untuk filter status tiket |
| ![](../assets/img/184.png){ width="149" loading=lazy } | Digunakan untuk filter PIC tiket terakhir yang diassign |
| ![](../assets/img/185.png){ width="150" loading=lazy } | Digunakan untuk filter masalah tiket terakhir yang diassign |
| ![](../assets/img/186.png){ width="148" loading=lazy } | Digunakan untuk filter status site terakhir yang diassign |
| ![](../assets/img/187.png){ width="95" loading=lazy } | Digunakan untuk download report Problem Ticket yang sedang open. Report tiket yang ingin di download bisa di filter berdasarkan rentang tiket (open - close) |
| ![](../assets/img/188.png){ width="101" loading=lazy } | Digunakan untuk membuat problem ticket |

### Create Problem Ticket { #create-problem-ticket }

Pembuatan Problem Ticket dapat dilakukan dengan klik button Add New dan melengkapi form yang sudah disediakan.

![](../assets/img/189.png){ width="602" loading=lazy }

| **Form** | **Keterangan** |
|---|---|
| Site | Unik ID dan nama site yang berkaitan |
| PIC | Penyedia yang diduga bertanggung jawab |
| Note | Catatan ketika melaporkan site |
| Problem Category | Kategori masalah yang terjadi pada site |
| Problem | Masalah yang terjadi pada site |
| File | File lampiran yang bisa diupload multi item |

### Detail Ticket { #detail-ticket }

#### Problem Ticket Logs { #problem-ticket-logs }

Menampilkan log aktivitas/progres tiket dalam menangani permasalahan yang terjadi pada site.

![](../assets/img/190.png){ width="602" loading=lazy }

| **Nama Row** | **Keterangan** |
|---|---|
| Creator | User yang melakukan update tiket |
| Date Created | Tanggal melakukan update tiket |
| Company | Penyedia yang melakukan update tiket |
| PIC | Penyedia yang bertanggung jawab dalam melakukan perbaikan pada site |
| Site Status | Status site ketika update tiket |
| Target OnAir/OnSIte | Tanggal target permasalahan pada site bisa teratasi |
| On Air | Tanggal permasalahan pada site bisa teratasi |
| Problem | Permasalahan yang sedang terjadi pada site |
| Note | Catatan ketika update tiket |
| Show File | Menampilkan file yang upload ketika update tiket |

Fitur-fitur pada log Problem Ticket:

- **Close Ticket**

Digunakan untuk menutup tiket karena permasalahan yang terjadi pada site sudah teratasi. Penutupan tiket hanya dapat dilakukan oleh user PMU. Proses penutupan tiket harus melengkapi form yang sudah disediakan ketika klik button **Close Ticket**:

![](../assets/img/191.png){ width="334" loading=lazy }

- **Update Problem Ticket**

Digunakan untuk update tiket. Proses update tiket harus melengkapi form yang sudah disediakan ketika klik button **Update Problem Ticket**.

![](../assets/img/192.png){ width="332" loading=lazy }

#### Site Information { #site-information }

Menampilkan info detail site dari tiket tersebut.

![](../assets/img/193.png){ width="602" loading=lazy }

#### Problem Ticket History { #problem-ticket-history }

Menampilkan history tiket yang pernah dibuat pada site tersebut.

![](../assets/img/194.png){ width="602" loading=lazy }

| **Nama Kolom** | **Keterangan** |
|---|---|
| No Ticket | Nomor tiket |
| Site ID | Unik ID site |
| Site Name | Nama site |
| Status | Status terakhir tiket |
| Date Created | Tanggal tiket dibuat |
| Date Closed | Tanggal tiket ditutup |
| Action | Untuk melihat detail log aktivitas tiket |
