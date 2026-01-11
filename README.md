<div align="center">
  <a href="#tr">🇹🇷 Türkçe</a>
  <span> | </span>
  <a href="#en">🇺🇸 English</a>
</div>

<br />

<div id="tr">

# 📊 Dijital İstifçilik Davranışı Analizi

Bu proje, üniversite öğrencilerinin **dijital istifçilik** (gereksiz dijital dosyaları biriktirme ve silememe) davranışlarını etkileyen faktörleri belirlemek amacıyla gerçekleştirilmiştir.
Detaylı inceleme `Analiz(KürşatEminBeşiktepe).docx` dosyasında bulunmaktadır.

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

Ölçeğin yapısal geçerliliğini test etmek için **Açımlayıcı Faktör Analizi (EFA)** uygulanmıştır (KMO = 0.663, Bartlett p < 0.001). Analiz sonucunda dijital istifçiliğin 3 alt boyuttan oluştuğu tespit edilmiştir:

1. **Duygusal Bağlılık ve Saklama:** "Belki lazım olur" düşüncesi ve silme korkusu.
2. **Teknolojik Biriktirme:** Sürekli indirme ve yedekleme davranışı.
3. **Düzensizlik:** Dosyaları organize etmeden rastgele kaydetme.

*Toplam açıklanan varyans oranı: %67.12*.

---

### 🖼️ Analiz Görselleri

*(Analizlere ait Histogram, Scree Plot ve ANOVA tabloları projedeki `Analiz(KürşatEminBeşiktepe).docx` dosyasında mevcuttur.)*

---

### 📁 Dosya İçeriği

* `Veri.sav`: SPSS veri dosyası.
* `Analiz(KürşatEminBeşiktepe).docx`: Detaylı analiz incelemesi Word dosyası.
* `anketv1.xlsx`: Ham ve temizlenmiş veri seti.

</div>

<br />
<br />
<div align="center">
  <h2>🇺🇸 🇺🇸 🇺🇸</h2>
</div>
<br />

<div id="en">

# 📊 Digital Hoarding Behavior Analysis

This project aims to determine the factors affecting **digital hoarding** behaviors (accumulating unnecessary digital files and inability to delete them) among university students.
Detailed analysis is included in the `Analiz(KürşatEminBeşiktepe).docx` file.

Data was collected via **Google Forms**, cleaned with **Excel**, and analyzed using **IBM SPSS Statistics 27**.

---

### 🛠️ Technologies and Methods

<div align="left">
  <img src="https://img.shields.io/badge/IBM_SPSS-Statistics-052FAD?style=for-the-badge&logo=ibm&logoColor=white" />
  <img src="https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" />
  <img src="https://img.shields.io/badge/Google_Forms-Survey-7248B9?style=for-the-badge&logo=googleforms&logoColor=white" />
</div>

**Applied Statistical Tests:**
* Normality Tests (Kolmogorov-Smirnov & Shapiro-Wilk)
* Reliability Analysis (Cronbach's Alpha)
* Independent Samples T-Test
* One-Way ANOVA & Scheffe Post-Hoc
* Pearson Correlation Analysis
* Simple Linear Regression
* Explanatory Factor Analysis (EFA - Principal Component Analysis)

---

### 📂 Dataset and Sample

* **Data Source:** [Digital Hoarding Survey](https://forms.gle/SyjrdQTKHry1YpNDA)
* **Participants:** N = 57
* **Target Audience:** University students (From various faculties and departments)
* **Data Distribution:** As a result of the Kolmogorov-Smirnov test ($p = 0.200 > 0.05$), the data was proven to show a **Normal Distribution**, and parametric tests were applied.

---

### 📈 Key Findings

#### 1. Scale Reliability
The internal consistency of the scale used in the survey was tested, and the **Cronbach's Alpha** coefficient was found to be **0.804**. This result indicates that the scale is highly reliable.

#### 2. Gender Differences (T-Test)
The question *"Is there a difference in digital hoarding behavior between males and females?"* was examined.
* **Result:** $p = 0.588 > 0.05$
* **Interpretation:** Gender has **no** statistically significant effect on digital hoarding levels.

#### 3. Effect of Phone Storage (Correlation & Regression)
The hypothesis *"Does hoarding increase as phone memory (GB) increases?"* was tested.
* **Correlation:** $r = -0.014$ (No relationship).
* **Regression Model:** $R^2 = 0.000$. Phone storage is not a significant variable in predicting hoarding behavior.

#### 4. Difference by Field of Study (ANOVA)
Hoarding scores were compared across student departments (Quantitative, Vocational/Health, Social).
* **Result:** $p < 0.001$ (Very strong significant difference found).
* **Detail:** Students in **Vocational and Health** fields had significantly higher hoarding scores (Avg: 36.9) compared to Quantitative and Social fields.

---

### 🧩 Factor Analysis (Construct Validity)

**Explanatory Factor Analysis (EFA)** was applied to test the construct validity of the scale (KMO = 0.663, Bartlett p < 0.001). The analysis revealed that digital hoarding consists of 3 sub-dimensions:

1. **Emotional Attachment and Saving:** Thoughts like "might need it later" and fear of deleting.
2. **Technological Accumulation:** Constant downloading and backing up behavior.
3. **Disorganization:** Saving files randomly without organizing.

*Total explained variance ratio: 67.12%.*

---

### 🖼️ Analysis Visuals

*(Histograms, Scree Plots, and ANOVA tables belonging to the analysis are available in the project file `Analiz(KürşatEminBeşiktepe).docx`.)*

---

### 📁 File Content

* `Veri.sav`: SPSS data file.
* `Analiz(KürşatEminBeşiktepe).docx`: Detailed analysis review Word file.
* `anketv1.xlsx`: Raw and cleaned dataset.

</div>
