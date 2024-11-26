### Auth Request

Untuk melakukan autentikasi, kirimkan email dan password sebagai body form pada route `/login` menggunakan metode `POST`.

![image](https://github.com/user-attachments/assets/7d31b586-b88c-4208-828c-f7c935b3372f)

* gunakan header `Accept: application/json` agar selalu mendapatkan respon json

Server akan mengirimkan respons dalam format JSON yang berisi token [(Bearer Token)](https://learning.postman.com/docs/sending-requests/authorization/authorization-types/#bearer-token) dan status role sebagai umpan balik autentikasi.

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

Untuk melakukakan logout cukup dengan mengirimkan token pada route `/logout`
Berikut hasil response logout:
```` json
{
    "message": "Logout successfully"
}
````
