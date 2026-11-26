# Evaluasi SP 1

Digunakan untuk rekonsiliasi pada site dengan score SLA tahap 1 rendah. Rekonsiliasi merupakan proses peninjauan untuk masing-masing penyedia pada site tersebut apakah mendapatkan surat peringatan 1 (SP1) atau tidak. Proses ini akan dilakukan oleh PMU bersama dengan penyedia.

![](../assets/img/078.png){ width="602" loading=lazy }

Site yang masuk kedalam proses rekonsiliasi ketika score SLA tahap 1 pada periode bersangkutan < 70% atau 2 bulan berturut-turut < 75%. Misal site MERASA masuk dalam proses rekonsiliasi periode agustus 2023 karna score SLA tahap 1 pada bulan agustus < 70%.

Detail Kolom

| **Nama Kolom** | **Keterangan** |
|---|---|
| Site | Unik ID dan Nama site |
| Ticket | Total Trouble Ticket (TT) yang dimiliki site pada periode tersebut. Ketika total tiket di klik akan muncul detail masing-masing tiket |
| Period | Periode SLA tahap 1 |
| Status | Status site hasil rekonsiliasi. Ada 2 status<br>• **Drop** – Hasil rekonsiliasi menyatakan bahwa penyedia site tersebut aman.<br>• **Continue** – Hasil rekonsiliasi menyatakan bahwa penyedia site bermasalah dan harus dinyatakan penyedia yang bermasalah. |
| Suspect | Penyedia yang bersalah yang mengakibatkan score SLA rendah |
| Provider | Penyedia power dan router pada site |
| Contract Number | Nomor kontrak power dan router pada site |
| SLA Score | Skor SLA tahap 1 masing-masing penyedia router dan power sesuai dengan periode SLA dan bulan sebelumnya |
| Action | Fitur untuk menentukan status site (drop or continue) dan penyedia yang bersalah |

Detail Button

| **Fitur/Button** | **Keterangan** |
|---|---|
| ![](../assets/img/079.png){ width="135" loading=lazy } | Digunakan untuk filter data berdasarkan unik ID dan nama site |
| ![](../assets/img/080.png){ width="137" loading=lazy } | Digunakan untuk filter data site berdasarkan bulan/periode |
| ![](../assets/img/081.png){ width="140" loading=lazy } | Digunakan untuk filter data berdasarkan status rekon<br>• **Drop** – penyedia site tidak bersalah<br>• **Continue** – penyedia site bersalah<br>• **Waiting** – belum menentukan status site |
| ![](../assets/img/082.png){ width="142" loading=lazy } | Digunakan untuk filter data berdasarkan penyedia perangkat |
| ![](../assets/img/083.png){ width="102" loading=lazy } | Digunakan untuk update status rekon secara banyak |
| ![](../assets/img/084.png){ width="63" loading=lazy } | Digunakan untuk export list data pada rekon 1 beserta status dan suspect yang sudah ditentukan |

Bulking Status

Langkah-langkah melakukan bulking status:

1. Download file template rekon 1. File digunakan untuk export list site data rekon 1.

![](../assets/img/085.png){ width="298" loading=lazy }

Start month dan end month digunakan untuk memilih periode yang status site nya ingin di update. Setelah diproses file template dapat di download pada action di request list dengan tipe export.

1. Setelah itu lengkapi suspect dan note masing-masing site.

![](../assets/img/086.png){ width="499" loading=lazy }

- Kolom yang harus dilengkapi ada 2 yaitu suspect dan note.
    - Kolom suspect berguna untuk menentukan status dan suspect masing-masing site. Ketika kedua penyedia perangkat dijadikan suspect maka harus diisi dengan **gs,topo.**
    - Kolom note berguna untuk memberikan keterangan pada masing-masing status/suspect. Ketika suspect nya multiple maka note harus dipisahkan dengan koma.
- Kolom SP Running berguna untuk melihat status SP pada site tersebut apakah sudah rilis atau belum. Jika belum rilis maka penyedia tersebut tidak bisa dijadikan suspect.

1. Setelah semua data dalam file excel dilengkapi, selanjutnya upload file tersebut dan sistem akan memproses semua status yang sudah ditambahkan. Info total site yang sukses dan gagal di update ditampilkan pada request list tipe import.

![](../assets/img/087.png){ width="602" loading=lazy }
