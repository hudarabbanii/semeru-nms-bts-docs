# Change Request

Digunakan untuk update **bandwidth, transmission type, change device dan battery type** pada site secara single or multiple.

![](../assets/img/120.png){ width="602" loading=lazy }

Detail Kolom

| **Nama Kolom** | **Keterangan** |
|---|---|
| Type | Device/perangkat yang akan di update |
| Site Count | Total site yang terdampak dari perubahan perangkat |
| Request Status | Status perubahan perangkat |
| Category | Kategori perubahan permanen atau temporary |
| Date Range | Tanggal perubahan untuk kategori temporary |
| Created At | Tanggal pengajuan perubahan perangkat |
| Created By | User yang mengajukan perubahan perangkat |
| Submitted At | Tanggal persetujuan perubahan perangkat |
| Submitted By | User yang menyetujui perubahan perangkat |
| Action | Ada 3 action yang dapat dilakukan:<br>• **Download Nodin** – Download file nodin perubahan perangkat yang sudah di upload<br>• **See Detail** – Untuk melihat detail perubahan perangkat (before after) pada masing-masing site dan button untuk submit perubahan<br>• **Delete Item** – Untuk menghapus pengajuan perubahan perangkat |

Langkah-langkah change request:

- Klik button Add New dan melengkapi form yang sudah disediakan

![](../assets/img/121.png){ width="457" loading=lazy }

    - Select Site – digunakan untuk memilih site yang akan di update
        - Centang kotak di samping site untuk memilih satu atau lebih

![](../assets/img/122.png){ width="391" loading=lazy }

        - Jika perubahan berlaku ke semua site maka centang kotak paling  atas

![](../assets/img/123.png){ width="390" loading=lazy }

    - Type – Ada beberapa tipe data yang bisa di update yaitu Bandwidth (Uplink dan Downlink), Transmission Type, Change Device, dan Battery Type. Masing-masing tipe wajib memiliki file nodin perubahan.
    - Category
        - Permanent – ketika perubahan berlaku selamanya
        - Temporary – ketika perubahan hanya berlaku pada waktu tertentu dan wajib input tanggal awal dan akhir
- Klik submit untuk menyimpan semua perubahan
- Setelah di submit, status perubahan masih **in progress** sehingga data di site belum mengalami perubahan.
- Data site akan berubah jika semua perubahan sudah di **submit** pada button see details.
