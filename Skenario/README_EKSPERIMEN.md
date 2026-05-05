# 11 Skenario Eksperimen Optimasi Hyperparameter

Dokumentasi lengkap 11 skenario eksperimen untuk mendapatkan hyperparameter terbaik pada Neural Network untuk prediksi Risk Level.

> **Catatan**: Semua skenario menggunakan metode **Early Stopping** (patience=10, max epoch=200) untuk mencegah overfitting secara otomatis.

---

## 📋 Ringkasan Skenario

### ✅ Eksperimen 01: Baseline Configuration

**File**: `Eksperimen_01_Baseline.ipynb`

- **Learning Rate**: 0.001 (Standard)
- **Batch Size**: 32 (Standard)
- **Epochs**: 50 (Standard)
- **Dropout**: 0.3, 0.2 (Standard)
- **Network Layers**: 3 hidden layers
- **Tujuan**: Baseline untuk dibandingkan dengan eksperimen lainnya
- **Deskripsi**: Konfigurasi default dengan parameter standar

---

### 📈 Eksperimen 02: High Learning Rate

**File**: `Eksperimen_02_High_LR.ipynb`

- **Learning Rate**: 0.01 (10x lebih tinggi)
- **Batch Size**: 32
- **Epochs**: 50
- **Dropout**: 0.3, 0.2
- **Tujuan**: Mengecek konvergensi lebih cepat
- **Deskripsi**: Learning rate lebih tinggi → gradient update lebih agresif → kemungkinan overshoot

---

### 📉 Eksperimen 03: Low Learning Rate

**File**: `Eksperimen_03_Low_LR.ipynb`

- **Learning Rate**: 0.0001 (10x lebih rendah)
- **Batch Size**: 32
- **Epochs**: 50
- **Dropout**: 0.3, 0.2
- **Tujuan**: Konvergensi lebih lambat namun stabil
- **Deskripsi**: Learning rate lebih rendah → update lebih kecil → lebih hati-hati menghindari local minima

---

### 🎯 Eksperimen 04: Convergence with Early Stopping

**File**: `Eksperimen_04_Convergence_EarlyStopping.ipynb`

- **Learning Rate**: 0.001
- **Batch Size**: 32
- **Epochs**: Max 200 (dengan early stopping)
- **Dropout**: 0.3, 0.2
- **Early Stopping**: Patience=10, monitor validation loss
- **Tujuan**: Menemukan optimal convergence point secara otomatis
- **Deskripsi**: Model berhenti training ketika validation loss tidak improve selama 10 epoch, menghemat waktu dan mencegah overfitting

---

### 📐 Eksperimen 05: Shallow Network (Fewer Layers)

**File**: `Eksperimen_05_Shallow_Network.ipynb`

- **Learning Rate**: 0.001
- **Batch Size**: 32
- **Epochs**: 50
- **Dropout**: 0.3
- **Network**: 1 hidden layer (paling sederhana)
- **Architecture**: Input → 64 → Output (4 classes)
- **Tujuan**: Model paling sederhana, compare dengan deeper networks
- **Deskripsi**: Network minimal dengan hanya 1 hidden layer untuk melihat trade-off complexity vs performance

---

### 🔀 Eksperimen 06: Dataset Split - More Training Data (90-10)

**File**: `Eksperimen_06_DataSplit_0.1.ipynb`

- **Learning Rate**: 0.001
- **Batch Size**: 32
- **Epochs**: 50
- **Dropout**: 0.3, 0.2
- **Data Split**: Test=0.1 (90% train, 10% test)
- **Tujuan**: Maksimalkan training data, minimal validation
- **Deskripsi**: Test split lebih kecil → lebih banyak data untuk training → model bisa belajar lebih detail, namun test set kecil untuk evaluasi

---

### 🔀 Eksperimen 07: Dataset Split - More Validation Data (70-30)

**File**: `Eksperimen_07_DataSplit_0.3.ipynb`

- **Learning Rate**: 0.001
- **Batch Size**: 32
- **Epochs**: 50
- **Dropout**: 0.3, 0.2
- **Data Split**: Test=0.3 (70% train, 30% test)
- **Tujuan**: Validasi yang lebih robust dengan test set lebih besar
- **Deskripsi**: Test split lebih besar → evaluasi lebih comprehensive, namun training data lebih sedikit

---

### 📊 Eksperimen 08: With SMOTE (Data Oversampling Aktif)

**File**: `Eksperimen_08_With_SMOTE.ipynb`

- **Learning Rate**: 0.001
- **Batch Size**: 32
- **Epochs**: Max 200 (Early Stopping, patience=10)
- **Dropout**: 0.3, 0.2
- **SMOTE**: **Diaktifkan** — data diresample hingga kelas seimbang
- **Tujuan**: Melihat dampak SMOTE terhadap kemampuan generalisasi model
- **Deskripsi**: SMOTE men-generate sampel sintetis pada kelas minoritas sehingga distribusi kelas menjadi seimbang sebelum training. Hasilnya dibandingkan dengan Eksperimen 09 (tanpa SMOTE)

---

### 🚫 Eksperimen 09: Without SMOTE (Data Asli — No Oversampling)

**File**: `Eksperimen_09_No_SMOTE.ipynb`

- **Learning Rate**: 0.001
- **Batch Size**: 32
- **Epochs**: Max 200 (Early Stopping, patience=10)
- **Dropout**: 0.3, 0.2
- **SMOTE**: **TIDAK diaktifkan** — data asli dengan class imbalance
- **Tujuan**: Baseline tanpa resampling untuk dibandingkan dengan Eksperimen 08
- **Deskripsi**: Model dilatih langsung dengan distribusi kelas asli (imbalanced). Menunjukkan seberapa besar pengaruh class imbalance terhadap performa, terutama pada kelas minoritas

---

### 🏗️ Eksperimen 10: Deeper Network Architecture

**File**: `Eksperimen_10_Deeper_Network.ipynb`

- **Learning Rate**: 0.0005 (lebih rendah untuk network dalam)
- **Batch Size**: 32
- **Epochs**: 50
- **Dropout**: 0.2, 0.15, 0.1 (graduated)
- **Network**: 5 hidden layers (lebih dalam)
- **Architecture**:
  - Input → 256 → 128 → 64 → 32 → 16 → Output (4 classes)
- **Tujuan**: Menangkap pattern yang lebih kompleks
- **Deskripsi**: Network lebih dalam → bisa capture hierarchical features

---

### 🌳 Eksperimen 11: Medium Network Architecture

**File**: `Eksperimen_11_Medium_Network.ipynb`

- **Learning Rate**: 0.001
- **Batch Size**: 32
- **Epochs**: 50
- **Dropout**: 0.25, 0.15 (moderate)
- **Network**: 2 hidden layers (middle ground)
- **Architecture**:
  - Input → 128 → 64 → Output (4 classes)
- **Tujuan**: Keseimbangan antara Shallow (1 layer) dan Deep (5 layers)
- **Deskripsi**: Network sedang dengan 2 hidden layers → kompleksitas sedang, menghindari underfitting dan overfitting

---

## 📊 Matrik Perbandingan Hyperparameter

| Eksperimen         | LR         | Batch | Test Split | Dropout1 | Dropout2 | Layers | SMOTE        | EarlyStopping          | Fokus                         |
| ------------------ | ---------- | ----- | ---------- | -------- | -------- | ------ | ------------ | ---------------------- | ----------------------------- |
| 01 Baseline        | 0.001      | 32    | 0.2        | 0.3      | 0.2      | 3      | ✅ Ya        | ✅ patience=10          | Standard                      |
| 02 High LR         | **0.01**   | 32    | 0.2        | 0.3      | 0.2      | 3      | ✅ Ya        | ✅ patience=10          | Konvergensi Cepat             |
| 03 Low LR          | **0.0001** | 32    | 0.2        | 0.3      | 0.2      | 3      | ✅ Ya        | ✅ patience=10          | Stabilitas                    |
| 04 Convergence     | 0.001      | 32    | 0.2        | 0.3      | 0.2      | 3      | ✅ Ya        | ✅ patience=10          | Auto-Stop (Optimal)           |
| 05 Shallow Network | 0.001      | 32    | 0.2        | 0.3      | -        | **1**  | ✅ Ya        | ✅ patience=10          | Simplicity                    |
| 06 Split 0.1       | 0.001      | 32    | **0.1**    | 0.3      | 0.2      | 3      | ✅ Ya        | ✅ patience=10          | Max Train Data                |
| 07 Split 0.3       | 0.001      | 32    | **0.3**    | 0.3      | 0.2      | 3      | ✅ Ya        | ✅ patience=10          | Robust Validation             |
| **08 With SMOTE**  | 0.001      | 32    | 0.2        | 0.3      | 0.2      | 3      | **✅ Aktif** | ✅ patience=10          | **Dampak SMOTE**              |
| **09 No SMOTE**    | 0.001      | 32    | 0.2        | 0.3      | 0.2      | 3      | **❌ Tidak** | ✅ patience=10          | **Class Imbalance (Asli)**    |
| 10 Deeper Network  | 0.0005     | 32    | 0.2        | 0.2      | 0.15     | **5**  | ✅ Ya        | ✅ patience=10          | Hierarchical Features         |
| 11 Medium Network  | 0.001      | 32    | 0.2        | 0.25     | 0.15     | **2**  | ✅ Ya        | ✅ patience=10          | Balanced Architecture         |

---

## 🚀 Cara Menjalankan Eksperimen

### 1. **Buka Notebook Pilihan**

```
Buka file notebook (mis: Eksperimen_01_Baseline.ipynb) di VS Code atau Jupyter Notebook
```

### 2. **Run Semua Cells**

```
Jalankan semua cell dari atas ke bawah untuk melihat hasil training
```

### 3. **Analisis Hasil**

- Perhatikan grafik Loss dan Accuracy
- Lihat Classification Report untuk metrik detail (Precision, Recall, F1-Score)
- Bandingkan hasil dengan eksperimen lainnya

---

## 📈 Metrik yang Diharapkan Diperoleh

Setiap eksperimen akan menghasilkan:

1. **Training Curves**: Loss dan Accuracy per epoch
2. **Classification Report**: Precision, Recall, F1-Score per kelas
3. **Confusion Matrix**: Visualisasi prediksi vs actual
4. **Final Metrics**:
   - Final Training Loss
   - Final Training Accuracy
   - Final Validation Loss
   - Final Validation Accuracy

---

## 💡 Rekomendasi Workflow

### Fase 1: Learning Rate Optimization (Exp 02, 03, 04)

- Jalankan Exp 02, 03, 04 untuk menemukan learning rate optimal
- Perhatikan curve stability dan convergence speed
- Pilih learning rate yang memberikan training dan validation loss terbaik

### Fase 2: Network Architecture Search (Exp 05, 11, 01, 10)

- Jalankan dari shallow ke deep: Exp 05 (1 layer) → Exp 11 (2 layers) → Exp 01 (3 layers) → Exp 10 (5 layers)
- Cari sweet spot antara model complexity dan performance
- Hindari underfitting (shallow) dan overfitting (terlalu deep)

### Fase 3: Dataset Split Sensitivity (Exp 06, 01, 07)

- Jalankan Exp 06 (90-10), Exp 01 (80-20), Exp 07 (70-30)
- Lihat dampak train-test ratio terhadap generalization
- Pilih split yang memberikan validation performance terbaik

### Fase 4: Evaluasi Data Resampling — SMOTE vs No SMOTE (Exp 08, 09)

- Jalankan Exp 08 (With SMOTE) dan Exp 09 (No SMOTE) untuk melihat dampak class imbalance
- Bandingkan Classification Report per kelas, terutama kelas minoritas
- Perhatikan apakah Recall dan F1-Score kelas minoritas naik signifikan dengan SMOTE
- SMOTE biasanya meningkatkan performa pada dataset imbalanced

### Fase 5: Konvergensi Optimal (Exp 04)

- Semua eksperimen menggunakan Early Stopping (patience=10)
- Exp 04 secara khusus mengeksplor perilaku konvergensi dengan max epoch lebih besar
- Bandingkan epoch berhenti antar skenario untuk memahami kompleksitas tiap konfigurasi

---

## 📌 Tips Analisis

1. **Bandingkan Loss Curves**: Training loss yang turun tapi validation loss naik menunjukkan overfitting
2. **Lihat Metrik Per Kelas**: Apakah model balanced untuk semua 4 risk level?
3. **Confusion Matrix**: Kelas mana yang paling sulit diprediksi?
4. **Best Model Selection**: Kombinasikan metrics terbaik dari beberapa eksperimen

---

## 📝 Catatan Penting

- **Early Stopping**: Semua 11 skenario menggunakan early stopping (patience=10, max 200 epoch) untuk efisiensi training dan mencegah overfitting
- **SMOTE**: Eksperimen 01–07, 10, 11 menggunakan SMOTE. Eksperimen 08 & 09 dirancang khusus untuk membandingkan *with* vs *without* SMOTE
- Data preprocessing konsisten di semua skenario: imputation → encoding → scaling → (SMOTE jika aktif)
- Setiap notebook independen dan dapat dijalankan dalam urutan apapun
- Untuk hasil terbaik, jalankan setiap eksperimen dan bandingkan metrics secara sistematis
- **Perbandingan kunci**: Exp 08 vs 09 → dampak SMOTE; Exp 05/11/01/10 → dampak kedalaman arsitektur; Exp 02/03 → dampak learning rate
