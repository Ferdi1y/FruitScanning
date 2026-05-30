# 🍎 FruitScanning
### Klasifikasi Kesegaran Buah menggunakan Convolutional Neural Network

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?style=flat-square&logo=tensorflow)
![Keras](https://img.shields.io/badge/Keras-2.x-red?style=flat-square&logo=keras)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## 📖 Tentang Proyek

**FruitScanning** adalah sistem klasifikasi gambar berbasis Deep Learning yang mampu mendeteksi tingkat kesegaran buah secara otomatis. Model dilatih menggunakan Convolutional Neural Network (CNN) untuk mengklasifikasikan buah ke dalam 3 kategori:

| Kelas | Deskripsi | Jumlah Gambar |
|-------|-----------|---------------|
| 🟢 **Fresh** | Buah segar, layak konsumsi | 2.182 |
| 🟡 **Mild** | Buah mulai menua, masih bisa dikonsumsi | 1.364 |
| 🔴 **Rotten** | Buah busuk, tidak layak konsumsi | 2.102 |

---

## ✨ Fitur

- ✅ Klasifikasi 3 kelas: **Fresh / Mild / Rotten**
- ✅ Arsitektur CNN dengan Conv2D, MaxPooling, BatchNormalization
- ✅ Augmentasi data untuk mencegah overfitting
- ✅ Class weight balancing untuk dataset tidak seimbang
- ✅ Ekspor model ke **SavedModel**, **TF-Lite**, dan **TFJS**
- ✅ Visualisasi training (akurasi & loss)
- ✅ Confusion matrix evaluasi

---

## 🗂️ Struktur Proyek

```
FruitScanning/
├── 📓 klasifikasi_buah_fresh_mild_rotten.ipynb   # Notebook utama
├── 📄 requirements.txt                            # Dependensi
├── 📁 saved_model/                                # Format SavedModel TF
│   ├── saved_model.pb
│   ├── fingerprint.pb
│   └── variables/
├── 📁 tfjs_model/                                 # Format TensorFlow.js
│   ├── model.json
│   └── group1-shard*.bin
└── 📁 tflite/                                     # Format TF-Lite (mobile)
    ├── model.tflite
    └── label.txt
```

---

## 🚀 Cara Menjalankan

### 1. Clone Repository
```bash
git clone https://github.com/username/FruitScanning.git
cd FruitScanning
```

### 2. Install Dependensi
```bash
pip install -r requirements.txt
```

### 3. Jalankan Notebook
Buka `klasifikasi_buah_fresh_mild_rotten.ipynb` di Jupyter Notebook atau Google Colab.

> **Catatan:** Sesuaikan path dataset di Section 2 notebook sebelum menjalankan.

---

## 🏗️ Arsitektur Model

```
Model: FruitCNN
─────────────────────────────────────────
Conv2D(32, 3x3) → BatchNorm → MaxPooling
Conv2D(64, 3x3) → BatchNorm → MaxPooling
Conv2D(128, 3x3) → BatchNorm → MaxPooling
Conv2D(256, 3x3) → BatchNorm → GAP
Dense(256) → BatchNorm → Dropout(0.5)
Dense(3, softmax)
─────────────────────────────────────────
```

---

## 📊 Hasil Training

| Metrik | Nilai |
|--------|-------|
| Training Accuracy | ≥ 85% |
| Validation Accuracy | ≥ 85% |
| Test Accuracy | ≥ 85% |

---

## 🛠️ Teknologi

- **Python** 3.8+
- **TensorFlow / Keras** 2.x
- **scikit-learn** — evaluasi model
- **Matplotlib & Seaborn** — visualisasi
- **TensorFlow.js** — ekspor model web
- **TF-Lite** — ekspor model mobile

---

## 📦 Format Model yang Tersedia

| Format | Kegunaan |
|--------|----------|
| `saved_model/` | Backend Python / server |
| `tfjs_model/` | Web browser (JavaScript) |
| `tflite/model.tflite` | Android / iOS |

---

## 📝 Dataset

Dataset terdiri dari **±5.648 gambar** buah yang dibagi dengan rasio:
- **Train** : 70%
- **Validation** : 15%
- **Test** : 15%

---

## 👤 Author

**ferd1y**
- GitHub: [@ferd1y](https://github.com/ferd1y)

---

## 📄 Lisensi

Proyek ini menggunakan lisensi [MIT](LICENSE).

---

<p align="center">Dibuat dengan ❤️ menggunakan TensorFlow & Keras</p>
