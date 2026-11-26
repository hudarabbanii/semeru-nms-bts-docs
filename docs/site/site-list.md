# Site List

Menampilkan detail site, sensor dalam site, dan beberapa report yang bisa di download. Site Tree digunakan untuk memilih site yang ingin di monitoring.

![](../assets/img/126.png){ width="602" loading=lazy }

## Monitoring Site { #monitoring-site }

Hanya satu site yang bisa dimonitoring dengan memilih site pada bagian site tree.

![](../assets/img/127.png){ width="602" loading=lazy }

Warna lingkaran disamping nama site pada kolom site tree melambangkan status site. Status site diambil dari status sensor ping pada perangkat router. Ada 2 warna status yaitu merah melambangkan status site sedang down dan hijau melambangkan status site sedang up.

### On/Off Site { #on-off-site }

Digunakan untuk mematikan / menghidupkan site yang sedang relokasi.

- Ketika sedang relokasi tapi kondisi site tidak dimatikan maka site tersebut akan terhitung pada dokumen penagihan tahap 1.
- Ketika sedang relokasi dan site dimatikan maka site akan terhitung relokasi dan tidak masuk pada dokumen penagihan tahap 1.

### On/Off Penyedia { #on-off-penyedia }

Digunakan untuk mematikan/menghidupkan status kontrak penyedia pada site yang sedang relokasi.

- Ketika suatu site sedang relokasi dan site dimatikan, maka secara otomatis status penyedia akan berubah menjadi off. Status ini akan berdampak pada dokumen penagihan dimana site pada kontrak yang terdampak akan berubah menjadi relocation.
- Ketika site sudah selesai relokasi maka user yang menghidupkan site wajib memilih penyedia mana yang sudah nyala (on), apakah kedua penyedia topo dan gs atau salah satu aja.
- Proses on/off pada penyedia juga dapat dilakukan tapi hanya berlaku untuk 1 penyedia saja, penyedia gs atau topo. Ketika kedua penyedia dinyatakan mati (off) maka proses switch nya wajib dilakukan dari button on/off site.

### Trouble Ticket { #trouble-ticket }

Digunakan untuk membuat Trouble Ticket (TT) ketika site tersebut sedang bermasalah.

![](../assets/img/128.png){ width="420" loading=lazy }

| **Nama Form** | **Keterangan** |
|---|---|
| Site ID | Unik ID |
| Site Name | Nama site |
| Penyedia VSAT | Penyedia perangkat router |
| Penyedia TOPO | Penyedia perangkat power |
| PIC | Penyedia yang diduga bertanggung jawab |
| Note | Catatan ketika melaporkan site |
| Problem Category | Kategori masalah yang terjadi pada site |
| Problem | Masalah yang terjadi pada site |
| File | File lampiran yang bisa diupload multi item |

### Sensor { #sensor }

Digunakan untuk monitoring sensor-sensor yang terdapat pada site. Warna lingkaran disamping nama perangkat melambangkan status perangkat. Ada 2 warna status yaitu merah melambangkan status perangkat sedang down dan hijau melambangkan status perangkat sedang up.

Ada 3 perangkat yang dimonitor pada site yaitu:

- Perangkat Router – yang bertanggung jawab yaitu penyedia router/vsat

![](../assets/img/129.png){ width="411" loading=lazy }

Status perangkat router diambil dari status sensor latency/ping.

- Perangkat Power – yang bertanggung jawab yaitu penyedia power/topo![](../assets/img/130.png){ width="415" loading=lazy }

Status perangkat router diambil dari status sensor LVD.

- Perangkat Modem – yang bertanggung jawab yaitu penyedia LC

![](../assets/img/131.png){ width="416" loading=lazy }

### Grafik { #grafik }

Digunakan untuk melihat pergerakan raw data berdasarkan sensor dan tanggal yang dipilih.

![](../assets/img/132.png){ width="602" loading=lazy }

Fitur-fitur yang harus dipilih untuk memunculkan grafik

- **Sensor** – digunakan untuk memilih sensor yang ingin ditampilkan. Jika hanya memilih sensor 1 maka grafik yang muncul hanya 1 raw data dari sensor yang dipilih. Jika sensor 2 dipilih berbarengan sama sensor 1 maka dalam 1 grafik akan muncul 2 raw data.
    - Hanya memilih sensor 1

![](../assets/img/133.png){ width="468" loading=lazy }

    - Memilih sensor 1 dan 2

![](../assets/img/134.png){ width="468" loading=lazy }

- **Date** – digunakan untuk memilih range data yang ingin ditampilkan. Data yang muncul dari start date hingga end date yang dipilih.
- **Jenis Score** – digunakan untuk memilih score SLA yang akan tampil ketika memilih sensor Latency/Ping or LVD VSAT. Ada 2 jenis score:
    - Penagihan – score SLA yang muncul yaitu rata-rata score SLA selama sebulan dari range tanggal yang dipilih.

![](../assets/img/135.png){ width="470" loading=lazy }

    - Operation – score SLA yang muncul yaitu rata-rata score SLA selama hari berjalan berdasarkan range tanggal yang dipilih.

![](../assets/img/136.png){ width="473" loading=lazy }

### Site Information { #site-information }

Menampilkan informasi detail berdasarkan site yang dipilih.

![](../assets/img/137.png){ width="602" loading=lazy }

### Status History { #status-history }

Menampilkan log status site berdasarkan range tanggal yang dipilih. Secara default tanpa memilih range tanggal akan memunculkan log status site selama 2 hari terakhir.

![](../assets/img/138.png){ width="602" loading=lazy }

### Active TT/PT { #active-tt-pt }

Menampilkan log terakhir Trouble Ticket dan Problem Ticket yang sedang aktif dari site yang dipilih.

![](../assets/img/139.png){ width="602" loading=lazy }

### Modem Alarm Statecode { #modem-alarm-statecode }

Menampilkan log history sensor state code berdasarkan range tanggal yang dipilih. Sensor Statecode merupakan suatu kode atau angka yang digunakan untuk menggambarkan status atau kondisi dari suatu sensor. Kode ini digunakan untuk mengindikasikan apakah sensor tersebut dalam keadaan normal, mengalami masalah, atau mengukur kondisi tertentu.

Ketika range tanggal tidak dipilih secara default akan memunculkan log history data selama 7 hari terakhir.

![](../assets/img/140.png){ width="602" loading=lazy }

## Performance Degraded { #performance-degraded }

Menampilkan list site dengan performance yang menurun berdasarkan beberapa kriteria dari range tanggal yang dipilih (secara default menampilkan data 7 hari terakhir).

![](../assets/img/141.png){ width="602" loading=lazy }

Kriteria penentuan performance degraded yaitu:

- **SQF** – value min <= 125 dan value max > 145. Note threshold kadang berbeda tiap beam.
- **EsNo Uplink** – value min <= 127.1 dan value max > 145.1. Note threshold kadang berbeda tiap beam.
- **Stream Error Rate** – value min > 5. Threshold semua site sama.
- **Transmitted Trajectory Rate** – value max < 212. Threshold semua site sama.

Sensor yang bermasalah ditandai dengan kotak dengan background warna merah pada masing-masing sensor. Kotak dengan background warna hitam menandai sensor aman dan diuar kriteria. Ketika kotak merah/hitam diklik akan memunculkan grafik history raw data sensor.

![](../assets/img/142.png){ width="602" loading=lazy }

Tab Export Performance Degraded berguna untuk download data list site yang masuk dalam kriteria Performance Degraded. Ketika range tanggal tidak dipilih secara default akan download data list site berdasarkan data historis 7 hari terakhir.

![](../assets/img/143.png){ width="602" loading=lazy }

## Zero Traffic Site { #zero-traffic-site }

Menampilkan data list site dengan sensor traffic zero/kosong secara berturut-turut berdasarkan sensor traffic (secara default sensor traffic bts) dan range tanggal yang dipilih (secara default 2 hari terakhir).

![](../assets/img/144.png){ width="602" loading=lazy }

Detail Kolom

| **Nama Kolom** | **Keterangan** |
|---|---|
| Ticket Number | Nomor tiket yang sedang aktif |
| Site ID | Unik ID site |
| Name | Nama site |
| Sensor Type | Tipe sensor yang sedang dilakukan pengecekan. Misal tipe sensor yang muncul yaitu Traffic BTS menandakan bahwa sensor traffic BTS bernilai zero/kosong secara berturut-turut |
| Provider GS | Penyedia router |
| Provider TOPO | Penyedia Topo |
| Opsel | Penyedia Opsel |
| Remark Traffic BTS | Catatan pada sensor traffic BTS. Ditambahkan pada site master. |

## Report/Export { #report-export }

### Export Sensor { #export-sensor }

Digunakan untuk download raw rata-rata dari data sensor yang dipilih untuk semua/beberapa site berdasarkan granularity dan range tanggal.

![](../assets/img/145.png){ width="602" loading=lazy }

Perlu dicatat bahwa data yang ingin di export terbatas dikarenakan keterbatasan row pada file excel.

Detail Form

| Isian | Keterangan |
|---|---|
| Select Sites | Digunakan untuk memilih site yang ingin di export |
| Select Granularity | Digunakan untuk memilih rata-rata data sensor berdasarkan granularity. Ada 8 granularity yang bisa dipilih:<br>• 15 Minute – Menampilkan rata-rata sensor per 15 menit<br>• 1 Hour – Menampilkan rata-rata sensor per 1 jam<br>• 1 Day – Menampilkan rata-rata sensor per 1 hari<br>• 1 Week – Menampilkan rata-rata sensor per 1 minggu<br>• 1 Month – Menampilkan rata-rata sensor per 1 bulan<br>• 3 Month – Menampilkan rata-rata sensor per 3 bulan<br>• 6 Month – Menampilkan rata-rata sensor per 6 bulan<br>• 1 Year – Menampilkan rata-rata sensor per 1 tahun |
| Select Range | Digunakan untuk memilih range tanggal yang ingin di export |
| Exported Columns | Digunakan untuk memilih kolom yang ingin di export |

Detail Kolom

| **Nama Kolom** | **Keterangan** |
|---|---|
| Request ID | Task ID di sistem terhadap request file export |
| Data Created | Tanggal request file export |
| Data Finished | Tanggal request file export selesai di proses |
| Status | Status file export setelah diproses |
| Action | Fitur untuk download file export |

### Export Threshold { #export-threshold }

Digunakan untuk download total row masing-masing sensor pada setiap site dengan value diluar threshold. Ketentuan masing-masing sensor sebagai berikut:

- Sensor Ping/Latency > 700 ms
- Sensor packet loss > 10%
- Sensor LVD VSAT < 47 V

![](../assets/img/146.png){ width="602" loading=lazy }

### Export { #export }

#### Sensor Summary { #sensor-summary }

Digunakan untuk download summary rata-rata sensor dan score SLA penagihan untuk semua site berdasarkan granularity dan range tanggal yang dipilih.

![](../assets/img/147.png){ width="602" loading=lazy }

Detail Form

Form download file site sensor summary terbagi menjadi 2 berdasarkan jenis score:

- **Penagihan** – Menampilkan score uptime, downtime, unknown time selama sebulan (berdasarkan bulan yang dipilih) pada masing-masing perangkat router dan power yang akan ditagihkan. Jumlah sensor yang ditampilkan pada file ini lebih sedikit dibandingkan operation.
- **Operation** –Menampilkan score uptime, downtime, unknown time berjalan (berdasarkan granularity dan tanggal yang dipilih) pada masing-masing perangkat router dan power. Site dan sensor lebih fleksibel berdasarkan site atau sensor yang ingin ditampilkan. Beberapa form pada jenis score operation:
    - **Export Method** – Ada 2 tipe export method yaitu aggregation dan granularity:
        - Aggregation – Menampilkan rata-rata data masing-masing sensor per hari
        - Granularity – Menampilkan rata-rata data berdasarkan granularity yang pilih:
            - 15 Minute – Menampilkan rata-rata value per 15 menit
            - 1 Hour – Menampilkan rata-rata value per 1 jam
            - 1 Day – Menampilkan rata-rata value per 1 hari
            - 1 Week – Menampilkan rata-rata value per 1 minggu
            - 1 Month – Menampilkan rata-rata value per 1 bulan
            - 3 Month – Menampilkan rata-rata value per 3 bulan
            - 6 Month – Menampilkan rata-rata value per 6 bulan
            - 1 Year – Menampilkan rata-rata value per 1 tahun
    - **Select sites** – Memilih site mana aja yang ingin di export data nya
    - **Select range** – Memilih range tanggal data. Range tanggal akan berubah berdasarkan granularity yang dipilih.
    - **Select Exported Column** – Memilih sensor mana aja yang ingin di export datanya

#### Usage Category { #usage-category }

Digunakan downloads data usage category traffic vsat masing-masing site. Ketentuan usage category traffic vsat yaitu:

| Isian | Keterangan |
|---|---|
| LOW | Persentase raw value dibagi bandwidth <= 30 |
| NORMAL | Persentase raw value dibagi bandwidth > 30 dan <= 80 |
| HIGH | Persentase raw value dibagi bandwidth > 80 |

Bandwidth merupakan penjumlahan dari downlink capacity dan uplink capacity. Untuk usage category HIGH akan ditampilkan duration kejadian.

![](../assets/img/148.png){ width="602" loading=lazy }

### Export Site Down { #export-site-down }

#### SNMP Problem { #snmp-problem }

Digunakan untuk download data site dengan current status router (sensor latency/ping) up dan status power (sensor lvd) down.

![](../assets/img/149.png){ width="602" loading=lazy }

#### LVD { #lvd }

Digunakan download data site dengan value sensor LVD dibawah threshold (kemungkinan threshold berbeda tiap site, terdapat pada site master) pada range tanggal yang dipilih.

![](../assets/img/150.png){ width="602" loading=lazy }

#### VSAT Down { #vsat-down }

Digunakan untuk download data site dengan current status router (sensor latency/ping) down.

![](../assets/img/151.png){ width="602" loading=lazy }

#### Repetitive { #repetitive }

Digunakan untuk download data site dengan status router (sensor latency/ping) down dalam range tanggal yang dipilih beserta durasi downtime setiap kejadian.

![](../assets/img/152.png){ width="602" loading=lazy }

#### Repetitive Summary { #repetitive-summary }

Digunakan untuk download data site dengan status router (sensor latency/ping) down dalam range tanggal yang dipilih beserta total durasi downtime.

![](../assets/img/153.png){ width="602" loading=lazy }

#### Zero Traffic { #zero-traffic }

Digunakan untuk download data site dengan rata-rata traffic vsat (modem) atau rata-rata traffic bts selama 12 jam terakhir kurang dari 10 Mbps atau kosong.

![](../assets/img/154.png){ width="602" loading=lazy }

#### Gamas { #gamas }

Digunakan untuk download report data gamas. Gamas terjadi ketika total site yang down per beam lebih besar dari 5 dan persentase total site down per beam atau per LC lebih dari 80%.

![](../assets/img/155.png){ width="602" loading=lazy }

Ada 2 tipe report gamas yang bisa di download:

- Event – menampilkan detail data gamas per beam (berisi waktu kejadian, durasi dan info beam)
- Site List – menampilkan detail site yang terdampak karena gamas

#### Sensor Problem { #sensor-problem }

Digunakan untuk download data-data sensor power yang lebih kecil dari threshold.

![](../assets/img/156.png){ width="602" loading=lazy }

Ada 5 tipe sensor yang dapat dipilih:

- LVD 1
- LVD 2
- VSAT Current
- BTS Current
- Battery Voltage

Berikut merupakan data threshold sensor power:

| **Nama Sensor** | **Min Threshold** | **Max Threshold** |
|---|---|---|
| LVD 1 VSAT | 44.6 | 60 |
| LVD 2 VSAT | 44.6 | 60 |
| LVD 1 BTS | 45 | 60 |
| LVD 2 BTS | 45 | 60 |
| VSAT Current | 0 | 4 |
| BTS Current | 0 | 10 |
| Battery Voltage | 0 | 60 |

#### Power Down { #power-down }

Digunakan untuk download data-data site dimana semua data sensor LVD VSAT < 44.6 dan semua data sensor Traffic BTS = 0 selama range tanggal yang dipilih.

![](../assets/img/157.png){ width="602" loading=lazy }

#### SOMO { #somo }

Digunakan untuk download data-data site dengan:

- sensor latency/ping ber status up
- sensor total traffic BTS sama dengan 0
- sensor LVD VSAT lebih besar 0 dan LVD VSAT lebih kecil 45

dari jam 6 malam sampai jam 6 pagi selama 2 hari berturut-turut dalam range tanggal yang dipilih.

![](../assets/img/158.png){ width="602" loading=lazy }

### Export Traffic Max Avg { #export-traffic-max-avg }

Digunakan untuk download nilai rata-rata dari nilai maksimal masing-masing traffic (Traffic BTS, Traffic Modem, Traffic VLAN S1, Traffic VLAN Abis) per granularity (1 hour, 1 day) di tiap-tiap site dalam range tanggal yang dipilih.

![](../assets/img/159.png){ width="602" loading=lazy }

### Report Gamas { #report-gamas }

Digunakan untuk melakukan bulking open/close TT karena gamas.

![](../assets/img/160.png){ width="602" loading=lazy }
