# Contract Application

Menampilkan list dokumen penagihan (BA Verif) yang dibuat penyedia tiap bulan

![](../assets/img/034.png){ width="602" loading=lazy }

Detail Button

| **Fitur** | **Keterangan** |
|---|---|
| ![](../assets/img/035.png){ width="156" loading=lazy } | • Digunakan untuk filter list data dokumen penagihan berdasarkan nomor kontrak |
| ![](../assets/img/036.png){ width="159" loading=lazy } | • Digunakan untuk filter list data dokumen penagihan berdasarkan penyedia |
| ![](../assets/img/037.png){ width="160" loading=lazy } | • Digunakan untuk filter list data dokumen penagihan berdasarkan periode dokumen |
| ![](../assets/img/038.png){ width="162" loading=lazy } | • Digunakan untuk filter list data dokumen penagihan berdasarkan tahapan dokumen<br>• **Tahap 1** – penagihan SLA untuk data uptime<br>• **Tahap 2** – penagihan SLA untuk data downtime<br>• **Tahap 3** – penagihan SLA untuk data unknown |
| ![](../assets/img/039.png){ width="95" loading=lazy } | • Digunakan untuk download file (surat permohonan dokumen penagihan) yang di upload penyedia ketika membuat dokumen penagihan |
| ![](../assets/img/040.png){ width="162" loading=lazy } | • **Download Doc** – digunakan untuk download file dokumen penagihan<br>• **Upload Doc** – digunakan untuk upload file dokumen penagihan yang sudah di tanda tangan<br>• **Export Lampiran SLA** – digunakan untuk download file lampiran SLA (berisi list SLA pada masing-masing site) dalam bentuk excel |
| ![](../assets/img/041.png){ width="129" loading=lazy } | • Digunakan untuk download summary dokumen penagihan |
| ![](../assets/img/042.png){ width="89" loading=lazy } | • Digunakan untuk membuat dokumen penagihan |
| ![](../assets/img/043.png){ width="48" loading=lazy } | • Digunakan untuk edit dokumen penagihan |

Create Document

![](../assets/img/044.png){ width="602" loading=lazy }

Langkah-langkah membuat dokumen penagihan

- Klik button **Add New**
- Isi form data

| Isian | Keterangan |
|---|---|
| SLA Kontrak Type | Ada 3 tipe data dokumen<br>• **Tahap 1** – Penagihan tahap 1 merupakan sla dari data uptime selama periode tertentu. Data tahap 1 secara otomatis dihitung oleh sistem dengan ketentuan:<br>&nbsp;&nbsp;&nbsp;&nbsp;◦ Data dianggap down ketika ada 3 raw data down secara berturut-turut (value raw data sekarang, sebelum dan sesudah bernilai null/0/-1)<br>&nbsp;&nbsp;&nbsp;&nbsp;◦ Ketika score uptime > threshold (95.5) maka secara otomatis penagihannya menjadi 100%<br>• **Tahap 2** – Penagihan tahap 2 merupakan sla dari data downtime. SLA tahap 2 didapatkan dengan mengajukan permohon kalkulasi sla pake submenu SLA 2 Calculation dengan syarat<br>&nbsp;&nbsp;&nbsp;&nbsp;◦ Site yang ingin ditagihkan harus mempunyai ticket pada periode tersebut.<br>&nbsp;&nbsp;&nbsp;&nbsp;◦ Pengajuan akan dilakukan pengecekan oleh PMU (approve or not)<br>• **Tahap 3** – Penagihan tahap 3 merupakan sla dari data unknown. Penagihan tahap 3 dilakukan ketika source masih pakai PRTG. Untuk sekarang source sudah berubah ke zabbix dan kemungkinan penagihan tahap 3 sudah tidak dipakai dikarenakan ketika ada unknown pada source data zabbix kemungkinan ada anomali pada raw data dan harus dilakukan pengecekan. |
| Periode | Merupakan bulan yang ingin di generate dokumen penagihan |
| No Kontrak | Merupakan untuk kontrak yang ingin di generate dokumen penagihan |
| File Permohonan | Merupakan file permohonan untuk penagihan data sla |
| Tanggal Permohonan | Merupakan tanggal permohonan untuk penagihan data sla |
| Tanggal BA | Merupakan tanggal diterbitkannya dokumen penagihan. Jika tidak diisi otomatis akan sama dengan tanggal permohonan |
| Judul Kontrak | Merupakan judul kontrak pada dokumen penagihan |
| Nomor Surat Permohonan | Merupakan nomor surat yang dilampirkan pada dokumen penagihan |
| Select Site | Muncul ketika tipe sla yang dipilih hanya tahap untuk tahap 2 dan tahap 3. Digunakan untuk menentukan site-site mana aja yang ingin ditagihkan |

- Klik save untuk menyimpan info dokumen penagihan
- Selanjutnya sistem akan membuat dokumen penagihan berdasarkan form yang sudah diisi dan dokumen dalam bentuk pdf akan disimpan pada GCS.

Edit Document

Dilakukan ketika ingin generate kembali dokumen penagihan ketika adanya perubahan pada form data atau konten dokumen. Wajib dilakukan edit dokumen ketika adanya perubahan pada dokumen penagihan karena sistem hanya mengambil dokumen pdf pada GCS.

Langkah-langkah edit dokumen sama seperti membuat dokumen dan setiap form yang sudah diisi sebelumnya tidak perlu diisi kembali jika tidak ada perubahan. Namun ada 1 data yang wajib diisi kembali yaitu file permohonan (rekomendasi sebelum edit dokumen dianjurkan download file permohonan terlebih dahulu).

Export Document

Digunakan untuk download report list dokumen penagihan pada periode dan tahap sla tertentu.

![](../assets/img/045.png){ width="492" loading=lazy }

Ada 3 tipe file yang bisa di download

- **Export BA Verif** – digunakan untuk download semua dokumen penagihan pada periode tersebut. Output nya yaitu file dalam format zip.
- **Export Attachments** – digunakan untuk download semua file permohonan pada periode tersebut. Output nya yaitu file dalam format zip.
- **Export Summary** – digunakan untuk download info dokumen yang pernah ditagihkan pada periode tersebut. Output nya yaitu file dalam format excel.
