# BMM4111 Makine Öğrenmesi — Dönem Ödevi

**Öğrenci:** Ayşenur Ebrar Gündüz

Bir veri kümesi üzerinde üç problem: **sınıflandırma**, **regresyon** ve **kümeleme**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AysenurGunduz/bmm4111-student-depression/blob/main/bmm4111_student_depression.ipynb)

## Veri kümesi
**Student Depression Detection Dataset**: 4.464 öğrenci, 12 özellik ve `Depression` hedefi.
- Kaggle: https://www.kaggle.com/datasets/mkhoirulmustaqim/student-depression-detection-dataset
- Orijinal kaynak (Mendeley Data): https://data.mendeley.com/datasets/xn9cb5zpgg (DOI: 10.17632/xn9cb5zpgg)

| Görev | Hedef | Modeller |
|---|---|---|
| Sınıflandırma | `Depression` (Yes/No) | Baseline, Lojistik Regresyon, Random Forest, ANN (MLP) |
| Regresyon | `Cost_without_study` | Baseline, Ridge, Random Forest, ANN (MLP) |
| Kümeleme | yok | K-Means (k, dirsek yöntemi ve silhouette ile seçildi) |

## Depo içeriği
```
bmm4111_student_depression.ipynb   # tüm kod, açıklamalar ve çıktılar
Student_Depression_Dataset.csv # veri dosyası
README.md
```

## Çalıştırma
**Google Colab ile:**
1. Yukarıdaki **Open in Colab** düğmesine tıklayın.
2. *Runtime → Run all* seçin. Veri bu depodan otomatik olarak okunur, dosya yüklemeye gerek yoktur.

**Kendi bilgisayarınızda:**
```bash
git clone https://github.com/AysenurGunduz/bmm4111-student-depression.git
cd bmm4111-student-depression
pip install "scikit-learn>=1.5" pandas numpy matplotlib seaborn jupyter
jupyter notebook bmm4111_student_depression.ipynb
```

## Yeniden üretilebilirlik
- Tüm rastgele işlemlerde `SEED = 42` kullanılır (bölme, CV ve modeller).
- Ön işleme (`StandardScaler`, `OneHotEncoder`) `Pipeline` içinde yalnızca eğitim verisinden öğrenilir.
- Test kümesi yalnızca son değerlendirmede kullanılır.
- `TunedThresholdClassifierCV` için scikit-learn 1.5 veya üstü gerekir.
