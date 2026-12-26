# DATA LEAGUE 2026 · 3. Yarışma: Green City

> **Durum:** Yarışma devam etmektedir — repository şu an **Private** olarak tutulmaktadır.  
> **Veri Politikası:** Ham yarışma veri dosyaları `.gitignore` ile dışlanmıştır ve repository içinde yer almaz.

Bu proje, [DATA LEAGUE 2026 · 3. Yarışma: Green City](https://dataleague.turkishai.community/green-city) kapsamında verilen 7 veri temizleme / analiz / optimizasyon modülünü uçtan uca çözen ve sonuçları **Yeşil Şehir Endeksi** formülünde birleştiren temiz bir Jupyter Notebook çalışmasıdır.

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

| Modül | Girdi | Yöntem | Anahtar |
| :--- | :--- | :--- | ---: |
| **01 · Atık Rotası** | `yollar.csv` | Durum/birim/ondalık temizliği, yönlü graf, Dijkstra (`DEPO → MERKEZ`) | `K_1 = 2650` m |
| **02 · Yeşil Erişim** | `harita.txt`, `mahalleler.csv` | Nüfus temizliği, aktif parklardan (`P`) BFS (`≤16 adım`), `keep='last'` | `K_2 = 74257` kişi |
| **03 · Su Rezervi** | `su_tuketim.csv` | Tarih/birim standardizasyonu, sayaç sıfırlama ayrımı, 2033 simülasyonu | `K_3 = 148` gün |
| **04 · Güneş Çatıları** | `pilot_catilar.csv`, `aday_catilar.csv` | Yön/malzeme normalizasyonu, gölge ölçeği (`×100`), çakışma elemesi | `K_4 = 77` çatı |
| **05 · Kalabalık Hatlar** | `kart_kayitlari.csv`, `hatlar.json` | `TEST` ve çift okutma temizliği, `A-07` (`+1` saat), sweep-line | `K_5 = 56` yolcu |
| **06 · Adil Bütçe** | `projeler.csv` | Birim/yazım temizliği, geçersiz ön koşul elemesi, MILP (`12M TL`, ≤3/mahalle) | `K_6 = 667` puan |
| **07 · Gizli Tüketim** | `sayaclar.csv`, `haneler.json` | UTC+3 düzeltme, bozuk sayaç elemesi, gece korelasyonu (`r > 0.70`) | `K_7 = 47634` L |

### Final · Yeşil Şehir Endeksi

$$\text{Endeks} = \operatorname{round}\left(\frac{(K_3 \cdot K_4 + K_6) \cdot 1000}{K_1 + K_2 + K_5 + K_7 / 1000}\right) = \operatorname{round}\left(\frac{12063 \cdot 1000}{77010.634}\right) = \mathbf{157}$$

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

| Modül 07 · Gizli Tüketim |
| :---: |
| ![Gizli Tüketim](outputs/gizli_tuketim_k7.png) |
