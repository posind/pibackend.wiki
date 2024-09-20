Modul terletak pada folder mod yang diatur oleh file modcaller.go

Buat api get(url/phonenumber) dengan header `token` untuk mengecek kontak helpdesk dari user dengan response:
```json
{
  "success": true,
  "data": {
    "fullname": "John Doe",
    "province": "Central Java",
    "regency": "Semarang",
    "district": "Banyumanik",
    "village": "Ngesrep",
    "contact_admin_regency": [
      {
        "fullname": "Admin Regency",
        "phone": "+628123456789"
      }
    ],
    "contact_admin_province": [
      {
        "fullname": "Admin Province",
        "phone": "+628987654321"
      }
    ]
  }
}

```

# Helpdesk(bantuan admin)
Merupakan modul inti dari chatbot dengan nama modcaller helpdesk dengan memanggil fungsi HelpdeskPDLMS. alurnya
1. Cek apakah tiket sudah tutup atau belum
2. jikaada yang belum closed, lanjutkan sesi hub. pesan ke user,inject menu session untuk menutup tiket.
3. Jika tiket sudah clear, cek apakah user sudah terdaftar atau belum
4. Jika belum terdaftar maka akan memanggil fungsi UserNotFound. Jika ada maka lanjut memroses data struct res lms.ResponseAPIPD
5. Jika struct kosogn data kontak admin provinsi maka akan memanggil fungsi AdminNotFoundWithProvinsi
6. jika arraynya ada adminnya maka lanjut ke start session hub
7. pesan ke admin,pesan ke user,inject menu session untuk menutup tiket

## UserNotFound
1. Jika user tidak terdaftar maka check session dulu menu.CheckSession(Pesan.Phone_number, db) 
2. Mengeluarkan list operator pusat dengan memanggil fungsi : menu.GetMenuFromKeywordAndSetSession("adminpusat", Sesdoc, db)

## AdminNotFoundWithProvinsi
Jika user terdaftar tapi belum ada operator provinsi maka akan mengeluarkan list operator pusat yang ditugaskan untuk provinsi tersebut
1. tambah lojik query ke provinsi
2. insert ke database dan set hub session
3. inject menu session untuk menutup tiket

# Helpdeskpusat(regional)
penugasan helpdeskpusat jika user belum terdaftar, ini limpahan dari pilihan func UserNotFound. 
Modul dispatch ke admin pusat dengan pilihan regional, modcaller fungsi : helpdesk.HelpdeskPusat(Profile, Pesan, db)

1. GetOperatorFromSection(Pesan.Message, db), pastikan section ada di database dan terisi sesuai menu pilihan admin not found
2. GetPrefillMessage("adminbantuanadmin", db) pesan untuk admin
3. GetPrefillMessage("userbantuanadmin", db) pesan untuk user
4. insert ke database dan set hub session
5. inject menu session untuk menutup tiket
