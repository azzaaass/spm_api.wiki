## Allowed HTTP request

`GET` : Mengambil data <br>
`POST` : Menambahkan data <br>
`PUT` : Mengupdate data <br>
`DELETE` : Menghapus data

### Example
`GET` , `/penelitian` : Mengambil semua data penelitian <br>
`POST` , `/penelitian/{penelitian}` : Menambahkan data penelitian <br>
`GET` , `/penelitian/{penelitian}` : Mengambil satu data berdasarkan primary key <br>
`PUT` , `/penelitian/{penelitian}` : Megupdate data penelitian <br>
`DELETE` , `/penelitian/{penelitian}` : Menghapus data penelitian <br>

contoh request get penelitian (_akan menampilkan semua data penelitian_)

![image](https://github.com/user-attachments/assets/aa32992b-b301-4601-89d2-a4d54ae537b0)


## Params
### Searching (Optional)
`s_table` : Digunakan untuk menentukan nama kolom yang akan disearching, by default adalah ID, kecuali untuk table **_Penelitian, Pengabdian dan Prestasi_** yang by default akan melakukan searching pada keseluruhan kolom didalam tabel.

pada route berikut `penelitian` | `pengabdian` | `prestasi` memiliki fitur khusus untuk searching nama ketua dan prodi (ketua adalah acuan dari pemilik dokumen). 
<br>nama ketua : `ketua_name` <br>
nama prodi : `ketua_prodi`

`s` : Digunakan untuk mencari data didalam kolom yang telah ditentukan oleh `S_table`.

contoh request searching (`/api/v1/penelitian?s_table=no_sk&s=123`)

![image](https://github.com/user-attachments/assets/7e361947-2aad-4967-87a2-c7361aa3c4c0)

`s_like` : Digunakan untuk melakaukan searching secara non eksplisit. bertipe `boolean`, secara default adalah false kecuali untuk table **_Penelitian, Pengabdian dan Prestasi_** yang sudah otomatis menggunakan s_like.

Ketika bernilai false (default) searching yang dilakukan oleh `s` adalah eksplisit, searching ini cocok digunakan untuk menjadi id, namun kurang jika digunakan mencari nama.

Routing yang support s_like:

`mahasiswa` | `dosen` | `prodi` | `jabatan`

contoh request searching like (`http://127.0.0.1:8000/api/v1/mahasiswa?s_table=name&s=baihaqi il&s_like=true`)

![image](https://github.com/user-attachments/assets/e1a28097-4363-40c4-81e1-384d54c8a39d)


### Sorting (Optional)
`sort_table` : Digunakan untuk menentukan nama kolom yang akan disorting.

`sort` : Digunakan untuk mangatur tipe sorting, apakah `asc` atau `desc`. Jika tidak diisi by default adalah `asc`

Contoh request sorting (`/api/v1/penelitian?sort_table=no_sk&sort=desc`)

### Pagination (Optional)
`per_page` : Diguanakan untuk menentukan jumlah data yang ingin ditampilkan dalam sekali request. By default adalah 20.

`page` : Digunakan untuk melakukan navigasi halaman pagination.

```` json
// data meta pagination
"meta": {
    "current_page": 1,
    "last_page": 1,
    "per_page": 20,
    "total": 1
}
````
contoh reqeust pagination (`/v1/penelitian?per_page=20&page=4`)

![image](https://github.com/user-attachments/assets/9b7fc282-35c5-45f3-b24e-974fc3eba5ce)

### Combine params
Parameters dapat digunakan bersama untuk mendapatkan data yang diinginkan. Contoh ketika ingin medapatkan data ketua penelitian (dosen atau mahasiswa) yang diurutkan secara ascending berdasarkan (nip / nim), maka dapat menggunakan parameter berikut

`/api/v1/penelitianDosen?s_table=flag&s=1&sort_table=nip_dosen&sort=desc`

`/api/v1/penelitianMahasiswa?s_table=flag&s=1&sort_table=nim_mahasiswa&sort=desc`