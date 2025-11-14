# 🏆 ImpactAnalytics Hackathon 2024 – Rank 2 (EnsembleHarmony)

**Team:** EnsembleHarmony  
**Participant:** Karthik G Shanmugasundaram  
**Event Dates:** July 25–28, 2024  
**Organizer:** ImpactAnalytics  
**Track:** Chest Disease Prediction using Structured and Unstructured Data  
🏅 **Recognition:** Featured by *Great Learning* on [LinkedIn ↗](https://www.linkedin.com/feed/update/urn:li:activity:7234823273421619200) for top performance and innovation.

---

## 📋 Problem Statement

Develop an automated diagnostic system to detect and classify chest diseases (Class 0 and Class 1) using **chest X-ray images** and **basic medical records**.  
The challenge required combining **structured data (CSV)** and **unstructured image data** to achieve the highest possible validation accuracy and generalization.

---

## 🧩 Dataset

- **Structured data:** `train_set.csv`, `test_set.csv`
  - Key columns: `Image Index`, `Patient ID`, `Patient Age`, `Patient Gender`, `Follow-up`, `View Position`, `OriginalImage_Width`, `OriginalImage_Height`, `OriginalImagePixelSpacing_x`, `OriginalImagePixelSpacing_y`
- **Unstructured data:** Chest X-ray images  
  [Dataset Link ↗](https://drive.google.com/drive/folders/1UjhrocBCNwylCjv_n6k--KQuwd7K5t_e?usp=sharing)

---

## 🧠 Model Architecture

### 1. **Data Preparation**
- Filled missing structured data using column-wise means.
- Normalized grayscale images to `[0, 1]` and replicated to 3 channels.

### 2. **Base Models**
- **CheXNet (DenseNet121 backbone)**  
  - Loaded pretrained weights from NIH ChestX-ray14 dataset.   
  - Added Dense(896, ReLU) → Dropout(0.6).  
  - All convolutional layers frozen for transfer learning.
- **MLP for Structured Data**  
  - Dense(192, ReLU, L2) → Dropout(0.4) → Dense(32, ReLU, L2).

### 3. **Fusion and Output**
- Concatenated outputs of [CheXNet](https://www.kaggle.com/code/smolboi96/recreatingchexnet?select=CheXNet2.hdf5) and MLP.  
- Added fusion layers: Dense(256) → Dense(96) → Dense(2, Softmax).

[Best trained model](https://drive.google.com/file/d/1uZhuEtTJTJ1HT_kKh29s3ziV5qTX_dKP/view?usp=sharing) (~548MB)
---

## ⚙️ Training Strategy

- **Optimizer:** Adam  
- **Initial Learning Rate:** 2e-5  
- **Batch Sizes Explored:** 16, 20, 24  
- **Callbacks:** ModelCheckpoint, EarlyStopping, ReduceLROnPlateau  
- **Data Augmentation:** Tested (rotations, shifts, flips) but omitted in final setup due to performance degradation.

---

## 📈 Results

| Configuration | Batch Size | LR | Best Val Accuracy | Best Val Loss |
|----------------|------------|----|-------------------|---------------|
| Initial setup | 24 | 2e-5 | 0.8804 | 0.3026 |
| Tuned (final) | 20 | 2e-5 | **0.8813** | **0.2978** |

Final leaderboard accuracy: **0.8677 (Rank 2 overall)**  
Top score: 0.8698 (Diwahar A K)

---

## 🧪 Key Observations

- Medium batch size (20) balanced gradient stability and generalization.  
- Validation loss reduction indicated improved model confidence.  
- Combined modalities (MLP + CNN) outperformed individual streams.  
- Augmentation reduced accuracy, suggesting domain sensitivity in medical imaging.

---


---

## 🧰 Tech Stack

- **Python**
- **TensorFlow / Keras**
- **NumPy, Pandas**
- **Matplotlib / Seaborn**

---

## 🏁 Outcome

Ranked **2nd overall** in the ImpactAnalytics Hackathon 2024.  
Leaderboard Accuracy: **0.8677**  
Model validated on unseen test data (test set not publicly released).  
🏅 **Recognition:** Featured by *Great Learning* on [LinkedIn ↗](https://www.linkedin.com/feed/update/urn:li:activity:7234823273421619200) for top performance and innovation.

---

## 📜 Citation

> Karthik G Shanmugasundaram (2024). *EnsembleHarmony – Rank 2 Solution, ImpactAnalytics Hackathon (Chest Disease Prediction).*

---

## 📚 References

1. Rajpurkar P., Irvin J., Zhu K., et al. *CheXNet: Radiologist-Level Pneumonia Detection on Chest X-Rays with Deep Learning.* arXiv (2017). [arxiv.org/abs/1711.05225](https://arxiv.org/abs/1711.05225)  
2. “CheXNet Explained.” Papers With Code – Architecture and Dataset Summary. [paperswithcode.com/method/chexnet](https://paperswithcode.com/method/chexnet)  
3. “A Review of Recent Advances in Deep Learning Models for Chest Radiography.” *Frontiers in Public Health* / PMC (2023). [pmc.ncbi.nlm.nih.gov/articles/PMC9818166](https://pmc.ncbi.nlm.nih.gov/articles/PMC9818166)  
4. “AI-Driven Thoracic X-Ray Diagnostics: Transformative Transfer Learning.” *Diagnostics* / PMC (2024). [pmc.ncbi.nlm.nih.gov/articles/PMC11355475](https://pmc.ncbi.nlm.nih.gov/articles/PMC11355475)


