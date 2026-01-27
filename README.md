# 📦 1C Stock Check API (WMS integratsiya uchun)

## 🧩 POST so'rov:

``` json
{
  "purveyor_id": 12,
  "inn": "1234567",
  "items": [
    { "client_product_id": 201, "quantity": 5 },
    { "client_product_id": 202, "quantity": 10 }
  ]
}
```

**Maydonlar:** - `items` → array --- Tekshiriladigan tovarlar ro'yxati\
- `client_product_id` → integer --- WMS dagi tovarning unikal
identifikatori\
- `quantity` → number --- Omborda tekshiriladigan son (buyurtma miqdori)

------------------------------------------------------------------------

## 📥 1C javobi (Response):

``` json
{
  "success": true,
  "purveyor_id": 12,
  "inn": "1234567",
  "results": [
    {
      "client_product_id": 201,
      "requested_quantity": 5,
      "available_quantity": 20,
      "reserved_quantity": 2,
      "free_quantity": 18,
      "is_available": true
    },
    {
      "client_product_id": 202,
      "requested_quantity": 10,
      "available_quantity": 8,
      "reserved_quantity": 1,
      "free_quantity": 7,
      "is_available": false
    }
  ]
}
```

------------------------------------------------------------------------

## 🧠 Maydonlar tavsifi

  -------------------------------------------------------------------------------------------------
  Maydon                    Ma'nosi                      Izoh
  ------------------------- ---------------------------- ------------------------------------------
  `success`                 Tekshirish muvaffaqiyatli    `true` --- muvaffaqiyatli, `false` ---
                            bo'lganligini bildiradi      xatolik
                            
  `purveyor_id`             klint id

  `results`                 Har bir so'rov bo'yicha      Har bir `client_product_id` uchun alohida
                            natijalar ro'yxati           natija mavjud

  `client_product_id`       WMS dagi tovar               1C natijasini to'g'ri WMS item'iga
                            identifikatori               bog'lash uchun ishlatiladi

  `requested_quantity`      So'rovda yuborilgan miqdor   Buyurtmada kerak bo'lgan son

  `available_quantity`      Omborda mavjud jami miqdor   Fizik qoldiq (`Остаток`)

  `reserved_quantity`       Allaqachon boshqa            (`Резерв`)
                            buyurtmalar uchun band       
                            qilingan son                 

  `free_quantity`           Mavjud va hali band          Hisoblanadi:
                            qilinmagan son               `available_quantity - reserved_quantity`

  `is_available`            Yetarlimi yo'qmi             `true` agar
                                                         `free_quantity >= requested_quantity`
                                                         bo'lsa, aks holda `false`
  -------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## ⚙️ Foydalanish maqsadi

WMS → 1C orqali tovarning ombordagi qoldig'ini tekshirish.\
1C javobida esa har bir mahsulot uchun mavjudlik (`is_available`)
aniqlanadi.
