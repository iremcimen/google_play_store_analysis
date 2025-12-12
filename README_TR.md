# 📱 Google Play Store Uygulamaları
## Veri Temizleme ve Keşifsel Veri Analizi (EDA)

Bu proje, Google Play Store Uygulamaları veri setinin veri temizleme, ön işleme ve keşifsel veri analizi (EDA) üzerine odaklanmaktadır.
Veri seti, Android uygulamalarının meta verilerini içermektedir: indirme sayıları, yorumlar, puanlar, fiyat, boyut, kategori, türler ve Android versiyonu.

Birincil amaç, ham ve tutarsız veriyi temiz ve analiz edilebilir bir formata dönüştürmek ve görselleştirme ve gruplama yoluyla anlamlı içgörüler elde etmektir.

---

## 📂 Veri Seti Özeti

- **Kaynak:** Google Play Store Uygulamaları veri seti
- **Başlangıç Boyutu:** ~10,800 uygulama
- **Veri Türleri:** Karışık (sayısal + kategorik)
- **Hedef:** Belirli bir hedef yok (EDA & ön işleme odaklı)

### Yaygın Veri Sorunları
- Sayısal sütunlarda sayısal olmayan karakterler
- Eksik veya tutarsız değerler
- Tekrarlanan uygulama kayıtları
- Karışık birimler ve formatlar

---

## 🧹 Veri Temizleme Adımları

### ✔ Reviews (Yorumlar)
- Sayısal olmayan değerler tespit edildi
- Geçersiz satır(lar) kaldırıldı
- **Reviews** `int64` türüne dönüştürüldü

### ✔ Size (Boyut)
- Dönüştürme:
  - "M" → megabayt
  - "k" → kilobayt
- "Varies with device" (Cihaza göre değişir) `NaN` ile değiştirildi
- **Size** `float` türüne dönüştürüldü

### ✔ Installs (İndirmeler)
- "+" ve "," karakterleri kaldırıldı
- `int64` türüne dönüştürüldü

### ✔ Price (Fiyat)
- "$" sembolü kaldırıldı
- `float` türüne dönüştürüldü

### ✔ Dates (Tarihler)
- **Last Updated** (Son Güncelleme) `datetime` türüne dönüştürüldü
- Çıkarılanlar:
  - Gün (Day)
  - Ay (Month)
  - Yıl (Year)

### ✔ Duplicates (Tekrarlar)
- Tekrarlanan uygulama adları tespit edildi
- **App** sütununa göre tekrarlar kaldırıldı
- İlk oluşum korundu

---

## 📊 Özellik Kategorizasyonu

### Sayısal Özellikler
- Reviews (Yorumlar)
- Size (Boyut)
- Installs (İndirmeler)
- Price (Fiyat)
- Rating (Puan)
- Day (Gün), Month (Ay), Year (Yıl)

### Kategorik Özellikler
- App (Uygulama)
- Category (Kategori)
- Type (Tür)
- Content Rating (İçerik Derecelendirmesi)
- Genres (Türler)
- Android Version (Android Versiyonu)

---

## 📈 Keşifsel Veri Analizi (EDA)

### 🔹 Sayısal Özellikler
- Dağılımları analiz etmek için KDE grafikleri kullanıldı
- Çarpıklık ve aykırı değerler görsel olarak incelendi

### 🔹 Kategorik Özellikler
- Sayım grafikleri:
  - Uygulama Türü
  - İçerik Derecelendirmesi

### 🔹 Kategori Düzeyinde Analiz
- Kategorilere göre toplam indirmeler hesaplandı
- **En iyi 10 kategori** toplam indirmelere göre belirlendi

### 🔹 Uygulama Düzeyinde İçgörüler
- Büyük kategorilerde indirmelere göre **En iyi 5 uygulama** belirlendi:
  - OYUN (GAME)
  - İLETİŞİM (COMMUNICATION)
  - ARAÇLAR (TOOLS)
  - ÜRETKENLİK (PRODUCTIVITY)
  - SOSYAL (SOCIAL)

### 🔹 Tür Analizi
- Tür başına ortalama indirmeler hesaplandı
- Sayısal kodlama oluşturuldu:
  - **Genres Encoded** (tür başına ortalama indirmeler)

---

## 📊 Ana İçgörüler

- Az sayıda uygulama, indirmelerin çoğunluğunu oluşturuyor
- Oyun ve İletişim kategorileri toplam indirmelere hâkim
- Ücretsiz uygulamalar, ücretli uygulamalardan çok daha fazla
- İndirme sayıları aşırı çarpıklık gösteriyor
- Tür tabanlı kodlama, modelleme için faydalı olabilir

---

## 🛠️ Kullanılan Teknolojiler

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
