# BMM4111 Makine Öğrenmesi: Dönem Ödevi

**Öğrenci:** Ayşenur Ebrar Gündüz

Bir veri kümesi üzerinde üç problem: **sınıflandırma**, **regresyon** ve **kümeleme**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AysenurGunduz/bmm4111-student-depression/blob/main/bmm4111_student_depression.ipynb)

## Veri kümesi
**Student Depression Detection Dataset**: 4.464 öğrenci, 12 özellik ve `Depression` hedefi.
- Kaggle: https://www.kaggle.com/datasets/mkhoirulmustaqim/student-depression-detection-dataset
- Orijinal kaynak (Mendeley Data): https://data.mendeley.com/datasets/xn9cb5zpgg (DOI: 10.17632/xn9cb5zpgg)
- Lisans: CC BY 4.0. Bu lisans, kaynak gösterilerek verinin paylaşılmasına izin verir. Bu yüzden CSV dosyası depoya da eklendi. Colab'da defter veriyi doğrudan Kaggle'dan indirir (`kagglehub`, hesap veya API anahtarı gerekmez); Kaggle'a erişilemezse bu depodaki CSV'yi kullanır. Depo clone edildiyse yerel CSV okunur.

| Görev | Hedef | Modeller |
|---|---|---|
| Sınıflandırma | `Depression` (Yes/No) | Baseline, Lojistik Regresyon, Random Forest, ANN (MLP) |
| Regresyon | `Cost_without_study` | Baseline, Ridge, Random Forest, ANN (MLP) |
| Kümeleme | yok | K-Means (k, dirsek yöntemi ve silhouette ile seçildi) |

Bir görevin hedefi diğer görevlerde özellik olarak kullanılmaz. `Health_condition` depresyon etiketini neredeyse birebir belirlediği için yalnız sınıflandırmada X'ten çıkarıldı (defter, Bölüm 2.2 ve 3.6).

## Sonuçlar
Test kümesi: verinin %20'si (893 öğrenci), `random_state = 42`. CV: yalnız eğitim kümesinde 5 katlı.

### Sınıflandırma (`Depression`, ölçüt: F1, "Yes" sınıfı)
| Model | CV | Eğitim | Test | Yorum |
|---|---|---|---|---|
| Baseline (en sık sınıf) | 0,000 | 0,000 | 0,000 | Hiç "Yes" demiyor |
| Lojistik Regresyon | 0,510 | 0,520 | 0,481 | Dengeli, sınırlı |
| Random Forest | 0,540 | 0,672 | 0,522 | En iyi, hafif aşırı uyum |
| Yapay Sinir Ağı (MLP) | 0,512 | 0,523 | 0,472 | Dengeli |

Random Forest (test): accuracy 0,664 · precision 0,423 · recall 0,683 · F1 0,522

### Regresyon (`Cost_without_study`, hücreler: eğitim / test)
| Model | CV (RMSE) | MAE | MSE (×10⁶) | RMSE | R² | MAPE | Yorum |
|---|---|---|---|---|---|---|---|
| Baseline (ortalama) | 6.671 | 5.431 / 5.308 | 44,5 / 42,5 | 6.670 / 6.516 | 0,00 / 0,00 | – | Karşılaştırma |
| Ridge | 4.854 | 3.771 / 3.767 | 23,2 / 23,6 | 4.813 / 4.862 | 0,48 / 0,44 | – | Eksik uyum |
| Random Forest | 4.160 | 2.390 / 3.002 | 10,5 / 17,2 | 3.245 / 4.144 | 0,76 / 0,60 | – | En iyi, aşırı uyum |
| Yapay Sinir Ağı (MLP) | 4.449 | 3.179 / 3.326 | 17,3 / 19,8 | 4.162 / 4.446 | 0,61 / 0,53 | – | Orta, dengeli |

MAPE hesaplanmadı: hedefte 0 ve sıfıra çok yakın değerler var.

### Kümeleme (K-Means)
| k | Silhouette | Küme boyutları |
|---|---|---|
| 2 (en yüksek silhouette) | 0,122 | 2.257 / 2.207 |

Sayılar `scikit-learn 1.10` ile alınmıştır; ayrıntılar ve grafikler defterdedir.

## Depo içeriği
```
bmm4111_student_depression.ipynb   # tüm kod, açıklamalar ve çıktılar
Student_Depression_Dataset.csv     # veri dosyası (Kaggle'dan indirilen orijinal dosya)
requirements.txt                   # kütüphane sürümleri
README.md
```

## Çalıştırma
**Google Colab ile:**
1. Yukarıdaki **Open in Colab** düğmesine tıklayın.
2. *Runtime → Run all* seçin. Veri Kaggle'dan otomatik indirilir (yedek: bu depodaki CSV). Dosya yüklemeye veya API anahtarına gerek yoktur.

**Kendi bilgisayarınızda:**
```bash
git clone https://github.com/AysenurGunduz/bmm4111-student-depression.git
cd bmm4111-student-depression
pip install -r requirements.txt
jupyter notebook bmm4111_student_depression.ipynb
```

## Yeniden üretilebilirlik
- Tüm rastgele işlemlerde `SEED = 42` kullanılır (bölme, CV ve modeller).
- Ön işleme (`StandardScaler`, `OneHotEncoder`) `Pipeline` içinde yalnızca eğitim verisinden öğrenilir.
- Test kümesi yalnızca son değerlendirmede kullanılır.
- scikit-learn 1.9 veya üstü kullanılmalıdır. Daha eski sürümlerde (ör. 1.6) Random Forest skorları binde birkaç farklı çıkabilir. Defterin kurulum hücresi Colab'da uygun sürümü kurar.
