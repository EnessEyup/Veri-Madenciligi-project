# E-Ticarette İade (Returns) Tahmini Projesi

**İstanbul Ticaret Üniversitesi**
**Bilgisayar Mühendisliği Bölümü**
**BIL 460 - Veri Madenciliği Dersi Proje Ödevi**

**Öğrenci:** Enes Eyüpoğlu
**Öğrenci Numarası:** 200027035
**Proje Konusu:** E-ticarette iade (Returns) tahmini - İkili sınıflandırma

---

## Proje Özeti

Bu proje, e-ticaret müşterilerinin satın aldıkları ürünleri iade edip etmeyeceklerini tahmin etmeyi amaçlamaktadır. Veri madenciliği teknikleri kullanılarak müşteri demografik bilgileri, satın alma davranışları ve ürün özellikleri analiz edilmiş, makine öğrenmesi modelleri ile iade tahmini yapılmıştır.

## Amaç ve Motivasyon

E-ticaret şirketleri için ürün iadeleri önemli bir maliyet ve lojistik yönetim sorunudur. İadelerin önceden tahmin edilmesi:
- Stok yönetimini optimize eder
- Lojistik maliyetleri azaltır
- Müşteri memnuniyetini artırır
- Risk yönetimi stratejileri geliştirilmesine olanak sağlar

Bu proje, hangi müşteri ve satın alma özelliklerinin iade kararını etkilediğini keşfetmeyi ve tahmin modellerinin performansını değerlendirmeyi hedeflemektedir.

## Veri Seti

### Kaynak
- **Dosya:** `data project/ecommerce_customer_data_large.csv`
- **Orijinal Boyut:** 250,000 satır × 13 sütun
- **İşlenmiş Boyut:** 202,618 kayıt (Returns NaN değerler çıkarıldıktan sonra)

### Özellikler

| Özellik | Açıklama | Tip |
|---------|----------|-----|
| **Customer ID** | Müşteri kimlik numarası | Kategorik (çıkarıldı) |
| **Customer Name** | Müşteri adı | Kategorik (çıkarıldı) |
| **Purchase Date** | Satın alma tarihi | Datetime (işlendi) |
| **Product Category** | Ürün kategorisi (Books, Electronics, Home, vb.) | Kategorik |
| **Product Price** | Ürün fiyatı | Sayısal |
| **Quantity** | Satın alınan miktar | Sayısal |
| **Total Purchase Amount** | Toplam satın alma tutarı | Sayısal |
| **Payment Method** | Ödeme yöntemi (Cash, Credit Card, PayPal) | Kategorik |
| **Age / Customer Age** | Müşteri yaşı | Sayısal |
| **Gender** | Cinsiyet | Kategorik |
| **Churn** | Müşteri kaybı (kullanılmadı - data leakage riski) | Sayısal |
| **Returns** | **[HEDEF]** İade durumu (0: iade yok, 1: iade var) | İkili |

### Hedef Değişken Dağılımı
- **Returns = 0 (İade Yok):** 101,142 kayıt (49.92%)
- **Returns = 1 (İade Var):** 101,476 kayıt (50.08%)
- **Dengeli veri seti** (class imbalance problemi yok)

## Yöntem

### 1. Keşifsel Veri Analizi (EDA)

Aşağıdaki analizler gerçekleştirilmiştir:
- Returns dağılımı görselleştirme
- Product Category bazında iade oranı analizi
- Payment Method bazında iade oranı analizi
- Product Price ve Total Purchase Amount dağılımları (Returns=0 vs Returns=1)
- Aylık iade oranı trendi

### 2. Veri Ön İşleme

#### Kolon Temizliği
- **Çıkarılan kolonlar:**
  - `Customer Name` - Kimlik bilgisi, tahmin gücü yok
  - `Customer ID` - Kimlik bilgisi, tahmin gücü yok
  - `Customer Age` - `Age` ile tekrar ettiği için çıkarıldı
  - `Churn` - Data leakage riski (eğitimde kullanılmadı)
  - `Month` - Data leakage riski (eğitimde kullanılmadı)

#### Özellik Mühendisliği
`Purchase Date` kolonundan tarih özellikleri türetildi:
- `Purchase_Month` - Satın alma ayı (1-12)
- `Purchase_DayOfWeek` - Haftanın günü (0-6)
- `Purchase_Hour` - Satın alma saati (0-23)

Sonrasında `Purchase Date` kolonu çıkarıldı.

#### Encoding ve Scaling
- **Kategorik özellikler:** One-Hot Encoding uygulandı
  - Product Category
  - Payment Method
  - Gender
- **Sayısal özellikler:** SimpleImputer (median) uygulandı
- **Opsiyonel:** StandardScaler (Logistic Regression için test edildi)

### 3. Train-Test Split
- **Eğitim seti:** %80 (162,094 kayıt)
- **Test seti:** %20 (40,524 kayıt)
- **Stratify:** Returns değişkenine göre (sınıf dengesini korumak için)
- **Random state:** 42 (reproducibility)

### 4. Modeller

Aşağıdaki modeller eğitilmiştir:

#### 4.1 Baseline Model
Çoğunluk sınıfını (Returns=1) tahmin eder.

#### 4.2 Logistic Regression
- **Solver:** SAGA
- **Max iterations:** 2000 / 10000
- **Regularization:** L2 (default)
- **Varyantlar:** StandardScaler ile ve olmadan test edildi

#### 4.3 Random Forest Classifier
- **N estimators:** 300
- **Max depth:** None (sınırsız)
- **Min samples split:** 2
- **N jobs:** -1 (tüm CPU çekirdekleri)

## Sonuçlar

### Model Performans Karşılaştırması

| Model | Accuracy | Precision | Recall | F1 Score |
|-------|----------|-----------|--------|----------|
| **Baseline (Majority Class)** | 0.5008 | - | - | - |
| **Logistic Regression** | **0.5035** | **0.5037** | **0.5841** | **0.5410** |
| **Random Forest** | 0.4975 | 0.4983 | 0.4950 | 0.4967 |

### Confusion Matrix - Logistic Regression

```
                Predicted: 0    Predicted: 1
Actual: 0           8,550          11,679
Actual: 1           8,440          11,855
```

- **True Negatives (TN):** 8,550
- **False Positives (FP):** 11,679
- **False Negatives (FN):** 8,440
- **True Positives (TP):** 11,855

### Confusion Matrix - Random Forest

```
                Predicted: 0    Predicted: 1
Actual: 0          10,115          10,114
Actual: 1          10,248          10,047
```

- **True Negatives (TN):** 10,115
- **False Positives (FP):** 10,114
- **False Negatives (FN):** 10,248
- **True Positives (TP):** 10,047

### Feature Importance (Logistic Regression Coefficients)

En yüksek mutlak katsayıya sahip özellikler:

| Feature | Coefficient | Etki |
|---------|-------------|------|
| Gender_Male | 0.006876 | İadeyi artırır |
| Payment Method_PayPal | -0.006514 | İadeyi azaltır |
| Product Category_Books | 0.006242 | İadeyi artırır |
| Product Category_Home | -0.005853 | İadeyi azaltır |
| Payment Method_Cash | 0.005304 | İadeyi artırır |
| Gender_Female | -0.004324 | İadeyi azaltır |
| Product Category_Electronics | 0.004099 | İadeyi artırır |
| Payment Method_Credit Card | 0.003763 | İadeyi artırır |
| Quantity | 0.003098 | İadeyi artırır |

**Önemli Gözlem:** Katsayıların çok düşük olması, özelliklerin iade kararını ayırt etme gücünün zayıf olduğunu göstermektedir. Bu durum, modellerin baseline'a çok yakın performans göstermesini açıklar.

## Bulgular ve Yorumlar

### 1. Zayıf Tahmin Gücü
Tüm modeller baseline performansına çok yakın sonuçlar verdi (%50 civarı accuracy). Bu durum:
- Mevcut özelliklerin iade kararını güçlü şekilde açıklayamadığını
- Veri setinde iade kararını etkileyen kritik değişkenlerin eksik olabileceğini
- İade kararının büyük ölçüde rastgele veya ölçülemeyen faktörlerden etkilendiğini

göstermektedir.

### 2. Model Karşılaştırması
- **Logistic Regression** Random Forest'tan hafif bir avantaj sağladı
- Random Forest baseline'ın bile altında performans gösterdi (overfitting olasılığı)
- StandardScaler eklenmesi minimal etki gösterdi

### 3. Feature Engineering İhtiyacı
Daha iyi tahmin için şu özellikler eklenebilir:
- Müşterinin geçmiş iade oranı
- Ürün incelemeleri/puanları
- Teslimat süresi
- Müşteri segmentasyonu
- Ürün-müşteri etkileşim özellikleri

## Kurulum ve Çalıştırma

### Gereksinimler

**Python Versiyonu:** Python 3.11+ önerilir

**Kütüphaneler:**
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

veya `requirements.txt` dosyası oluşturarak:
```bash
pip install -r requirements.txt
```

### Çalıştırma Adımları

#### 1. Projeyi İndirin
```bash
git clone <repo-url>
cd proje
```

#### 2. Sanal Ortam Oluşturun (Opsiyonel ama Önerilir)

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

#### 3. Bağımlılıkları Yükleyin
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

#### 4. Jupyter Notebook'u Başlatın
```bash
jupyter notebook
```

#### 5. Notebook'u Açın
Tarayıcıda açılan Jupyter arayüzünden `notebook.ipynb` dosyasını açın.

#### 6. Hücreleri Çalıştırın
Hücreleri sırayla çalıştırın (Shift + Enter) veya "Run All" seçeneğini kullanın.

### Dizin Yapısı

```
proje/
│
├── data project/
│   ├── ecommerce_customer_data_large.csv
│   └── ecommerce_customer_data_custom_ratios.csv
│
├── notebook.ipynb          # Ana analiz ve modelleme notebook'u
├── README.md               # Bu dosya
└── requirements.txt        # Python bağımlılıkları (opsiyonel)
```

## Kullanılan Teknolojiler

- **Python 3.11+**
- **pandas** - Veri manipülasyonu
- **numpy** - Sayısal hesaplamalar
- **matplotlib** - Veri görselleştirme
- **scikit-learn** - Makine öğrenmesi modelleri ve metrikler
- **Jupyter Notebook** - İnteraktif analiz ortamı

## Gelecek Çalışmalar

1. **Daha Fazla Özellik Mühendisliği:**
   - Müşteri davranış özellikleri
   - Ürün özellikleri (boyut, ağırlık, kategori detayları)
   - Zaman serisi özellikleri (trendler, mevsimsellik)

2. **Gelişmiş Modeller:**
   - XGBoost / LightGBM
   - Neural Networks
   - Ensemble methods

3. **Hiperparametre Optimizasyonu:**
   - GridSearchCV / RandomizedSearchCV
   - Cross-validation stratejileri

4. **Class Imbalance Teknikleri (eğer dengesizlik olsaydı):**
   - SMOTE
   - Class weights

5. **Açıklanabilir AI (XAI):**
   - SHAP değerleri
   - LIME

## Lisans

Bu proje eğitim amaçlı hazırlanmıştır.

## İletişim

**Enes Eyüpoğlu**
İstanbul Ticaret Üniversitesi
Bilgisayar Mühendisliği
Öğrenci No: 200027035

---

**Not:** Bu proje BIL 460 Veri Madenciliği dersi kapsamında akademik bir çalışmadır.
