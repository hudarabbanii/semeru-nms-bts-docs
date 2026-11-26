# SLA 3 Unknown

Digunakan untuk melakukan penagihan pada data unknown. SLA tahap 3 dilakukan pada source data PRTG, sedangkan sekarang sudah tidak digunakan lagi karena tidak adanya data unknown pada source data Zabbix.

![](../assets/img/074.png){ width="602" loading=lazy }

Proses perhitungan total unknown dan score SLA adalah:

- User penyedia akan upload file site yang punya data unknown beserta tanggal awal dan akhir penagihan.
- Sebelum melakukan perhitungan sistem akan melakukan pengecekan pada SLA tahap 1 dan tahap 2. Jika jumlah SLA sudah melebihi threshold (95.5) maka sistem akan otomatis menolak pengajuan penagihan SLA tahap 2 (mengeluarkan total downtime = 0)
- Selanjutnya jika semua aman maka sistem akan melakukan perhitungan total unknown time dan score SLA tiap site sesuai dengan periode penagihan.
