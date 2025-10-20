# 🛣️ GeoJSON Jalan Kelurahan Citereup

Repository ini berisi data **6 jalan** di **Kelurahan Citereup, Kecamatan Cimahi Utara, Kota Cimahi, Provinsi Jawa Barat** dalam format **GeoJSON**.  
Setiap jalan disimpan sebagai satu fitur (*Feature*) dengan tipe geometry **LineString**.

---

## 📋 Daftar Jalan
1. Alvares Buah, Jalan Encep Kartawira  
2. Jalan Kebon Manggu  
3. Jalan Cibeber  
4. Jalan Babakan Hurip  
5. Jalan Kolonel Masturi  
6. Jalan Cihanjuang  

Total nilai: **6 jalan × 5 poin = *30 poin***

---

## 🗺️ Cara Mengecek Validitas GeoJSON
1. Buka [https://geojson.io](https://geojson.io)  
2. Salin seluruh isi file `jalan_citereup.geojson` dan tempelkan ke panel kiri  
3. Pastikan semua garis jalan muncul di peta  
4. Jika tidak ada error dan semua garis terlihat, berarti **GeoJSON valid**

---

## 💾 Penyimpanan di MongoDB

Setiap jalan disimpan sebagai **1 dokumen (record)** di MongoDB dengan skema sebagai berikut:

| Field           | Type      | Keterangan                                  |
|-----------------|-----------|---------------------------------------------|
| id              | String    | ID unik jalan                              |
| nama_jalan      | String    | Nama jalan                                 |
| desa_kelurahan  | String    | Nama desa atau kelurahan                   |
| kecamatan       | String    | Nama kecamatan                             |
| kabupaten       | String    | Nama kabupaten atau kota                   |
| provinsi        | String    | Nama provinsi                              |
| geometry        | GeoJSON   | Koordinat LineString jalan                 |

---

## 🧱 Contoh Model MongoDB (Mongoose)

```js
const mongoose = require('mongoose');

const JalanSchema = new mongoose.Schema({
  id: { type: String, required: true, unique: true },
  nama_jalan: { type: String, required: true },
  desa_kelurahan: { type: String, required: true },
  kecamatan: { type: String, required: true },
  kabupaten: { type: String, required: true },
  provinsi: { type: String, required: true },
  geometry: {
    type: { type: String, enum: ['LineString'], required: true },
    coordinates: [[Number]]
  }
});

```
![alt text](<Screenshot 2025-10-20 161811.png>)
# 
module.exports = mongoose.model('Jalan', JalanSchema);

