# 🖼️ Analisis Tekstur Citra Menggunakan DWT (Haar)

\<p align="center">
&#x20; \<img src="images.jpg" width="250">
\</p>

\<p align="center">
&#x20; \<b>Pengolahan Citra Digital | Discrete Wavelet Transform | Texture Analysis\</b>
\</p>

---

## 📌 Deskripsi Proyek

Proyek ini merupakan implementasi analisis tekstur citra digital menggunakan metode **Discrete Wavelet Transform (DWT) dengan Haar Wavelet**.

Transformasi DWT digunakan untuk memisahkan citra grayscale menjadi empat komponen, yaitu LL, LH, HL, dan HH. Setiap komponen kemudian dianalisis dengan menghitung nilai energi sebagai fitur numerik untuk menggambarkan karakteristik tekstur citra.

Proyek ini dibuat sebagai bagian dari tugas mata kuliah **Pengolahan Citra Digital**.

## 🎯 Tujuan

- Memahami penerapan Discrete Wavelet Transform (DWT) pada citra digital.
- Menguraikan citra grayscale menjadi empat komponen wavelet.
- Memvisualisasikan hasil transformasi pada setiap komponen.
- Menghitung energi setiap komponen sebagai fitur tekstur.
- Membandingkan energi komponen utama dan komponen detail citra.

## ⚙️ Metode yang Digunakan

**Discrete Wavelet Transform (DWT) Haar — One Level Decomposition**

Transformasi dilakukan menggunakan fungsi `pywt.dwt2()` dengan wavelet Haar untuk menghasilkan empat komponen:

| Komponen | Keterangan                            |
| -------- | ------------------------------------- |
| LL       | Informasi utama atau pendekatan citra |
| LH       | Informasi detail pada salah satu arah |
| HL       | Informasi detail pada arah lainnya    |
| HH       | Informasi detail diagonal             |

## 📊 Analisis Energi Tekstur

Energi dihitung menggunakan rata-rata kuadrat koefisien pada setiap komponen DWT.

Rumus:

[
E = \frac{1}{MN}\sum\_{i=1}^{M}\sum\_{j=1}^{N} C(i,j)^2
]

Keterangan:

- `E` : Energi komponen DWT
- `C(i,j)` : Nilai koefisien wavelet
- `M` : Jumlah baris matriks koefisien
- `N` : Jumlah kolom matriks koefisien

Energi dihitung pada komponen LL, LH, HL, dan HH. Selanjutnya, energi pada komponen detail dijumlahkan untuk dibandingkan dengan energi komponen LL.

## 🔬 Tahapan Implementasi

1. Instalasi library yang diperlukan.
2. Import library Python.
3. Memasukkan citra sebagai input.
4. Membaca citra dan mengubahnya menjadi grayscale.
5. Melakukan transformasi DWT Haar satu tingkat.
6. Menampilkan visualisasi komponen LL, LH, HL, dan HH.
7. Menghitung energi setiap komponen.
8. Membandingkan total energi detail dengan energi LL.
9. Menampilkan ringkasan hasil analisis.

## 🛠️ Teknologi dan Library

- Python
- OpenCV (`cv2`)
- PyWavelets (`pywt`)
- NumPy
- Matplotlib
- Jupyter Notebook / Google Colab

## 📂 Struktur Repository

```text
TugasCitraDigital_DWT/
├── Analisis_Tekstur_DWT_Haar.ipynb
├── images.jpg
└── README.md
```

## 🚀 Cara Menjalankan

### 1. Clone Repository

```bash
git clone https://github.com/wijaya20002/TugasCitraDigital_DWT.git
```

### 2. Masuk ke Direktori

```bash
cd TugasCitraDigital_DWT
```

### 3. Instalasi Library

```bash
pip install PyWavelets opencv-python matplotlib numpy
```

### 4. Jalankan Notebook

Buka file `Analisis_Tekstur_DWT_Haar.ipynb` menggunakan Jupyter Notebook atau Google Colab.

Pada Jupyter Notebook lokal, pastikan file citra `images.jpg` berada di folder yang sama dengan notebook.

Pada Google Colab, notebook menyediakan fitur upload gambar dari perangkat.

Jalankan setiap cell secara berurutan untuk memperoleh hasil transformasi dan perhitungan energi.

## 📈 Hasil Analisis

Output dari program meliputi:

- Visualisasi citra grayscale.
- Hasil dekomposisi DWT Haar berupa komponen LL, LH, HL, dan HH.
- Nilai energi pada masing-masing komponen.
- Total energi komponen detail.
- Perbandingan sederhana antara energi komponen detail dan energi LL.

**Catatan:** Energi komponen DWT merupakan fitur numerik awal untuk analisis tekstur. Program ini belum melakukan klasifikasi tekstur secara otomatis.

## 👨‍💻 Author

**Andre Wijaya**

Program Studi Teknik Informatika

## 📚 Repository

[GitHub - TugasCitraDigital_DWT](https://github.com/wijaya20002/TugasCitraDigital_DWT)

---

\<p align="center">   \<i>Digital Image Processing Project\</i> \</p>
