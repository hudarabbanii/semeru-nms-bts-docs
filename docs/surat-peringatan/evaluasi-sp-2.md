# Evaluasi SP 2

Digunakan rekonsiliasi tahap ke-2 untuk site-site yang sudah rilis SP1. Rekonsiliasi 2 akan menentukan apakah penyedia site akan dapat SP2 atau tidak. Semua fitur pada Evaluasi SP 2 sama persis dengan fitur pada Evaluasi SP 1.

![](../assets/img/088.png){ width="602" loading=lazy }

| **Nama Kolom** | **Keterangan** |
|---|---|
| Site | Unik ID dan Nama site |
| Ticket | Total Trouble Ticket (TT) yang dimiliki site pada periode tersebut. Ketika total tiket di klik akan muncul detail masing-masing tiket |
| Period | Periode SP1 |
| Status | Status site hasil rekonsiliasi. Ada 2 status<br>• **Drop** – Hasil rekonsiliasi menyatakan bahwa penyedia site tersebut aman.<br>• **Continue** – Hasil rekonsiliasi menyatakan bahwa penyedia site bermasalah. |
| Type | Tipe penyedia<br>• **GS** – penyedia perangkat router<br>• **TOPO** – penyedia perangkat power |
| Provider | Penyedia power atau router |
| Contract Number | Nomor kontrak power dan router pada site |
| SLA Score | Skor SLA tahap 1 masing-masing penyedia router dan power sesuai dengan periode SLA dan bulan sebelumnya |
| SLA Perbaikan | Skor SLA selama sebulan sebelum SP1 dirilis |
| Action | Fitur untuk menentukan status penyedia site akan dapat SP2 atau tidak (drop or continue) |
