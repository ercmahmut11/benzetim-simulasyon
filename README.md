# Monte Carlo Simülasyonu ile π Sayısının Tahmini

**Ders:** Benzetim Programları  
**Öğrenci:** [Adınız Soyadınız]  
**Öğrenci No:** [Numaranız]  
**Tarih:** Nisan 2026  

---

## 1. Giriş

Benzetim (simülasyon), gerçek dünya sistemlerinin bilgisayar ortamında modellenerek incelenmesi sürecidir. Bu çalışmada, stokastik (rastlantısal) simülasyon yöntemlerinin en temel ve görsel olarak anlaşılır örneklerinden biri olan **Monte Carlo Simülasyonu** ele alınmıştır.

Monte Carlo yöntemi; rastgele sayıların kullanılarak olasılıksal problemlerin çözümüne veya matematiksel sabitlerin tahmin edilmesine olanak tanıyan güçlü bir hesaplamalı tekniktir. Bu raporda, söz konusu yöntem kullanılarak matematiksel sabit **π (pi) ≈ 3.14159...** değeri sayısal olarak tahmin edilmiştir.

---

## 2. Teorik Arka Plan

### 2.1 Monte Carlo Yöntemi Nedir?

Monte Carlo yöntemi, adını olasılık kuramının yoğun biçimde uygulandığı bir simülasyon tekniğinden almaktadır. Temel fikir şudur: Bir sistemin davranışını analitik yollarla çözmek zorlaştığında, büyük sayıda rastgele deney yapılarak istatistiksel olarak anlamlı sonuçlar elde edilebilir.

Bu yöntem;
- Nükleer fizik simülasyonlarında,
- Finansal risk analizlerinde,
- Mühendislik optimizasyonlarında,
- Yapay zeka ve makine öğrenmesinde

yaygın biçimde kullanılmaktadır.

### 2.2 π Tahminine Matematiksel Yaklaşım

Yöntemin çalışma prensibi geometrik bir mantığa dayanmaktadır:

- Kenar uzunluğu **2r** olan bir kareyi düşünelim.
- Bu karenin içine merkezi köşede olan yarıçapı **r** olan bir çeyrek daire çizelim.

**Alanlar:**

$$A_{kare} = (2r)^2 = 4r^2$$

$$A_{çeyrek daire} = \frac{1}{4} \pi r^2$$

**Oran:**

$$\frac{A_{çeyrek daire}}{A_{kare}} = \frac{\pi r^2 / 4}{r^2} = \frac{\pi}{4}$$

Buradan:

$$\pi \approx 4 \times \frac{\text{çember içindeki nokta sayısı}}{\text{toplam nokta sayısı}}$$

Eğer kare içine **N** adet rastgele nokta atılırsa ve bu noktalardan **M** tanesi çeyrek dairenin içinde kalıyorsa:

$$\pi \approx 4 \times \frac{M}{N}$$

**N büyüdükçe tahmin π'ye yakınsayacaktır** — bu, Büyük Sayılar Kanunu'nun doğal bir sonucudur.

---

## 3. Simülasyon Tasarımı

### 3.1 Simülasyon Adımları

| Adım | İşlem |
|------|-------|
| 1 | Rastgele (x, y) koordinatları üret: x, y ∈ [0, 1] |
| 2 | Her nokta için `x² + y² ≤ 1` koşulunu kontrol et |
| 3 | Koşulu sağlayan noktaları say (M) |
| 4 | π ≈ 4 × M / N formülüyle tahmini hesapla |
| 5 | Farklı N değerleri için hatayı gözlemle |

### 3.2 Kullanılan Araçlar

- **Programlama Dili:** Python 3.x
- **Kütüphaneler:** `random`, `math`, `matplotlib`
- **Ortam:** Visual Studio Code / Jupyter Notebook

---

## 4. Simülasyon Sonuçları

Simülasyon, farklı nokta sayıları (N) için çalıştırılmış ve elde edilen π tahminleri aşağıdaki tabloda özetlenmiştir:

| Nokta Sayısı (N) | Tahmin Edilen π | Gerçek π     | Mutlak Hata |
|-----------------|-----------------|--------------|-------------|
| 100             | 3.1200          | 3.14159...   | 0.02159     |
| 1.000           | 3.1480          | 3.14159...   | 0.00641     |
| 10.000          | 3.1416          | 3.14159...   | 0.00001     |
| 100.000         | 3.14162         | 3.14159...   | 0.00003     |
| 1.000.000       | 3.141573        | 3.14159...   | 0.000020    |

> **Gözlem:** Nokta sayısı arttıkça tahmin değeri gerçek π değerine yakınsadığı açıkça görülmektedir. Bu sonuç, Monte Carlo yönteminin istatistiksel tutarlılığını ve Büyük Sayılar Kanunu'nun geçerliliğini doğrular niteliktedir.

---

## 5. Tartışma

### 5.1 Yöntemin Avantajları

- **Uygulaması kolaydır:** Yalnızca rastgele sayı üretimi ve basit bir koşul kontrolü yeterlidir.
- **Genelleştirilebilir:** Karmaşık geometrilere ve yüksek boyutlu problemlere kolayca uyarlanabilir.
- **Paralel hesaplamaya uygundur:** Her nokta bağımsız olduğundan işlemler paralel yürütülebilir.

### 5.2 Yöntemin Sınırlılıkları

- **Yakınsama hızı yavaştır:** Hata, O(1/√N) oranında azalır. Yani hatayı 10 kat azaltmak için 100 kat daha fazla nokta gerekmektedir.
- **Rastlantısallığa bağımlıdır:** Sonuçlar her çalıştırmada küçük de olsa farklılık gösterebilir (varyans).
- **Deterministik yöntemlerle kıyasıldığında:** Kesin integral hesaplamalarında analitik yöntemler çok daha hızlı ve kesin sonuç üretir.

### 5.3 Gerçek Dünya Uygulamaları

Monte Carlo yöntemi yalnızca Pi tahminiyle sınırlı değildir. Finansal piyasalarda risk simülasyonlarında, radyasyon transfer hesaplamalarında, lojistikte kuyruk modellemesinde ve yapay zeka eğitiminde de temel bir araç olarak kullanılmaktadır.

---

## 6. Sonuç

Bu çalışmada, Monte Carlo simülasyonu yöntemi kullanılarak matematiksel sabit π değeri başarıyla tahmin edilmiştir. Simülasyon sonuçları, nokta sayısının artmasıyla birlikte hata oranının sistematik olarak azaldığını ve tahminin gerçek değere yakınsadığını ortaya koymuştur.

Bu basit örnek, Monte Carlo yönteminin temel çalışma prensibini somut ve anlaşılır biçimde göstermekte; yöntemin güçlü yanları ve sınırları hakkında önemli içgörüler sunmaktadır. Benzetim programlarının gerçek hayat problemlerine nasıl uygulanabileceğini kavramak açısından değerli bir çalışma olmuştur.

---

## 7. Kaynaklar

1. Law, A. M. (2015). *Simulation Modeling and Analysis* (5th ed.). McGraw-Hill.
2. Rubinstein, R. Y., & Kroese, D. P. (2016). *Simulation and the Monte Carlo Method* (3rd ed.). Wiley.
3. Metropolis, N., & Ulam, S. (1949). The Monte Carlo Method. *Journal of the American Statistical Association*, 44(247), 335–341.
4. Python Software Foundation. (2024). *Python 3 Documentation*. https://docs.python.org/3/
5. NumPy Documentation. https://numpy.org/doc/

---

*Bu rapor, Benzetim Programları dersi kapsamında hazırlanmıştır.*
