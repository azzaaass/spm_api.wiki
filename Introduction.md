## Url
`/api/v1/{routeName}`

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

## Params
### Searching (Optional)
`s_table` : Digunakan untuk menentukan nama kolom yang akan disearching, by default adalah ID, kecuali untuk table **_Penelitian, Pengabdian dan Prestasi_** yang by default akan melakukan searching pada keseluruhan kolom didalam tabel.

`s` : Digunakan untuk mencari data didalam kolom yang telah ditentukan oleh `S_table`.

### Sorting (Optional)
`sort_table` : Digunakan untuk menentukan nama kolom yang akan disorting.

`sort` : Digunakan untuk mangatur tipe sorting, apakah `asc` atau `desc`. Jika tidak diisi by default adalah `asc`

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