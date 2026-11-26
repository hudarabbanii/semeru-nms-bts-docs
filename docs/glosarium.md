# Glosarium

Istilah, singkatan, dan kriteria yang dipakai berulang di seluruh dokumentasi.

## Singkatan

| Istilah | Arti |
|---|---|
| **NMS** | Network Monitoring System |
| **BTS** | Base Transceiver Station, perangkat site seluler |
| **GS / Router** | Penyedia perangkat router (VSAT/GS) pada site |
| **TOPO / Power** | Penyedia perangkat power pada site |
| **VSAT** | Perangkat komunikasi satelit pada site |
| **LC** | Penyedia LC; dapat dipakai sebagai filter di peta Dashboard |
| **Opsel** | Operator seluler (Telkomsel, XL, Indosat) |
| **SLA** | Service Level Agreement, skor ketersediaan layanan yang menjadi dasar penagihan |
| **SP** | Surat Peringatan (SP1, SP2) |
| **TT** | Trouble Ticket |
| **PM** | Preventive Maintenance (PM1, PM2) |
| **PMU** | Unit yang menyetujui PM (PMU Power, PMU Tower, PMU Staff, PMU Director) |
| **BA Verif** | Dokumen penagihan yang dibuat penyedia setiap bulan |
| **Addendum** | Kontrak baru yang timbul karena perubahan pada kontrak utama |
| **Kahar** | Keadaan kahar (*force majeure*); lihat [SLA 3 Kahar](contract/sla-3-kahar.md) |

## Tahapan SLA

| Tahap | Keterangan |
|---|---|
| **Tahap 1** | SLA dari data **uptime** selama periode tertentu, dihitung otomatis oleh sistem |
| **Tahap 2** | SLA dari data **downtime**, diajukan lewat [SLA 2 Calculation](contract/sla-2-calculation.md) |
| **Tahap 3** | SLA dari data **unknown**, lihat [SLA 3 Unknown](contract/sla-3-unknown.md) |

Rinciannya ada di [Contract Application](contract/contract-application.md).

## Kriteria skor SLA

Dipakai di [Dashboard BAKTI](dashboard/dashboard-bakti.md) dan [Summary](dashboard/summary.md).

| Kategori | Skor SLA |
|---|---|
| **Meet SLA** | > 95.49 |
| **Fair** | 89.99 – 95.49 |
| **Bad** | 49 – 89.99 |
| **Very Bad** | 0 – 49 |
| **Off** | = 0 |

## Severity Trouble Ticket

| Severity | Durasi tiket |
|---|---|
| **Minor** | ≤ 48 jam |
| **Major** | 48 – 168 jam |
| **Critical** | > 168 jam |

## Status site

| Status | Keterangan |
|---|---|
| **Up** | Site aktif dan terpantau normal |
| **Down** | Site tidak terpantau (ditandai warna kuning di peta) |
| **Other Issue** | Site yang sedang off atau relokasi |
