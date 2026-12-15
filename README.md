# Turkish-GPT2 ve BERTurk ile Oltalama (Phishing) Mesajları Analizi

Bu proje, Türkçe oltalama (`phishing`) ve meşru (`legitimate`) SMS/e-posta bildirim mesajlarından oluşan bir veri seti üzerinde, üretken (`ytu-ce-cosmos/turkish-gpt2`) ve kodlayıcı (`dbmdz/bert-base-turkish-cased`) tabanlı modern dil modellerinin iç işleyişini, tokenizasyon verimliliklerini, üretim stratejilerini ve sınıflandırma başarımlarını karşılaştırmalı olarak analiz eder.

## 📌 Proje Yapısı ve Analiz Adımları

### 1. Veri Yükleme ve Tokenizasyon Verimliliği
* **Doğurganlık (Fertility) Analizi:** Türkçe metinlerin eklemeli yapısı nedeniyle İngilizce GPT-2, Türkçe GPT-2 ve BERTurk tokenizer'larının kelime başına ürettiği ortalama token sayıları karşılaştırılmıştır.
* **Bulgular:** Türkçe modellerin (Turkish-GPT2 ve BERTurk), İngilizce modellerine kıyasla bağlam penceresini **%66 daha verimli** kullandığı ve API maliyetlerini önemli ölçüde düşürdüğü gözlenmiştir.
* **Görsel Analiz:**
<img width="790" height="390" alt="image" src="https://github.com/user-attachments/assets/82bd27c7-0f99-4eab-8c4b-20ee624c542a" />

### 2. Dil Modeli Olasılıkları ve Şaşkınlık (Perplexity - PPL)
* Modelin sonraki adımlar için ürettiği olasılık dağılımlarının kümülatif toplamı doğrulanmış, kaydırılmış logitler üzerinden elle kayıp (loss) ve perplexity hesabı yapılmıştır.
* Sözdizimsel kelime sırasının bozulmasının PPL değerini ortalama **10 kat artırdığı** saptanmıştır.
* **Görsel Analiz:** 
  * En olası tokenların yatay bar grafiği: <img width="1290" height="440" alt="image" src="https://github.com/user-attachments/assets/b5134f4a-d86d-4a28-8068-8c084b96591b" />

  * Orijinal vs. karıştırılmış metinlerin perplexity karşılaştırması: <img width="690" height="439" alt="image" src="https://github.com/user-attachments/assets/78a04e88-b7b7-400b-a423-b0d29cddca47" />

  * Metin uzunluğu ve PPL saçılım grafiği: <img width="740" height="440" alt="image" src="https://github.com/user-attachments/assets/dc3a1f72-c168-43b9-b8c9-e563f2c0b312" />

### 3. Kod Çözme (Decoding) Stratejileri
* Sıfırdan otoregresif metin üretim döngüsü kodlanmış; **Greedy (Açgözlü)**, **Sıcaklık (Temperature)**, **Top-k** ve **Top-p (Nucleus)** örnekleme yöntemleri uygulanmıştır.
* Farklı sıcaklık değerlerinin ($T=0.5$, $T=1.0$, $T=1.5$) olasılık dağılımını nasıl keskinleştirdiği veya yaydığı görselleştirilmiştir.
* **Görsel Analiz:** <img width="1089" height="490" alt="image" src="https://github.com/user-attachments/assets/8ea1e4e0-87cf-4bf4-90ed-b0f40191a9b3" />

### 4. Üretim Ayarlarının Karşılaştırılması
* 6 farklı üretim stratejisi; *Distinct-1*, *Distinct-2*, *3-gram tekrar oranı* ve *Perplexity* metrikleri üzerinden nicel ve nitel olarak kıyaslanmıştır.
* **Bulgu:** En düşük perplexity değerine sahip modellerin (örneğin kontrolsüz ışın araması) sürekli kendini tekrar etme eğiliminde olduğu, kaliteli üretimin **düşük PPL ile yüksek çeşitlilik dengesinde** saklı olduğu saptanmıştır.
* **Görsel Analiz:** <img width="1382" height="470" alt="image" src="https://github.com/user-attachments/assets/e2532795-c4ca-4e4e-ab5f-685276c7b975" />


### 5. İstemle Sınıflandırma ve BERTurk Karşılaştırması
* **Zero-Shot** ve **Few-Shot (4-Shot)** istem tabanlı sınıflandırma yöntemleri, **BERTurk + Lojistik Regresyon** özellik çıkarımı mimarisiyle karşılaştırılmıştır.
* **Sonuçlar:**
  * BERTurk + Lojistik Regresyon: **%100.0 Accuracy**
  * GPT-2 Zero-Shot: **%62.0 Accuracy**
  * GPT-2 Few-Shot: **%62.0 Accuracy** (Sınırlı parametre boyutu nedeniyle etiket önyargısına duyarlı)
* **Görsel Analiz:** 
  * Sınıflandırma başarımları karşılaştırma grafiği,
  * Few-Shot modelinin tahmin davranışını gösteren Karışıklık Matrisi (Confusion Matrix):<img width="1241" height="470" alt="image" src="https://github.com/user-attachments/assets/0b57037a-0754-4a52-a0db-b660947beffb" />

---

## 🛠️ Kurulum ve Çalıştırma

Projeyi yerelinizde çalıştırmak için aşağıdaki adımları takip edebilirsiniz:

```bash
git clone https://github.com/KULLANICI_ADINIZ/turkish-phishing-detection-llm.git
cd turkish-phishing-detection-llm
pip install -r requirements.txt
🎓 Referanslar ve Kaynaklar
Veri Seti: Oltanom/turkish-phishing-synthetic
Modeller:
ytu-ce-cosmos/turkish-gpt2
dbmdz/bert-base-turkish-cased
