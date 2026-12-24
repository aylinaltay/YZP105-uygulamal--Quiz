
# Görev 3 – Karar Mekanizması Tasarlama (20 Puan)

## 1. İki Sistemin Tanımı ve Karar Aralıkları

* **Sistem 1 (Agresif Spam Engelleme):** Daha fazla spam mesajı engellemeyi amaçlar. Düşük bir spam eşiği kullanarak şüpheli e-postaları doğrudan spam olarak işaretler.
  * **Spam:** `%60 – %100`
  * **İnsan Kontrolü:** `%35 – %59`
  * **Normal:** `%0 – %34`

* **Sistem 2 (Normal E-postayı Koruma):** Normal mesajların yanlışlıkla engellenmesini (yanlış pozitif / FP) azaltmayı amaçlar. Yalnızca çok yüksek güvenli mesajları doğrudan spam'e atar, orta skorlu mesajları insan kontrolüne yönlendirir.
  * **Spam:** `%90 – %100`
  * **İnsan Kontrolü:** `%40 – %89`
  * **Normal:** `%0 – %39`

## 2. Altı E-postanın Karşılaştırmalı Değerlendirme Tablosu

| E-posta | Spam Skoru | Sistem 1 Kararı (Spam Odaklı) | Sistem 2 Kararı (Normal Odaklı) |
| :---: | :---: | :---: | :---: |
| **A** | %98 | Spam | Spam |
| **B** | %85 | Spam | İnsan Kontrolü |
| **C** | %67 | Spam | İnsan Kontrolü |
| **D** | %52 | İnsan Kontrolü | İnsan Kontrolü |
| **E** | %29 | Normal | Normal |
| **F** | %8 | Normal | Normal |

## 3. Hangi Sistemi Tercih Ederdim ve Neden?

Bir **üniversite ortamı** için **Sistem 2'yi** tercih ederim.
* **Gerekçesi:** Görev 1'deki veri setimizde (3–5) zaten normal e-postaların **%15'i (30/200)** yanlışlıkla spam olarak işaretlenmiştir. Öğrencilerin sınav, burs, kayıt veya ders duyurularını kaçırmasının maliyeti, birkaç spam mesajın gelen kutusuna düşmesinden çok daha yüksektir. Sistem 2, **%85 (B)** ve **%67 (C)** gibi kesin olmayan skorlardaki mesajları doğrudan engellemek yerine **insan kontrolüne** göndererek kritik bilgi kaybını önler.
