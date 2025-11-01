# 📚 Book Scraper – Web Scraping dari books.toscrape.com

Skrip ini digunakan untuk melakukan web scraping terhadap situs [Books to Scrape](https://books.toscrape.com/), sebuah situs latihan yang menyediakan data buku dalam format HTML. Tujuan utama dari skrip ini adalah mengumpulkan data judul dan harga buku dari beberapa halaman situs, lalu menyimpannya dalam format CSV untuk analisis lebih lanjut.

## 🛠️ Teknologi yang Digunakan

- `requests`: Mengirim permintaan HTTP untuk mengambil konten halaman web.
- `BeautifulSoup` (dari `bs4`): Mem-parsing HTML dan mengekstrak elemen yang dibutuhkan.
- `pandas`: Mengelola data hasil scraping dalam bentuk tabel (DataFrame) dan menyimpannya ke file CSV.

## 📄 Struktur Program

### 1. Inisialisasi dan Pengambilan Halaman
```python
url = "https://books.toscrape.com/"
response = requests.get(url)
soup = BeautifulSoup(response.text, 'html.parser')
```
Memeriksa koneksi dan mem-parsing halaman utama.

### 2. Ekstraksi Judul dan Harga Buku
```python
books = soup.find_all("article", class_="product_pod")
title = book.h3.a["title"]
price = book.find("p", class_="price_color").text
```
Mengambil elemen HTML yang berisi informasi buku dan mengekstrak judul serta harga.

### 3. Scraping Multi-Halaman
```python
for page_num in range(1, num_pages_to_scrape + 1):
    ...
```
Melakukan scraping terhadap beberapa halaman (default: 5 halaman) dengan format URL yang sesuai.

### 4. Penyimpanan Data
```python
data = pd.DataFrame({"Title": titles, "Price": prices})
data.to_csv("books.csv", index=False)
```
Menyimpan hasil scraping ke dalam file CSV agar mudah dianalisis atau dibuka di Excel.

## 📦 Output

- `books.csv`: File CSV berisi data dari satu halaman.
- `all_books.csv`: File CSV berisi data dari beberapa halaman (default: 5 halaman).
- Tabel preview: Menampilkan 5 data pertama untuk verifikasi hasil scraping.

## ⚠️ Catatan

- Pastikan koneksi internet aktif saat menjalankan skrip.
- Situs target tidak memerlukan autentikasi atau proteksi anti-scraping, sehingga cocok untuk latihan.
- Encoding karakter harga (misalnya `Â£`) bisa dibersihkan lebih lanjut jika diperlukan.

## 🚀 Cara Menjalankan

1. Pastikan Python dan pustaka `requests`, `bs4`, dan `pandas` sudah terinstal.
2. Jalankan skrip menggunakan terminal atau IDE favorit.
3. Cek file `all_books.csv` untuk melihat hasil scraping.
