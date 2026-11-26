# Sensor

Digunakan untuk update master site sensor.

![](../assets/img/119.png){ width="602" loading=lazy }

Langkah-langkah update master site sensor:

- Klik Export Excel untuk download template master site sensor
- Setelah itu lakukan update yang diinginkan pada file excel tersebut. Ada beberapa hal yang perlu diperhatikan ketika update master site sensor:
    - Jika ada penambahan data sensor baru maka wajib menambahkan row baru dengan info detail sensor yang sudah disetujui. Perlu di note bahwa:
        - Kolom System ID harus dikosongkan.
        - Jika tipe sensor sudah ada maka wajib diperhatikan tanggal aktif dan nonaktif tidak boleh saling bertabrakan.
    - Kolom dengan label **DO NOT MODIFY** dan **READ ONLY** tidak bisa di update/diganti.
    - Setelah semua perubahan dilakukan maka status Update Mark harus diganti menjadi yes.
    - Jika ingin delete sensor maka status Deleted harus di update menjadi yes dan Update Mark harus tetap no.
- Setelah melengkapi semua perubahan yang diinginkan lalu upload/import file
- Setelah itu cek log data yang dihasilkan setelah import file. Jika terjadi error maka perlu melakukan perubahan pada info nomor row excel yang diberikan. Ada beberapa error yang mungkin terjadi:
    - **Cannot convert column** – menandakan adanya kesalahan tipe data yang dimasukkan.
    - **Row is identical** – menandakan row yang ingin diubah masih sama seperti sebelumnya. Jika tidak ada perubahan maka status Update Mark harus diganti menjadi no.
    - **Column A is required** – menandakan data pada kolom tersebut wajib diisi.
    - **Cannot find sensor in prtg/zabbix/database** – menandakan data tersebut belum ada di database. Minta developer untuk melakukan pengecekan data.
- Setelah semua log aman, klik submit export dan sistem akan memproses semua perubahan dilakukan.
- Update master site sensor akan trigger re-process pada perhitungan SLA tahap 1.
