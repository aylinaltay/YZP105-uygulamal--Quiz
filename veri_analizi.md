# Görev 1 – Veri Analizi ve Olasılık (25 Puan)

**Kullanılan Veri Seti Aralığı:** 3–5

## 1. Verilen Değerler
* Toplam e-posta sayısı ($N$) = **250**
* Gerçek spam e-posta sayısı = **50**
* Sistem tarafından spam olarak işaretlenen toplam e-posta sayısı = **65**
* Tespit edilemeyen gerçek spam sayısı ($FN$ - False Negative) = **15**

## 2. Temel Sınıflandırma Sayılarının Hesaplanması

* **Gerçek normal (spam olmayan) e-posta sayısı:**
  $$\text{Gerçek Normal} = 250 - 50 = 200$$

* **Doğru tespit edilen spam e-posta sayısı ($TP$ - True Positive):**
  $$TP = \text{Gerçek Spam} - FN = 50 - 15 = 35$$

* **Yanlışlıkla spam olarak işaretlenen normal e-posta sayısı ($FP$ - False Positive):**
  $$FP = \text{Spam Olarak İşaretlenen} - TP = 65 - 35 = 30$$

* **Doğru sınıflandırılan normal e-posta sayısı ($TN$ - True Negative):**
  $$TN = \text{Gerçek Normal} - FP = 200 - 30 = 170$$

* **Sağlama (Toplam Kontrolü):**
  $$TP + FP + FN + TN = 35 + 30 + 15 + 170 = 250 \quad \checkmark$$

## 3. Dört Sınıflandırma Sonucunu İçeren Tablo (Karışıklık Matrisi)

| Gerçek Durum \ Sistem Kararı | Spam Olarak İşaretlendi | Normal Olarak İşaretlendi | Toplam |
| :--- | :---: | :---: | :---: |
| **Gerçek Spam** | **35** (Doğru Pozitif / TP) | **15** (Tespit Edilemeyen Spam / FN) | **50** |
| **Gerçek Normal** | **30** (Yanlış Pozitif / FP) | **170** (Doğru Negatif / TN) | **200** |
| **Toplam** | **65** | **185** | **250** |

## 4. Olasılık Hesaplamaları

### a) Bir e-postanın gerçekten spam olma olasılığı
$$P(\text{Gerçek Spam}) = \frac{\text{Gerçek Spam Sayısı}}{\text{Toplam E-posta Sayısı}} = \frac{50}{250} = \frac{1}{5} = 0,20 = \%20$$

### b) Gerçek bir spam e-postanın sistem tarafından tespit edilme olasılığı (Duyarlılık / Recall)
$$P(\text{Tespit} \mid \text{Gerçek Spam}) = \frac{TP}{TP + FN} = \frac{35}{50} = \frac{7}{10} = 0,70 = \%70$$

### c) Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı (Kesinlik / Precision)
$$P(\text{Gerçek Spam} \mid \text{Spam İşaretli}) = \frac{TP}{TP + FP} = \frac{35}{65} = \frac{7}{13} \approx 0,5385 = \%53,85$$

### d) Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı (Yanlış Pozitif Oranı / FPR)
$$P(\text{Spam İşaretli} \mid \text{Gerçek Normal}) = \frac{FP}{FP + TN} = \frac{30}{200} = \frac{3}{20} = 0,15 = \%15$$
