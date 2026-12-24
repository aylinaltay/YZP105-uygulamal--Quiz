# Görev 2 – Yapay Zekânın Hatalarını Bulma (20 Puan)

**Kullanılan Veri Seti Aralığı:** 3–5

---

### İfade 1: "Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır."
* **Değerlendirme:** **Yanlış**
* **Neden ve Sayısal Doğrulama:** Sistem 250 e-postanın tamamını doğru sınıflandırmamıştır.
  * Doğru sınıflandırılanlar: $TP + TN = 35 + 170 = 205$ e-posta ($\frac{205}{250} = \%82$ doğruluk).
  * Hatalı sınıflandırılanlar: $FP + FN = 30 + 15 = 45$ e-posta ($\frac{45}{250} = \%18$ hata).
* **Düzeltilmiş İfade:** "Toplam 250 e-postanın 205'i (%82) doğru, 45'i (%18) hatalı sınıflandırılmıştır."

---

### İfade 2: "Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır."
* **Değerlendirme:** **Yanlış**
* **Neden ve Sayısal Doğrulama:** Bu iki kavram birbirinden farklıdır. İlki **Duyarlılık (Recall)**, ikincisi **Kesinlik (Precision)** metriğidir ve paydaları farklı olduğu için eşit olmak zorunda değildir.
  * Duyarlılık (Recall): $\frac{35}{50} = \%70$
  * Kesinlik (Precision): $\frac{35}{65} \approx \%53,85$
  * Görüldüğü üzere $\%70 \neq \%53,85$.
* **Düzeltilmiş İfade:** "Gerçek spamların tespit edilme olasılığı (duyarlılık) ile spam işaretlenen bir e-postanın gerçek spam olma olasılığı (kesinlik) farklı metriklerdir ve çoğu zaman eşit değildir."

---

### İfade 3: "Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz."
* **Değerlendirme:** **Yanlış**
* **Neden:** Güven skoru bir kesinlik garantisi değil, olasılıksal bir tahmindir. Model %95 güven verdiğinde istatistiksel olarak hâlâ %5 oranında hata yapma ihtimali vardır. Ayrıca modelin eğitim verisine bağlı olarak aşırı özgüvenli (yanlış kalibre edilmiş) tahminler üretmesi de mümkündür.
* **Düzeltilmiş İfade:** "Bir modelin %95 güven skoru vermesi yüksek olasılığa işaret eder; ancak yanlış karar verme ihtimali tamamen sıfır değildir (%5 hata payı her zaman vardır)."

---

### İfade 4: "Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir."
* **Değerlendirme:** **Yanlış**
* **Neden ve Sayısal Doğrulama:** Özellikle bir üniversite ortamında; sınav tarihleri, burs sonuçları, staj onayları veya ödev duyuruları gibi kritik normal e-postaların spam klasörüne düşmesi ciddi mağduriyetlere yol açar. Veri setimizde 200 normal e-postanın **30'u (%15)** yanlışlıkla spam olarak işaretlenmiştir; bu oldukça yüksek ve kritik bir orandır.
* **Düzeltilmiş İfade:** "Normal bir e-postanın yanlışlıkla spam klasörüne düşmesi (yanlış pozitif), önemli bilgi kaybına yol açabileceği için oldukça ciddidir ve en aza indirilmelidir."

---

### İfade 5: "Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur."
* **Değerlendirme:** **Yanlış**
* **Neden ve Sayısal Doğrulama:** Yapay zekâ modelleri olasılık temelli çalışır ve hata yapabilir. Veri setimizde 45 e-posta (%18) hatalı sınıflandırılmıştır. Özellikle modelin kararsız kaldığı eşik değerlere yakın e-postalarda ve kritik kurumsal iletişimde insan denetimi (human-in-the-loop) şarttır.
* **Düzeltilmiş İfade:** "Yapay zekâ sistemleri hata yapabildiğinden, özellikle belirsiz durumlarda ve kritik kararlarda insan kontrolü gereklidir."
