### Auth Request

Untuk melakukan autentikasi, kirimkan email dan password sebagai body form pada route `/login` menggunakan metode `POST`.

Server akan mengirimkan respons dalam format JSON yang berisi token dan status role sebagai umpan balik autentikasi.

Berikut hasil response yang berhasil:
```` json
{
    "message": "Login successfully",
    "data": {
        "token": "1|T3oyhXDNfiM3AJpYbFRuzTkKgl9gCqgwfCTQsO6S1350975d",
        "user": "sonia",
        "role": "prodi"
    }
}
````
