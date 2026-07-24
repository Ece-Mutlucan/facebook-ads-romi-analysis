# Facebook Ads Performans Analizi | Harcama & ROMI Görselleştirmesi

Facebook reklam kampanyalarına ait verileri Python (Pandas, Matplotlib, Seaborn) kullanarak analiz ettiğim, harcama ve ROMI (Return on Marketing Investment) performansını görselleştirdiğim bir veri analitiği projesi.

## 🎯 Projenin Amacı

- 2021 yılı için günlük harcama ve ROMI trendlerini incelemek
- Farklı kampanyaların harcama ve ROMI performansını karşılaştırmak
- Kampanya bazında ROMI dağılımının tutarlılığını analiz etmek
- Harcama, tıklama, gösterim ve ROMI gibi göstergeler arasındaki ilişkileri ortaya çıkarmak
- Harcama ile elde edilen değer arasındaki doğrusal ilişkiyi modellemek

## 🛠️ Kullanılan Araçlar

- **Python** — Pandas, Matplotlib, Seaborn
- **Jupyter Notebook**

## 📊 Analiz ve Bulgular

### 1. 2021 Yılı Günlük Harcama Trendi
![2021 Günlük Harcama](01_2021_gunluk_harcama.png)

Reklam harcamalarının 2021 yılı boyunca gösterdiği günlük dalgalanma.

### 2. 2021 Yılı Günlük ROMI Trendi
![2021 Günlük ROMI](02_2021_gunluk_romi.png)

Günlük ROMI'nin (toplam değer / toplam harcama) zaman içindeki değişimi.

### 3. Hareketli Ortalama ile Harcama & ROMI (Bonus)
![Hareketli Ortalama](03_hareketli_ortalama_bonus.png)

7 günlük hareketli ortalama kullanılarak günlük dalgalanmanın arkasındaki trend netleştirilmiştir.

### 4. Kampanya Bazlı Toplam Harcama
![Kampanya Toplam Harcama](04_kampanya_toplam_harcama.png)

Hangi kampanyaların en yüksek bütçeyi aldığını gösteriyor.

### 5. Kampanya Bazlı Genel ROMI
![Kampanya Genel ROMI](05_kampanya_genel_romi.png)

Kampanyaların harcamaya oranla ne kadar değer ürettiğini karşılaştırıyor — bütçe önceliklendirmesi için kritik bir görsel.

### 6. Kampanya Başına Günlük ROMI Dağılımı (Box Plot)
![Box Plot ROMI](06_boxplot_kampanya_romi.png)

Kampanyaların ROMI performansındaki tutarlılığı (veya oynaklığı) gösteriyor.

### 7. ROMI Değerlerinin Genel Dağılımı (Histogram)
![Histogram ROMI](07_histogram_romi.png)

Tüm veri setindeki ROMI değerlerinin dağılım şekli.

### 8. Göstergeler Arası Korelasyon Isı Haritası
![Korelasyon Isı Haritası](08_korelasyon_isi_haritasi.png)

- En yüksek korelasyon: `total_spend` ile `total_value` arasında (**r ≈ 0.98**) — harcama arttıkça elde edilen değer neredeyse doğrusal olarak artıyor.
- Orta düzey korelasyon: `total_clicks`, `total_impressions`, `cpm` (**r ≈ 0.47**)
- En düşük korelasyon: `romi` ve `ctr` (neredeyse sıfır) — bunlar birer *oran* olduğu için mutlak harcama/değer büyüklüğünden bağımsız hareket ediyor.

### 9. Harcama vs. Değer Doğrusal Regresyonu
![lmplot Spend vs Value](09_lmplot_spend_vs_value.png)

`total_spend` ve `total_value` arasındaki ilişkiyi doğrusal regresyon ile modelledim.

## 📁 Dosyalar

- `facebook_ads_analysis.ipynb` — tüm analiz kodu ve grafikler (çalıştırılmış çıktılarla)
- `facebook_ads_data.csv` — kullanılan veri seti
- `*.png` — analizden çıkarılan görseller

## 🔑 Sonuç

Harcama ile elde edilen değer arasında güçlü bir doğrusal ilişki var, ancak bu her kampanya için aynı verimlilikte gerçekleşmiyor. ROMI ve CTR gibi verimlilik göstergeleri, harcamanın mutlak büyüklüğünden bağımsız olarak kampanya kalitesini yansıtıyor — bu da bütçe optimizasyonunda yalnızca "ne kadar harcanıyor" değil, "ne kadar verimli harcanıyor" sorusunun da önemli olduğunu gösteriyor.

---
*Bu proje, GoIT Türkiye Data Analytics sertifika programı kapsamında hazırlanmıştır.*
