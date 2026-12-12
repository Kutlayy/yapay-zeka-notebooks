# TNC Yapay Zeka Projeleri — Notebooklar

Hazırlayan: **Kutlay Kavkas**

| Proje | Eğitim | Colab |
|---|---|---|
| Öğrenci Başarı Tahmini (Geçti/Kaldı) | Yapay Zeka İçin Basitleştirilmiş Python | [Colab'da aç](https://colab.research.google.com/github/Kutlayy/yapay-zeka-notebooks/blob/main/Ogrenci_Basari_Tahmini.ipynb) |
| Meme Tümörü Teşhisinde ML (İyi/Kötü Huylu) | Makine ve Derin Öğrenme Uygulamaları | [Colab'da aç](https://colab.research.google.com/github/Kutlayy/yapay-zeka-notebooks/blob/main/Meme_Tumoru_Siniflandirma.ipynb) |

## Öğrenci Başarı Tahmini
Simüle edilmiş 150 öğrencilik veriyle (çalışma saati, uyku, devamsızlık, önceki not, ders dışı etkinlik) karar ağacı modeli. Test doğruluğu 0,71; “Kaldı” sınıfı recall 0,88. Notebook veriyi kendisi üretip `ogrenci_basari.csv` olarak kaydeder.

## Meme Tümörü Sınıflandırma
UCI Breast Cancer Wisconsin (Diagnostic) veri seti (569 örnek, 30 özellik). Logistic Regression, Random Forest ve SVM; 5 katlı çapraz doğrulama + GridSearch. Seçilen SVM: test accuracy 0,974, F1 0,963. Hata ve karar eşiği analizi dahil. *Eğitim amaçlıdır, klinik araç değildir.*

**Araçlar:** Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Google Colab
