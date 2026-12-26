# DATA LEAGUE 2026 · 3. Yarışma: Green City

Bu proje, [DATA LEAGUE 2026 · 3. Yarışma: Green City](https://dataleague.turkishai.community/green-city) kapsamında verilen 7 veri temizleme, analiz ve optimizasyon modülünü uçtan uca çözen ve sonuçları **Yeşil Şehir Endeksi** formülünde birleştiren temiz bir Jupyter Notebook çalışmasıdır.

Projede klasik bir makine öğrenmesi modeli eğitmek yerine **deterministik algoritmalar, yöneylem araştırması (MILP) ve istatistiksel korelasyon** yöntemleri tercih edilmiştir; bu sayede her sonuç doğrudan açıklanabilir ve tekrarlanabilirdir.

## Genel Akış

```mermaid
flowchart LR
    M1["01 · Atık Rotası\n(Dijkstra · K₁)"]
    M2["02 · Yeşil Erişim\n(BFS · K₂)"]
    M3["03 · Su Rezervi\n(Simülasyon · K₃)"]
    M4["04 · Güneş Çatıları\n(Kural Tabanlı · K₄)"]
    M5["05 · Kalabalık Hatlar\n(Sweep-Line · K₅)"]
    M6["06 · Adil Bütçe\n(MILP · K₆)"]
    M7["07 · Gizli Tüketim\n(Pearson r · K₇)"]
    DICT["anahtarlar\n(Dinamik Sözlük)"]
    M8["08 · Yeşil Şehir Endeksi\n(Decimal · 157)"]

    M1 --> DICT
    M2 --> DICT
    M3 --> DICT
    M4 --> DICT
    M5 --> DICT
    M6 --> DICT
    M7 --> DICT
    DICT --> M8
```

## Proje Yapısı

```text
green-city-data-league-2026/
├── .gitignore
├── README.md
├── requirements.txt
├── notebooks/
│   └── DATA_LEAGUE_2026_GREEN_CITY.ipynb
├── data/                  # Yerel (Git'e gönderilmez)
└── outputs/               # Üretilen grafikler (anahtarlar.txt hariç)
    ├── atik_rotasi_k1.png
    ├── yesil_erisim_k2.png
    ├── su_rezervi_k3.png
    ├── gunes_catilari_k4.png
    ├── kalabalik_hatlar_k5.png
    ├── adil_butce_k6.png
    └── gizli_tuketim_k7.png
```

## Kurulum ve Çalıştırma

1. Gerekli paketleri kurun:
   ```bash
   pip install -r requirements.txt
   ```
2. Yarışma sayfasından indirdiğiniz aşağıdaki 11 veri dosyasını `data/` klasörüne yerleştirin:
   - `yollar.csv`
   - `harita.txt`, `mahalleler.csv`
   - `su_tuketim.csv`
   - `pilot_catilar.csv`, `aday_catilar.csv`
   - `kart_kayitlari.csv`, `hatlar.json`
   - `projeler.csv`
   - `sayaclar.csv`, `haneler.json`
3. Notebook'u açıp yukarıdan aşağı çalıştırın:
   ```bash
   jupyter notebook notebooks/DATA_LEAGUE_2026_GREEN_CITY.ipynb
   ```
   Tüm kütüphane importları ve ortak ayarlar (`DATA_DIR`, `OUTPUT_DIR`, `anahtarlar`) **0. bölümde** tek bir hücrede toplanmıştır. Modül 08, sabit değer yerine doğrudan önceki modüllerin ürettiği `anahtarlar` sözlüğünü kullanır.

## Modül Özeti ve Sonuçlar

| Modül | Girdi | Ana Yöntem / Algoritma | Kütüphane | Anahtar |
| :--- | :--- | :--- | :--- | ---: |
| **01 · Atık Rotası** | `yollar.csv` | Yönlü graf + **Dijkstra** | `networkx` | `K_1 = 2650` m |
| **02 · Yeşil Erişim** | `harita.txt`, `mahalleler.csv` | Çok kaynaklı **BFS** (`≤16 adım`) | `collections.deque` | `K_2 = 74257` kişi |
| **03 · Su Rezervi** | `su_tuketim.csv` | Mevsimsel ortalama + **ileri simülasyon** | `pandas`, `numpy` | `K_3 = 148` gün |
| **04 · Güneş Çatıları** | `pilot_catilar.csv`, `aday_catilar.csv` | **Kural tabanlı sınıflandırma** | `pandas`, `numpy` | `K_4 = 77` çatı |
| **05 · Kalabalık Hatlar** | `kart_kayitlari.csv`, `hatlar.json` | Saat düzeltme + **Sweep-Line** | `pandas` | `K_5 = 56` yolcu |
| **06 · Adil Bütçe** | `projeler.csv` | **Tam Sayılı Doğrusal Programlama (MILP)** | `scipy.optimize.milp` | `K_6 = 667` puan |
| **07 · Gizli Tüketim** | `sayaclar.csv`, `haneler.json` | **Pearson korelasyon matrisi** + eşikleme | `pandas`, `re` | `K_7 = 47634` L |

### Kullanılan Yöntemler ve Seçim Gerekçeleri

- **01 · Atık Rotası (`K_1`) — Yönlü Graf & Dijkstra**
  - **Amaç:** Kapalı/onarımdaki yolları dışlayarak `DEPO → MERKEZ` arasındaki en kısa geçerli mesafeyi bulmak.
  - **Yöntem:** `acik` yollar ve birim/ondalık dönüşümlerinden sonra `nx.DiGraph` kurulur, paralel kenarlarda minimum ağırlık korunur ve `nx.dijkstra_path` çalıştırılır.
  - **Neden?** Tek/çift yön kuralları ve negatif olmayan mesafeler için Dijkstra, kesin (global optimum) en kısa yolu hızlı ve deterministik biçimde verir.

- **02 · Yeşil Erişim (`K_2`) — Çok Kaynaklı BFS**
  - **Amaç:** Aktif parklara (`P`) yürüyerek 10 dakika (`800 m` / `16 adım`) içinde ulaşamayan toplam nüfusu bulmak.
  - **Yöntem:** Tüm `P` hücreleri aynı anda kuyruğa alınıp (`deque`) engellerin (`#`, `N`, `O`) etrafından dolaşan çok kaynaklı BFS çalıştırılır; eksik nüfus satırları çıkarılıp mükerrer mahallelerde `keep='last'` uygulanır.
  - **Neden?** Şehir haritasında engeller bulunduğundan Öklid mesafesi hatalı olur; ağırlıksız ızgarada en kısa yürüme adımını garanti eden en verimli yöntem BFS'tir.

- **03 · Su Rezervi (`K_3`) — Mevsimsel Zaman Serisi Simülasyonu**
  - **Amaç:** `184.000 m³` ile başlayan deponun 2033 yılında `20.000 m³` kritik eşiğinin altına indiği ilk günü belirlemek.
  - **Yöntem:** Karışık tarih ve birimler (`L`/`lt → m³`) eşitlenir, `diff < 0` noktalarında sayaç sıfırlamaları ayrılır; ardışık ve yağışsız günlerden `(ay, haftanın günü)` ortalamaları ile `2032/2031` artış oranı çıkarılıp gün gün simülasyon yapılır.
  - **Neden?** Hem mevsimsellik hem haftanın günü etkisi hem de yıllık büyüme trendi şeffaf biçimde modellenir; sayaç sıfırlaması ve eksik günlerin ortalamayı bozması önlenir.

- **04 · Güneş Çatıları (`K_4`) — Kural Tabanlı Sınıflandırma**
  - **Amaç:** Pilot çatılardan doğrulanan uygunluk kuralını yeni aday çatılara uygulayarak uygun çatı sayısını bulmak.
  - **Yöntem:** Yön (metin/derece) ve malzeme adları standartlaştırılır; pilot kümede `%98.50` doğruluk veren kural (`yon ∈ {G, GB, GD}`, `15 ≤ egim ≤ 40`, `golge < 20`, `malzeme != asbest`), ortak `cati_id`'ler çıkarıldıktan ve aday gölge oranı `×100` ölçeklendikten sonra uygulanır.
  - **Neden?** Karar sınırı açık ve fiziksel olarak yorumlanabilir olduğu için kara kutu bir model yerine basit ve denetlenebilir bir kural seti tercih edilir.

- **05 · Kalabalık Hatlar (`K_5`) — Sweep-Line (Olay Süpürme)**
  - **Amaç:** Haftalık biniş/iniş kayıtlarından herhangi bir araçta aynı anda bulunan maksimum yolcu sayısını bulmak.
  - **Yöntem:** `TEST` kartları ve 60 sn içi çift okutmalar elenir, `A-07` aracının 1 saat geri olan saati `+1` saat düzeltilir; eksik inişler `hatlar.json` sefer bitiş saatleriyle kapatılır ve `(zaman, +1/-1)` olayları kümülatif toplanır.
  - **Neden?** Zaman aralıklarının çakışma maksimumunu sabit aralıklara bölmeden, saniye hassasiyetinde ve `O(n log n)` zamanda kesin olarak bulmanın standart yolu sweep-line'dır.

- **06 · Adil Bütçe (`K_6`) — Tam Sayılı Doğrusal Programlama (MILP)**
  - **Amaç:** `12.000.000 TL` bütçe ve mahalle başı en fazla `3` proje sınırıyla toplam faydayı maksimize eden projeleri seçmek.
  - **Yöntem:** Maliyet birimleri TL'ye çevrilir, geçersiz ön koşullu projeler (`P35`, `P36`) çıkarılır ve bütçe, ön koşul (`x_i ≤ x_önkoşul`), mükerrer ad (`≤1`) ile mahalle sınırı (`≤3`) kısıtları `scipy.optimize.milp` ile çözülür.
  - **Neden?** Açgözlü (greedy) yaklaşımlar ön koşul ve adalet kısıtlarında alt-optimumda kalabilir; MILP tüm kısıtları aynı anda sağlayarak kesin en iyi portföyü garanti eder.

- **07 · Gizli Tüketim (`K_7`) — Gece Korelasyonu & Eşikleme**
  - **Amaç:** Konutların arasına gizlenmiş, gece birlikte hareket eden grubu tespit edip 30 günlük kaçak su miktarını hesaplamak.
  - **Yöntem:** `Z` (UTC) biten kayıtlar UTC+3'e çevrilir, konut dışı türler ve sabit/bozuk sayaçlar (`H010–H014`) çıkarılır; `01:00–04:59` penceresinde Pearson korelasyon matrisi (`r > 0.70`) ile `H001–H009` grubu bulunur ve `max(0, su_lt - kisi × 4)` toplanır.
  - **Neden?** Tek tek yüksek tüketim işletme veya kalabalık hanelerden kaynaklanabilir; eşzamanlı hareketi yakalayan korelasyon matrisi gizli soğutma profilini gürültüden net biçimde ayırır.

- **08 · Final Endeks — Hassas Ondalık Aritmetik**
  - `decimal.Decimal` ve `ROUND_HALF_UP` ile kayan nokta yuvarlama hatası olmadan nihai skor üretilir.

## Ortak Veri Mühendisliği Adımları

- **Metin ve kategori normalizasyonu:** Büyük/küçük harf, boşluk, Türkçe karakter (`tr_norm`) ve regex ile sayı/birim ayıklama.
- **Birim ve format standardizasyonu:** `km/m`, `L/m³`, `bin TL/TL`, oran/`%`, `DD.MM.YYYY`/`YYYY-MM-DD` ve `UTC → UTC+3` dönüşümleri.
- **Mükerrer ve gürültü temizliği:** `drop_duplicates`, paralel kenarlarda minimum ağırlık, 60 sn içi çift okutma, `TEST` kartları ve bozuk sayaç elemesi.
- **Tekrarlanabilirlik:** Tüm yollar (`DATA_DIR`, `OUTPUT_DIR`) ve modül çıktıları (`anahtarlar`) tek merkezden yönetilir.

### Final · Yeşil Şehir Endeksi

$$\text{Endeks} = \text{round}\left(\frac{(K_3 \cdot K_4 + K_6) \cdot 1000}{K_1 + K_2 + K_5 + K_7 / 1000}\right) = \text{round}\left(\frac{12063 \cdot 1000}{77010.634}\right) = \mathbf{157}$$

## Görseller

| Modül 01 · Atık Rotası | Modül 02 · Yeşil Erişim |
| :---: | :---: |
| ![Atık Rotası](outputs/atik_rotasi_k1.png) | ![Yeşil Erişim](outputs/yesil_erisim_k2.png) |

| Modül 03 · Su Rezervi | Modül 04 · Güneş Çatıları |
| :---: | :---: |
| ![Su Rezervi](outputs/su_rezervi_k3.png) | ![Güneş Çatıları](outputs/gunes_catilari_k4.png) |

| Modül 05 · Kalabalık Hatlar | Modül 06 · Adil Bütçe |
| :---: | :---: |
| ![Kalabalık Hatlar](outputs/kalabalik_hatlar_k5.png) | ![Adil Bütçe](outputs/adil_butce_k6.png) |

<p align="center">
  <strong>Modül 07 · Gizli Tüketim</strong><br>
  <img src="outputs/gizli_tuketim_k7.png" alt="Gizli Tüketim" width="75%">
</p>
