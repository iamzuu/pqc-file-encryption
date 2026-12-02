# pqc-file-encryption

Enkripsi file di browser dengan skema hybrid post-quantum: ML-KEM-768 (FIPS 203) untuk kunci, AES-256-GCM untuk isi file.
Satu file HTML, semua proses jalan di browser dan tidak ada yang dikirim ke server.

Tiga tab:

1. **Buat Kunci**: membuat pasangan kunci ML-KEM-768 (publik 1184 byte, privat 2400 byte), unduh sebagai base64
2. **Enkripsi**: encapsulate ke kunci publik penerima → shared secret 32 byte → kunci AES-GCM, IV acak 12 byte
3. **Dekripsi**: decapsulate dengan kunci privat → AES-GCM decrypt (gagal kalau kunci salah atau file diubah)

Format file `.pqc`:

```
"PQC1" | panjang nama (2 B) | nama file | panjang ct ML-KEM (4 B) | ct ML-KEM | IV (12 B) | ciphertext AES-GCM + tag
```

## Menjalankan

Buka `index.html` di browser modern (butuh internet untuk memuat library `mlkem@2.7.2` dari esm.sh).
Kalau dibuka langsung dari file dan browser menolak module import, jalankan server lokal:

```
python -m http.server 8000
```

lalu buka http://localhost:8000.

## Catatan

- Shared secret ML-KEM langsung dipakai sebagai kunci AES tanpa KDF. Ini aman untuk ML-KEM karena outputnya
  sudah 32 byte acak, tapi belum ada pengikatan konteks (misalnya nama file) ke kunci.
- Nama file asli disimpan tanpa enkripsi di header.
- Kunci privat disimpan sebagai file teks base64 tanpa password.
- Seluruh file dibaca ke memori, jadi tidak cocok untuk file yang sangat besar.
