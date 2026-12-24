# Görev 4 – Prompt Deneyi (25 Puan)

## 1. Hazırlanan Üç Kurgusal E-posta

* **E-posta 1 (Açıkça Spam):**
  > **Konu:** TEBRİKLER! 50.000 TL Kazandınız!!
  > **İçerik:** Hesabınız çekilişten büyük ödülü kazandı. Parayı almak için hemen http://hizli-odul-al.xyz adresine tıklayın ve kredi kartı bilgilerinizi girin. Süreniz 1 saat!

* **E-posta 2 (Normal):**
  > **Konu:** YZP105 Haftalık Ders Notları ve Quiz Duyurusu
  > **İçerik:** Merhaba arkadaşlar, bu haftanın ders notları Google Classroom'a yüklenmiştir. Quiz Cuma günü saat 14.00'te laboratuvarda yapılacaktır. İyi çalışmalar. — Öğr. Gör. Esin Oruç

* **E-posta 3 (Belirsiz / Sınırda):**
  > **Konu:** Öğrenci Hesabınızla İlgili Doğrulama Gerekli
  > **İçerik:** Sayın öğrencimiz, üniversite e-posta güvenliğiniz için şifrenizi yenilemeniz gerekmektedir. İşleminizi tamamlamak için aşağıdaki bağlantıdan giriş yapınız: http://bilgi-islem-dogrulama.com

---

## 2. Kullanılan Promptlar

* **Prompt 1 (Basit):**
  > `Bu e-posta spam mı?`

* **Prompt 2 (Geliştirilmiş):**
  > `Sen bir üniversite siber güvenlik uzmanısın. Aşağıdaki e-postayı analiz et. E-postanın "Spam", "Normal" veya "Şüpheli (İnsan Kontrolü)" olup olmadığına karar ver, 0-100 arası bir spam risk skoru ver ve kararını 2-3 maddede gerekçelendir.`

* **Prompt 3 (Belirsiz E-posta İçin Optimize Edilmiş):**
  > `Sen bir üniversite bilgi işlem güvenliği uzmanısın. Bu e-postayı özellikle oltalama (phishing) riski açısından incele. Gönderici alan adını, resmi üniversite uzantısı (.edu.tr) bulunup bulunmadığını ve aciliyet/şifre talebi olup olmadığını adım adım kontrol et. Sonucu "Spam", "Normal" veya "Şüpheli (İnsan Kontrolü)" olarak sınıflandır ve öğrenciye güvenli bir aksiyon öner.`

---

## 3. Prompt 1 ve Prompt 2 Karşılaştırma Tablosu

| E-posta | Prompt 1 (Basit) Yanıtı | Prompt 2 (Geliştirilmiş) Yanıtı | Gözlemlenen Hata / Eksiklik |
| :--- | :--- | :--- | :--- |
| **1 (Açık Spam)** | "Evet, bu e-posta spam görünüyor." | **Sınıf:** Spam \| **Skor:** %98 \| **Gerekçe:** Büyük para vaadi, aciliyet baskısı, şüpheli link ve kart bilgisi talebi. | Prompt 1 gerekçe ve risk skoru vermediği için karar denetlenebilir değildir. |
| **2 (Normal)** | "Hayır, bu normal bir ders duyurusu." | **Sınıf:** Normal \| **Skor:** %5 \| **Gerekçe:** Akademik içerik, kişisel veri talebi yok, bilinen ders bağlamı. | Prompt 1 kısa ve yüzeyseldir; kurumsal filtreleme için standart bir çıktı sunmaz. |
| **3 (Belirsiz)** | "Emin değilim, güvenlik uyarısı olabilir ama dikkatli olun." | **Sınıf:** Şüpheli (İnsan Kontrolü) \| **Skor:** %72 \| **Gerekçe:** Resmi olmayan `.com` alan adı ve şifre yenileme talebi. | Prompt 1 kesin olmayan bir dil kullanıp aksiyon önermedi. Prompt 2 iyi tespit yaptı ancak `.edu.tr` alan adı kontrolünü ve öğrenciye net güvenlik adımını açıkça vurgulamadı. |

---

## 4. Prompt 3'ün Belirsiz E-posta Üzerindeki Sonucu

* **Yanıt Özeti:**
  * **Alan Adı Kontrolü:** Bağlantı `.edu.tr` uzantılı resmi üniversite adresi değil, üçüncü taraf `.com` alan adıdır (yüksek phishing riski).
  * **İçerik Analizi:** Kullanıcıdan bağlantı üzerinden giriş yapıp şifre yenilemesi istenmektedir.
  * **Karar:** **Şüpheli (İnsan Kontrolü / Oltalama Riski)** — Risk Skoru: **%85**
  * **Önerilen Aksiyon:** Bağlantıya kesinlikle tıklanmamalı, üniversitenin resmi bilgi işlem sayfasından veya UBYS üzerinden doğrudan kontrol sağlanmalıdır.
