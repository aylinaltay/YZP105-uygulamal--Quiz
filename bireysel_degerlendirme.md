# Görev 5 – Bireysel Değerlendirme (10 Puan)

**Kullanılan Veri Seti Aralığı:** 3–5

1. **Hesaplamalar sırasında hangi sonuca ulaşmak sizi şaşırttı?**
   * Veri setinde gerçek spam tespit etme oranı (**%70**) ilk bakışta fena görünmese de, spam olarak işaretlenen e-postaların yalnızca **%53,85'inin (35/65)** gerçekten spam çıkması beni şaşırttı. Yani sistemin "spam" dediği neredeyse her iki e-postadan biri aslında normaldi.

2. **Yapay zekânın ürettiği hangi cevabı yetersiz buldunuz?**
   * Görev 4'te kullandığım **basit prompta** belirsiz e-posta için verilen *"Emin değilim, dikkatli olun"* yanıtını yetersiz buldum. Çünkü hem alan adı kontrolü yapmadı hem de risk skoru veya somut bir aksiyon planı sunmadı.

3. **İnsan kontrolünün gerekli olduğu bir durum belirleyiniz.**
   * Görev 4'teki 3. e-posta gibi üniversite bilgi işlem biriminden gelmiş gibi görünen ancak `.edu.tr` yerine farklı bir uzantı içeren şifre/hesap doğrulama mailleri ile Görev 3'teki **%40–%89** arası skor alan sınırda e-postalar mutlaka insan kontrolüne (bilgi işlem veya kullanıcı incelemesine) yönlendirilmelidir.

4. **Sistemi geliştirme imkânınız olsaydı ilk olarak neyi değiştirirdiniz?**
   * İlk olarak **yanlış pozitif (FP) oranını** (%15) düşürmeye odaklanırdım. Bunu yapmak için de yalnızca ikili (spam/normal) karar yerine **Sistem 2'deki gibi 3 kademeli bir karar mekanizması** (Normal / İnsan Kontrolü / Spam) ve gönderici alan adı doğrulaması eklerdim.
