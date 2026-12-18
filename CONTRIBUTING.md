# Panduan kontribusi tim

Contoh proyek berupa aplikasi katalog produk berbasis HTML, CSS, dan JavaScript. Tim menggunakan Node.js dan npm untuk menjalankan alat pengembangan, Git untuk mencatat perubahan, serta GitHub untuk meninjau kode. Sesuaikan bagian ini dengan teknologi proyek kelompok.

## 1. Penamaan branch

Gunakan `<type>/<short-description>` dengan huruf kecil, tanda hubung antarkata, dan panjang total maksimal 50 karakter. Jika ada tiket, tuliskan nomornya di awal deskripsi.

| Awalan | Tujuan | Contoh |
|---|---|---|
| feature/ | Fitur baru | feature/201-product-search |
| fix/ | Perbaikan bug | fix/product-detail-price |
| hotfix/ | Perbaikan darurat di produksi | hotfix/payment-gateway-down |
| refactor/ | Penataan kode tanpa mengubah perilaku | refactor/order-service |
| docs/ | Dokumentasi | docs/api-reference |
| test/ | Pengujian | test/checkout-flow |
| chore/ | Pemeliharaan | chore/update-deps |

Contoh keliru `Feature/Product_Search` menggunakan kapital dan garis bawah. Gunakan `feature/201-product-search` untuk tiket 201.

## 2. Pesan commit

Pola wajib `<type>(<scope>): <subject>`. Gunakan kata kerja perintah dalam bahasa Inggris, huruf kecil, tanpa titik akhir. Batasi subject hingga 50 karakter dan keseluruhan header hingga 72 karakter. Pisahkan isi tambahan dan referensi dengan baris kosong.

| Tipe | Kegunaan |
|---|---|
| feat, fix | Menambah fitur atau memperbaiki kesalahan |
| docs, style | Mengubah dokumentasi atau format kode |
| refactor, perf | Menata kode atau meningkatkan performa |
| test, build, ci | Mengubah pengujian, proses build, atau integrasi otomatis |
| chore, revert | Pemeliharaan atau pembatalan perubahan |

Contoh yang baik
```text
fix(cart): apply discount before calculating tax

Calculate tax on the discounted subtotal.

Closes #123
```
Contoh lain adalah `feat(search): add product filters` dan `docs(readme): update installation steps`. Pesan `update file` tidak menyebut tipe, lingkup, atau perubahan yang dilakukan.

## 3. Pull request

Gunakan format commit untuk judul PR. Batasi perubahan di bawah 400 baris per PR. Jelaskan tujuan, berkas yang berubah, cara menguji, hasil uji, dan tiket terkait. Untuk perubahan tampilan, lampirkan gambar sebelum dan sesudah. Tunggu minimal satu persetujuan anggota lain dan seluruh pemeriksaan CI lulus. Gunakan Squash and merge.

## 4. Code review

Periksa perubahan di Files changed. Jalankan skenario utama dan kasus batas. Awali komentar dengan label berikut.

- `blocking:` Wajib diperbaiki. Contoh, harga menjadi negatif saat diskon melebihi subtotal.
- `nit:` Saran opsional. Contoh, gunakan nama variabel yang lebih jelas.
- `question:` Minta klarifikasi. Contoh, apakah pencarian membedakan huruf kapital?
- `praise:` Apresiasi. Contoh, pengujian keranjang kosong memudahkan pemeriksaan kasus batas.

## 5. Alur kerja

1. Perbarui cabang utama dengan `git switch main && git pull --ff-only origin main`.
2. Buat cabang dari main dengan `git switch -c feature/201-product-search`.
3. Uji pencarian dengan kata yang cocok, kata yang tidak ditemukan, dan input kosong. Periksa `git diff`. Pilih berkas dengan `git add`, lalu buat satu commit untuk setiap perubahan logis.
4. Jalankan `git push -u origin feature/201-product-search`.
5. Buka PR menuju main dan minta tinjauan anggota lain.
6. Selesaikan komentar wajib dan tunggu persetujuan serta hasil CI.
7. Pilih Squash and merge. Pastikan hasilnya muncul pada main.
8. Hapus cabang di GitHub, perbarui main lokal, lalu hapus cabang lokal setelah memastikan semua perubahan sudah tergabung.

## 6. Larangan

- Jangan push langsung ke main.
- Hindari pesan seperti `wip`, `test`, atau `asdf`.
- Jangan memasukkan .env, node_modules/, token, atau kata sandi ke repositori.
- Jangan melakukan rebase pada cabang yang sudah dipublikasikan dan dipakai bersama.
