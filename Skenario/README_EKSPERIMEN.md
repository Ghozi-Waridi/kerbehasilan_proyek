# 11 Skenario Eksperimen Optimasi Hyperparameter

Dokumentasi lengkap 11 skenario eksperimen untuk mendapatkan hyperparameter terbaik pada Neural Network untuk prediksi Risk Level.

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

### 🎯 Eksperimen 08: High Dropout (Aggressive Regularization)

**File**: `Eksperimen_08_High_Dropout.ipynb`

- **Learning Rate**: 0.001
- **Batch Size**: 32
- **Epochs**: 50
- **Dropout**: 0.5, 0.4 (Agresif)
- **Tujuan**: Mengurangi overfitting secara maksimal
- **Deskripsi**: Dropout lebih tinggi → lebih banyak neuron yang di-drop → regularization lebih kuat

---

### 🎲 Eksperimen 09: Low Dropout (Minimal Regularization)

**File**: `Eksperimen_09_Low_Dropout.ipynb`

- **Learning Rate**: 0.001
- **Batch Size**: 32
- **Epochs**: 50
- **Dropout**: 0.1, 0.05 (Minimal)
- **Tujuan**: Model dapat menggunakan lebih banyak neurons
- **Deskripsi**: Dropout minimal → hampir semua neuron aktif → model bisa lebih kompleks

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

| Eksperimen         | LR         | Batch | Test Split | Dropout1 | Dropout2 | Layers | Fokus                 |
| ------------------ | ---------- | ----- | ---------- | -------- | -------- | ------ | --------------------- |
| 01 Baseline        | 0.001      | 32    | 0.2        | 0.3      | 0.2      | 3      | Standard              |
| 02 High LR         | **0.01**   | 32    | 0.2        | 0.3      | 0.2      | 3      | Konvergensi Cepat     |
| 03 Low LR          | **0.0001** | 32    | 0.2        | 0.3      | 0.2      | 3      | Stabilitas            |
| 04 Convergence     | 0.001      | 32    | 0.2        | 0.3      | 0.2      | 3      | Auto-Stop (Optimal)   |
| 05 Shallow Network | 0.001      | 32    | 0.2        | 0.3      | -        | **1**  | Simplicity            |
| 06 Split 0.1       | 0.001      | 32    | **0.1**    | 0.3      | 0.2      | 3      | Max Train Data        |
| 07 Split 0.3       | 0.001      | 32    | **0.3**    | 0.3      | 0.2      | 3      | Robust Validation     |
| 08 High Dropout    | 0.001      | 32    | 0.2        | **0.5**  | **0.4**  | 3      | Anti-Overfitting      |
| 09 Low Dropout     | 0.001      | 32    | 0.2        | **0.1**  | **0.05** | 3      | Kompleksitas          |
| 10 Deeper Network  | 0.0005     | 32    | 0.2        | 0.2      | 0.15     | **5**  | Hierarchical Features |
| 11 Medium Network  | 0.001      | 32    | 0.2        | 0.25     | 0.15     | **2**  | Balanced Architecture |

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

### Fase 4: Regularization Fine-tuning (Exp 09, 08)

- Setelah menemukan LR dan architecture optimal, test regularization
- Exp 09 untuk model yang underfitting
- Exp 08 untuk model yang overfitting

### Fase 5: Konvergensi Optimal (Exp 04)

- Gunakan early stopping untuk training yang lebih efficient
- Bandingkan dengan fixed epochs untuk melihat improvement

---

## 📌 Tips Analisis

1. **Bandingkan Loss Curves**: Training loss yang turun tapi validation loss naik menunjukkan overfitting
2. **Lihat Metrik Per Kelas**: Apakah model balanced untuk semua 4 risk level?
3. **Confusion Matrix**: Kelas mana yang paling sulit diprediksi?
4. **Best Model Selection**: Kombinasikan metrics terbaik dari beberapa eksperimen

---

## 📝 Catatan Penting

- Semua eksperimen menggunakan dataset yang sama dengan SMOTE resampling untuk mengatasi class imbalance
- Data preprocessing konsisten: imputation → encoding → scaling → SMOTE
- Setiap notebook independen dan dapat dijalankan dalam urutan apapun
- Untuk hasil terbaik, jalankan setiap eksperimen dan bandingkan metrics secara sistematis
