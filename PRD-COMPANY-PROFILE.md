# PRD Website Company Profile

# PT. ASTA SAPTA JAYA

## 1. Ringkasan Project

Buat website company profile statis / read-only untuk **PT. ASTA SAPTA JAYA**, sebuah perusahaan lokal yang bergerak di bidang produksi sepatu dan kaos kaki.

Website ini dibuat menggunakan **HTML, CSS, dan JavaScript saja**, tanpa database, tanpa backend, tanpa CMS, dan tanpa admin panel.

Website harus tampil profesional, modern, clean, ringan, responsif di semua device, dan mudah di-maintenance.

---

## 2. Nama Perusahaan

**PT. ASTA SAPTA JAYA**

---

## 3. Informasi Utama Perusahaan

PT. ASTA SAPTA JAYA merupakan perusahaan lokal yang bergerak di bidang produksi sepatu dan kaos kaki.

Perusahaan ini berdiri sejak tahun **2015** dengan nama awal **CV. AREND MAKMUR ABADI**, kemudian berkembang menjadi **PT. ASTA SAPTA JAYA**.

Direktur Utama perusahaan adalah:

**Arif Alvarindo**
**Direktur Utama PT. ASTA SAPTA JAYA**

Bidang usaha utama:

* Produksi sepatu
* Produksi kaos kaki
* Pengembangan brand lokal sendiri

Brand milik perusahaan:

* Prayerkids
* Alva
* KSeven

Semua brand merupakan **brand lokal milik sendiri**.

---

## 4. Tujuan Website

Website ini bertujuan untuk:

1. Menampilkan profil resmi PT. ASTA SAPTA JAYA.
2. Memperkenalkan sejarah dan perkembangan perusahaan.
3. Menampilkan brand lokal yang dimiliki perusahaan.
4. Menjelaskan jenis produk yang diproduksi.
5. Membangun kesan profesional, terpercaya, dan siap bekerja sama.
6. Menyediakan informasi kontak untuk calon mitra, distributor, reseller, atau pelanggan.
7. Menjadi halaman company profile read-only yang cepat, ringan, dan mudah diakses.

---

## 5. Target Pengunjung Website

Website ini ditujukan untuk:

* Calon mitra bisnis
* Distributor
* Reseller
* Supplier
* Pelanggan retail maupun grosir
* Pihak sekolah atau instansi
* Calon partner produksi
* Pihak yang ingin mengenal perusahaan secara resmi

---

## 6. Jenis Website

Website dibuat sebagai:

**Static Company Profile Website**

Karakteristik:

* Read-only
* Tidak menggunakan database
* Tidak ada login
* Tidak ada dashboard admin
* Tidak ada fitur CRUD
* Tidak ada CMS
* Konten ditulis langsung di file HTML
* Form kontak diarahkan ke WhatsApp atau email, tidak disimpan ke server

---

## 7. Teknologi yang Digunakan

Gunakan teknologi berikut:

* HTML5
* CSS3
* Vanilla JavaScript
* Responsive Design
* Google Fonts
* Font Awesome atau Lucide Icons boleh digunakan
* Tidak menggunakan database
* Tidak menggunakan PHP
* Tidak menggunakan framework berat

Framework CSS seperti Bootstrap boleh digunakan jika diperlukan, tetapi lebih disarankan menggunakan custom CSS agar website tetap ringan dan clean.

---

## 8. Struktur File

Buat struktur file seperti berikut:

```text
/company-profile-asta-sapta-jaya/
│
├── index.html
├── prd.md
│
├── assets/
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   └── main.js
│   │
│   ├── images/
│   │   ├── logo.png
│   │   ├── hero-shoes.jpg
│   │   ├── prayerkids.jpg
│   │   ├── alva.jpg
│   │   ├── kseven.jpg
│   │   ├── production.jpg
│   │   └── factory.jpg
│   │
│   └── icons/
│       └── favicon.png
```

---

## 9. Konsep Desain

Website harus memiliki tampilan:

* Profesional
* Modern
* Clean
* Corporate
* Ringan
* Rapi
* Mudah dibaca
* Tidak terlalu ramai
* Cocok untuk perusahaan manufaktur sepatu

Rekomendasi style visual:

* Background dominan putih atau light gray
* Warna utama navy / dark blue
* Warna aksen gold / orange / merah maroon secukupnya
* Foto produk sepatu dan produksi sebagai visual utama
* Banyak ruang kosong agar terlihat premium
* Section dibuat jelas dan tidak terlalu padat

---

## 10. Rekomendasi Warna

Gunakan palet warna berikut:

```css
--primary-color: #0F2A43;
--secondary-color: #1E4E6D;
--accent-color: #D99A2B;
--dark-color: #1A1A1A;
--text-color: #444444;
--light-bg: #F7F9FB;
--white: #FFFFFF;
--border-color: #E5E7EB;
```

---

## 11. Rekomendasi Font

Gunakan Google Fonts:

### Font Utama

**Plus Jakarta Sans**

Untuk body text, menu, paragraph, dan konten umum.

### Font Heading

**Montserrat** atau **Playfair Display**

Untuk heading besar agar terlihat profesional dan kuat.

Rekomendasi:

```text
Heading: Montserrat
Body: Plus Jakarta Sans
```

---

## 12. Struktur Halaman Website

Website dibuat dalam format **one-page company profile** dengan navigasi anchor.

Section yang harus dibuat:

1. Header / Navbar
2. Hero Section
3. Tentang Kami
4. Sejarah Perusahaan
5. Brand Kami
6. Produk Kami
7. Keunggulan Perusahaan
8. Visi & Misi
9. Direktur Utama
10. Galeri / Area Produksi
11. CTA / Hubungi Kami
12. Footer

---

# 13. Detail Konten Website

---

## 13.1 Header / Navbar

Menu navigasi:

* Beranda
* Tentang Kami
* Brand
* Produk
* Keunggulan
* Kontak

Tombol CTA di kanan navbar:

**Hubungi Kami**

Untuk mobile, navbar berubah menjadi hamburger menu.

---

## 13.2 Hero Section

### Headline

**Produsen Sepatu dan Kaos Kaki Lokal Berkualitas**

### Subheadline

**PT. ASTA SAPTA JAYA** adalah perusahaan lokal yang bergerak di bidang produksi sepatu dan kaos kaki dengan pengalaman sejak tahun 2015. Kami menghadirkan produk berkualitas melalui brand lokal sendiri seperti **Prayerkids**, **Alva**, dan **KSeven**.

### CTA Button

Button 1:

**Hubungi Kami**

Button 2:

**Lihat Produk**

### Visual

Gunakan gambar sepatu, anak sekolah menggunakan sepatu, atau foto produksi pabrik.

Hero harus terlihat profesional dan memberi kesan perusahaan manufaktur yang terpercaya.

---

## 13.3 Tentang Kami

### Judul Section

**Tentang PT. ASTA SAPTA JAYA**

### Konten

PT. ASTA SAPTA JAYA merupakan perusahaan manufaktur lokal yang fokus pada produksi sepatu dan kaos kaki. Kami hadir sebagai bagian dari pertumbuhan industri lokal Indonesia dengan menghadirkan produk yang nyaman digunakan, berkualitas, dan sesuai kebutuhan pasar.

Sejak awal berdiri pada tahun 2015 dengan nama **CV. AREND MAKMUR ABADI**, perusahaan terus berkembang dan memperkuat posisinya sebagai produsen sepatu serta kaos kaki lokal.

Dengan komitmen pada kualitas, kenyamanan, dan pengembangan brand lokal, PT. ASTA SAPTA JAYA terus menghadirkan produk yang dapat digunakan untuk kebutuhan sehari-hari, anak sekolah, hingga pasar yang lebih luas.

---

## 13.4 Sejarah Perusahaan

### Judul Section

**Perjalanan Kami**

### Konten

Perjalanan PT. ASTA SAPTA JAYA dimulai pada tahun **2015** dengan nama awal **CV. AREND MAKMUR ABADI**. Pada masa awal berdiri, perusahaan berfokus pada produksi alas kaki dengan proses produksi yang terus berkembang dari waktu ke waktu.

Seiring meningkatnya kebutuhan pasar dan berkembangnya kapasitas produksi, perusahaan kemudian hadir dengan identitas baru sebagai **PT. ASTA SAPTA JAYA**.

Perubahan ini menjadi langkah penting dalam memperkuat posisi perusahaan sebagai produsen sepatu dan kaos kaki lokal yang lebih profesional, terstruktur, dan siap berkembang lebih luas.

### Timeline

Buat timeline sederhana:

#### 2015

Berdiri dengan nama awal **CV. AREND MAKMUR ABADI**.

#### Perkembangan Produksi

Mulai mengembangkan produksi sepatu dan kaos kaki untuk kebutuhan pasar lokal.

#### Pengembangan Brand

Menghadirkan brand lokal milik sendiri seperti Prayerkids, Alva, dan KSeven.

#### PT. ASTA SAPTA JAYA

Berkembang menjadi perusahaan yang lebih profesional dengan identitas baru sebagai PT. ASTA SAPTA JAYA.

---

## 13.5 Brand Kami

### Judul Section

**Brand Lokal Kami**

### Intro

PT. ASTA SAPTA JAYA mengembangkan beberapa brand lokal sendiri untuk menjawab kebutuhan pasar sepatu dan kaos kaki di Indonesia.

Brand yang ditampilkan:

---

### Brand 1: Prayerkids

**Prayerkids** merupakan brand lokal yang berfokus pada produk sepatu dengan metode produksi **cementing** dan **vulkanis**.

Produk Prayerkids dikembangkan untuk menghadirkan sepatu yang nyaman, kuat, dan sesuai untuk penggunaan sehari-hari. Brand ini mengutamakan kualitas material, kenyamanan saat digunakan, serta tampilan yang menarik untuk pasar lokal.

Poin utama:

* Brand lokal milik sendiri
* Fokus pada sepatu cementing
* Fokus pada sepatu vulkanis
* Nyaman untuk penggunaan harian
* Kualitas produksi diperhatikan

---

### Brand 2: Alva

**Alva** merupakan brand sepatu lokal yang diproduksi dengan sistem **injeksi**.

Saat ini, Alva lebih berfokus pada produksi sepatu anak dengan target utama **anak sekolah**. Produk Alva dirancang untuk mendukung aktivitas anak-anak sehari-hari, terutama kebutuhan sekolah.

Poin utama:

* Brand lokal milik sendiri
* Produksi sepatu injeksi
* Fokus pada sepatu anak
* Target market anak sekolah
* Nyaman, kuat, dan praktis

---

### Brand 3: KSeven

**KSeven** merupakan salah satu brand lokal milik PT. ASTA SAPTA JAYA yang turut melengkapi lini produk perusahaan.

Brand ini dikembangkan sebagai bagian dari komitmen perusahaan dalam menghadirkan pilihan produk yang lebih beragam untuk pasar Indonesia.

Poin utama:

* Brand lokal milik sendiri
* Bagian dari lini produk perusahaan
* Mendukung variasi produk
* Dikembangkan untuk pasar lokal

---

## 13.6 Produk Kami

### Judul Section

**Produk Kami**

### Intro

PT. ASTA SAPTA JAYA memproduksi berbagai kebutuhan alas kaki dan produk pendukungnya dengan memperhatikan kualitas, kenyamanan, dan kebutuhan pasar.

Produk utama:

---

### Sepatu

Kami memproduksi sepatu dengan berbagai metode produksi, seperti **cementing**, **vulkanis**, dan **injeksi**.

Setiap produk dibuat dengan memperhatikan kenyamanan, kekuatan, desain, dan kebutuhan pengguna.

---

### Sepatu Anak Sekolah

Salah satu fokus produksi kami adalah sepatu anak sekolah, khususnya melalui brand **Alva**.

Produk ini dirancang agar nyaman digunakan untuk aktivitas belajar, bermain, dan kegiatan harian anak sekolah.

---

### Kaos Kaki

Selain sepatu, PT. ASTA SAPTA JAYA juga memproduksi kaos kaki sebagai produk pelengkap untuk kebutuhan konsumen.

Kaos kaki diproduksi dengan memperhatikan kenyamanan, bahan, dan fungsi penggunaan harian.

---

## 13.7 Keunggulan Kami

### Judul Section

**Mengapa Memilih Kami**

Tampilkan dalam bentuk card/grid.

### Keunggulan 1

#### Brand Lokal Sendiri

Seluruh brand yang dikembangkan oleh PT. ASTA SAPTA JAYA merupakan brand lokal milik sendiri. Hal ini menjadi bentuk komitmen kami dalam membangun produk Indonesia yang berkualitas.

---

### Keunggulan 2

#### Pengalaman Sejak 2015

Dengan pengalaman sejak tahun 2015, kami terus belajar, berkembang, dan meningkatkan kualitas produksi agar dapat memberikan produk terbaik bagi konsumen.

---

### Keunggulan 3

#### Fokus pada Kualitas Produksi

Kami memperhatikan proses produksi mulai dari pemilihan material, proses pengerjaan, hingga hasil akhir produk.

---

### Keunggulan 4

#### Produk Sesuai Kebutuhan Pasar

Setiap produk dikembangkan dengan melihat kebutuhan konsumen, terutama untuk segmen anak sekolah dan penggunaan sehari-hari.

---

### Keunggulan 5

#### Terus Berkembang

PT. ASTA SAPTA JAYA terus berinovasi dalam pengembangan produk, brand, dan kualitas layanan agar dapat semakin dipercaya oleh pasar lokal maupun nasional.

---

## 13.8 Visi & Misi

### Judul Section

**Visi & Misi**

### Visi

Menjadi perusahaan lokal yang terpercaya dalam produksi sepatu dan kaos kaki berkualitas, serta mampu menghadirkan brand Indonesia yang kompetitif di pasar nasional.

### Misi

1. Menghasilkan produk sepatu dan kaos kaki yang nyaman, berkualitas, dan sesuai kebutuhan konsumen.
2. Mengembangkan brand lokal yang memiliki nilai, karakter, dan daya saing.
3. Menjaga kualitas produksi melalui proses kerja yang terarah dan berkelanjutan.
4. Memberikan kontribusi terhadap perkembangan industri alas kaki lokal Indonesia.
5. Membangun kepercayaan konsumen melalui produk yang konsisten dan dapat diandalkan.

---

## 13.9 Direktur Utama

### Judul Section

**Dipimpin oleh Profesional Berpengalaman**

### Konten

PT. ASTA SAPTA JAYA dipimpin oleh **Arif Alvarindo** selaku **Direktur Utama**.

Di bawah kepemimpinannya, perusahaan terus memperkuat kualitas produksi, mengembangkan brand lokal sendiri, serta menjaga komitmen untuk menghadirkan produk sepatu dan kaos kaki yang berkualitas bagi pasar Indonesia.

### Nama

**Arif Alvarindo**

### Jabatan

**Direktur Utama**

---

## 13.10 Galeri / Area Produksi

### Judul Section

**Galeri Produksi**

### Konten

Tampilkan beberapa foto yang merepresentasikan:

* Produk sepatu
* Produk kaos kaki
* Area produksi
* Proses produksi
* Brand Prayerkids
* Brand Alva
* Brand KSeven
* Sepatu anak sekolah

Jika belum ada foto asli, gunakan placeholder image terlebih dahulu.

Catatan:

* Jangan gunakan gambar yang terlalu ramai.
* Gunakan image ratio rapi.
* Untuk galeri, gunakan grid 3 kolom di desktop dan 1 kolom di mobile.
* Tambahkan efek hover halus.

---

## 13.11 CTA / Hubungi Kami

### Headline

**Siap Mengenal Lebih Dekat Produk Kami?**

### Konten

PT. ASTA SAPTA JAYA siap menjadi mitra produksi dan penyedia produk sepatu serta kaos kaki lokal berkualitas untuk kebutuhan pasar Anda.

Hubungi kami untuk informasi lebih lanjut mengenai produk, brand, dan peluang kerja sama.

### CTA Button

**Hubungi Kami via WhatsApp**

Button diarahkan ke WhatsApp:

```text
https://wa.me/62XXXXXXXXXXX
```

Gunakan placeholder nomor terlebih dahulu:

```text
[Nomor WhatsApp Perusahaan]
```

---

## 13.12 Footer

Isi footer:

**PT. ASTA SAPTA JAYA**
Produsen Sepatu dan Kaos Kaki Lokal Indonesia

Informasi kontak:

* WhatsApp: [Nomor WhatsApp]
* Email: [Alamat Email]
* Alamat: [Alamat Perusahaan]

Menu footer:

* Beranda
* Tentang Kami
* Brand
* Produk
* Kontak

Copyright:

```text
© 2026 PT. ASTA SAPTA JAYA. All Rights Reserved.
```

---

# 14. SEO Website

Tambahkan meta tag SEO dasar di bagian `<head>`.

### Meta Title

```text
PT. ASTA SAPTA JAYA | Produsen Sepatu dan Kaos Kaki Lokal
```

### Meta Description

```text
PT. ASTA SAPTA JAYA adalah perusahaan lokal yang bergerak di bidang produksi sepatu dan kaos kaki dengan brand Prayerkids, Alva, dan KSeven.
```

### Meta Keywords

```text
PT Asta Sapta Jaya, produsen sepatu lokal, produksi sepatu anak sekolah, sepatu injeksi, sepatu vulkanis, sepatu cementing, kaos kaki lokal, Prayerkids, Alva, KSeven
```

### Open Graph Title

```text
PT. ASTA SAPTA JAYA
```

### Open Graph Description

```text
Produsen sepatu dan kaos kaki lokal berkualitas sejak 2015.
```

---

# 15. Fitur Website

Fitur yang wajib ada:

1. Navbar responsive
2. Smooth scroll
3. Hero section
4. Section tentang perusahaan
5. Section sejarah / timeline
6. Section brand
7. Section produk
8. Section keunggulan
9. Section visi misi
10. Section direktur utama
11. Section galeri
12. CTA WhatsApp
13. Footer
14. Mobile responsive
15. Animasi ringan saat scroll

---

# 16. Fitur yang Tidak Perlu Dibuat

Jangan buat fitur berikut:

* Login admin
* Register user
* Database
* Dashboard
* CMS
* Blog dinamis
* Keranjang belanja
* Checkout
* Payment gateway
* Sistem order
* Form yang menyimpan data ke database

Jika ada form kontak, cukup arahkan ke:

* WhatsApp
* Email
* Mailto link

---

# 17. Responsiveness

Website harus tampil rapi di:

* Desktop 1440px
* Laptop 1366px
* Tablet 768px
* Mobile 390px
* Mobile kecil 360px

Ketentuan mobile:

* Navbar berubah menjadi hamburger menu
* Grid card menjadi 1 kolom
* Text tetap mudah dibaca
* Button tidak terlalu kecil
* Spacing tetap nyaman
* Gambar tidak pecah atau gepeng

---

# 18. Performance

Website harus ringan dan cepat.

Ketentuan:

* Gunakan gambar yang sudah dikompres
* Hindari library berat
* Gunakan CSS dan JS seperlunya
* Tidak menggunakan database
* Tidak menggunakan backend
* File CSS dan JS dipisah
* Gunakan lazy loading untuk gambar galeri
* Gunakan semantic HTML

---

# 19. Animasi

Gunakan animasi ringan, seperti:

* Fade up saat section muncul
* Hover effect pada card
* Smooth scroll
* Button hover
* Image hover zoom tipis

Jangan gunakan animasi berlebihan.

Website harus tetap terasa profesional dan tidak terlalu ramai.

---

# 20. Style Komponen

## Button

Button utama:

* Background: primary color
* Text: white
* Border radius: 8px atau 10px
* Hover: warna sedikit lebih gelap

Button secondary:

* Border primary color
* Background transparent
* Text primary color
* Hover background primary color dan text white

---

## Card

Card digunakan untuk:

* Brand
* Produk
* Keunggulan

Style card:

* Background putih
* Border halus
* Border radius 16px
* Shadow lembut
* Padding cukup lega
* Hover naik sedikit

---

## Section

Setiap section harus memiliki:

* Spacing atas bawah yang lega
* Heading jelas
* Subheading pendek
* Konten tidak terlalu padat
* Layout rapi

---

# 21. Copywriting Final Website

Gunakan tone copywriting:

* Profesional
* Formal
* Meyakinkan
* Tidak terlalu salesy
* Cocok untuk company profile
* Mudah dipahami

Hindari kata-kata yang terlalu lebay seperti:

* Terbaik nomor satu
* Paling hebat
* Tidak ada tandingan
* Super premium

Gunakan kata-kata yang lebih profesional seperti:

* Berkualitas
* Terpercaya
* Berpengalaman
* Konsisten
* Berkomitmen
* Brand lokal
* Produksi lokal

---

# 22. Placeholder Data yang Perlu Diisi Nanti

Data yang masih perlu disiapkan:

```text
Nomor WhatsApp:
Email:
Alamat Perusahaan:
Logo:
Foto Produk:
Foto Area Produksi:
Foto Direktur:
Link Google Maps:
```

Gunakan placeholder terlebih dahulu jika data belum tersedia.

---

# 23. Acceptance Criteria

Website dianggap selesai jika:

1. Website dapat dibuka tanpa database.
2. Semua konten company profile tampil lengkap.
3. Desain terlihat profesional, clean, dan corporate.
4. Website responsive di desktop dan mobile.
5. Navbar mobile berjalan dengan baik.
6. Smooth scroll berfungsi.
7. Tombol WhatsApp dapat diklik.
8. Section brand Prayerkids, Alva, dan KSeven tampil jelas.
9. Informasi sejarah perusahaan sejak 2015 tampil jelas.
10. Informasi Direktur Utama Arif Alvarindo tampil jelas.
11. Website ringan dan tidak lambat.
12. Tidak ada error JavaScript di console browser.
13. File tersusun rapi dalam folder assets.
14. Website siap diupload ke hosting static, cPanel, CyberPanel, Netlify, Vercel, atau Cloudflare Pages.

---

# 24. Instruksi untuk Developer / AI Builder

Buat website static company profile berdasarkan PRD ini.

Gunakan:

* HTML5
* CSS3
* Vanilla JavaScript
* Responsive design
* Google Fonts
* Struktur file rapi
* Konten sesuai PRD
* Tanpa database
* Tanpa backend
* Tanpa CMS

Output akhir yang dibutuhkan:

```text
index.html
assets/css/style.css
assets/js/main.js
assets/images/
```

Pastikan website dapat langsung dijalankan dengan membuka file `index.html` di browser.

---

# 25. Catatan Akhir

Website ini adalah company profile resmi untuk memperkenalkan PT. ASTA SAPTA JAYA sebagai perusahaan lokal yang memproduksi sepatu dan kaos kaki.

Fokus utama website adalah membangun kepercayaan, memperkenalkan brand lokal milik perusahaan, dan memberikan akses kontak yang mudah bagi calon mitra atau pelanggan.
