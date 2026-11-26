# Site

Digunakan untuk update master data site.

![](../assets/img/117.png){ width="602" loading=lazy }

Langkah-langkah update master site:

- Klik Export Excel untuk download template master site
- Setelah itu lakukan update yang diinginkan pada file excel tersebut. Ada beberapa hal yang perlu diperhatikan ketika update master site:
    - Jika site terjadi relokasi maka wajib menambahkan row baru dengan info site yang telah disetujui. Perlu di note jika menambahkan row baru:
        - Kolom ID relokasi harus dikosongkan karena sistem yang akan menentukan ID relokasi
        - Kolom Site ID, Site ID Pasti dan Lokasi tidak boleh sama seperti data site yang sudah ada.

![](../assets/img/118.png){ width="602" loading=lazy }

    - Jika ada penambahan data site baru maka wajib menambahkan row baru dengan info site yang sudah disetujui. Perlu di note bahwa kolom System ID harus dikosongkan.
    - Jika perubahan terjadi bukan karena relokasi maka data yang berubah bisa langsung di update. Semua perubahan yang dilakukan formatnya harus sesuai dengan format sebelumnya. Misal untuk tanggal format nya harus dalam text.
    - Kolom dengan label **DO NOT MODIFY** dan **READ ONLY** tidak bisa di update/diganti.
    - Setelah semua perubahan dilakukan maka status Update Mark harus diganti menjadi yes.
    - Jika ingin delete site maka status Deleted harus di update menjadi yes dan Update Mark harus tetap no.
- Setelah melengkapi semua perubahan yang diinginkan lalu upload/import file
- Setelah itu cek log data yang dihasilkan setelah import file. Jika terjadi error maka perlu melakukan perubahan pada info nomor row excel yang diberikan. Ada beberapa error yang mungkin terjadi:
    - **Cannot convert column** – menandakan adanya kesalahan tipe data yang dimasukkan.
    - **Row is identical** – menandakan row yang ingin diubah masih sama seperti sebelumnya. Jika tidak ada perubahan maka status Update Mark harus diganti menjadi no.
    - **Column A is required** – menandakan data pada kolom tersebut wajib diisi.
    - **Data column A is not registered** – menandakan data tersebut belum ada di database. Minta developer untuk menambahkan data tersebut.
- Setelah semua log aman, klik submit export dan sistem akan memproses semua perubahan dilakukan.
