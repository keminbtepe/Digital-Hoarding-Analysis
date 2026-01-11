# 📊 Dijital İstifçilik Davranışı Analizi (Digital Hoarding Analysis)

Bu proje, üniversite öğrencilerinin **dijital istifçilik** (gereksiz dijital dosyaları biriktirme ve silememe) davranışlarını etkileyen faktörleri belirlemek amacıyla gerçekleştirilmiştir.

Veriler **Google Forms** aracılığıyla toplanmış, **Excel** ile temizlenmiş ve **IBM SPSS Statistics 27** kullanılarak analiz edilmiştir.

---

### 🛠️ Kullanılan Teknolojiler ve Yöntemler

<div align="left">
  <img src="https://img.shields.io/badge/IBM_SPSS-Statistics-052FAD?style=for-the-badge&logo=ibm&logoColor=white" />
  <img src="https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" />
  <img src="https://img.shields.io/badge/Google_Forms-Anket-7248B9?style=for-the-badge&logo=googleforms&logoColor=white" />
</div>

**Uygulanan İstatistiksel Testler:**
* Normallik Testleri (Kolmogorov-Smirnov & Shapiro-Wilk)
* Güvenilirlik Analizi (Cronbach's Alpha)
* Bağımsız Örneklem T-Testi (Independent Samples T-Test)
* Tek Yönlü Varyans Analizi (One-Way ANOVA & Scheffe Post-Hoc)
* Pearson Korelasyon Analizi
* Basit Doğrusal Regresyon (Linear Regression)
* Açımlayıcı Faktör Analizi (EFA - Principal Component Analysis)

---

### 📂 Veri Seti ve Örneklem

* **Veri Kaynağı:** [Dijital İstifçilik Anketi](https://forms.gle/SyjrdQTKHry1YpNDA)
* **Katılımcı Sayısı:** N = 57
* **Hedef Kitle:** Üniversite öğrencileri (Farklı fakülte ve bölümlerden)
* **Veri Dağılımı:** Kolmogorov-Smirnov testi sonucunda $p = 0.200 > 0.05$ bulunduğu için verilerin **Normal Dağılım** gösterdiği kanıtlanmış ve parametrik testler uygulanmıştır.

---

### 📈 Temel Analiz Bulguları

#### 1. Ölçek Güvenilirliği
Ankette kullanılan ölçeğin iç tutarlılığı test edilmiş ve **Cronbach's Alpha** katsayısı **0.804** bulunmuştur. Bu sonuç, ölçeğin yüksek derecede güvenilir olduğunu göstermektedir.

#### 2. Cinsiyet Farklılığı (T-Testi)
*"Erkekler ve kadınlar arasında dijital istifçilik davranışı açısından fark var mı?"* sorusu incelenmiştir.
* **Sonuç:** $p = 0.588 > 0.05$
* **Yorum:** Cinsiyetin dijital istifçilik düzeyleri üzerinde istatistiksel olarak anlamlı bir etkisi **yoktur**.

#### 3. Telefon Hafızası Etkisi (Korelasyon & Regresyon)
*"Telefon hafızası (GB) arttıkça istifçilik artar mı?"* hipotezi test edilmiştir.
* **Korelasyon:** $r = -0.014$ (İlişki yok).
* **Regresyon Modeli:** $R^2 = 0.000$. Telefon hafızası, istifçilik davranışını tahmin etmede anlamlı bir değişken değildir.

#### 4. Eğitim Alanına Göre Farklılık (ANOVA)
Öğrencilerin bölümleri (Sayısal, Mesleki/Sağlık, Sosyal) ile istifçilik puanları karşılaştırılmıştır.
* **Sonuç:** $p < 0.001$ (Çok güçlü anlamlı fark bulundu).
* **Detay:** **Mesleki ve Sağlık** alanındaki öğrencilerin istifçilik puanları (Ort: 36.9), Sayısal ve Sosyal bölümlere göre anlamlı derecede daha yüksek çıkmıştır.

---

### 🧩 Faktör Analizi (Yapısal Geçerlilik)

Ölçeğin yapısal geçerliliğini test etmek için **Açımlayıcı Faktör Analizi (EFA)** uygulanmıştır (KMO = 0.663, Bartlett p < 0.001)[cite: 128, 130]. Analiz sonucunda dijital istifçiliğin 3 alt boyuttan oluştuğu tespit edilmiştir:

1.  **Duygusal Bağlılık ve Saklama:** "Belki lazım olur" düşüncesi ve silme korkusu.
2.  **Teknolojik Biriktirme:** Sürekli indirme ve yedekleme davranışı.
3.  **Düzensizlik:** Dosyaları organize etmeden rastgele kaydetme.

*Toplam açıklanan varyans oranı: %67.12*.

---

### 🖼️ Analiz Görselleri

*(Analizlere ait Histogram, Scree Plot ve ANOVA tabloları proje dosyalarında mevcuttur.)*

---

### 📁 Dosya İçeriği

* `Dijital_Istifcilik_Analiz.sav`: SPSS veri dosyası.
* `Analiz_Ciktilari.spv`: SPSS çıktı (output) dosyası.
* `Veri_Seti.xlsx`: Ham ve temizlenmiş veri seti.

---
