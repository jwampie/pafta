# Türkiye Pafta Bölümleme Aracı

Türkiye'de kullanılan **pafta bölümleme sistemini** (1/250.000'den 1/1.000'e kadar)
harita üzerinde tıklayarak öğrenmeyi sağlayan tek sayfalık bir web aracı.

Bir paftaya tıkladığınızda o pafta alt paftalarına bölünür ve her adımda pafta adının
nasıl oluştuğu görülür: `F21` → `F21-d` → `F21-d-24` → `F21-d-24-a` → `F21-d-24-a-1` → `F21-d-24-a-1-c`

| Araç | Bağlantı |
|---|---|
| **MaviGIS Pafta**: pafta bölümleme | https://jwampie.github.io/pafta/ |
| **MaviGIS Profil**: arazi kesiti (yükseklik / eğim) | https://jwampie.github.io/pafta/profil/ |

---

## Ne işe yarar?

- Pafta bölümleme mantığını görsel olarak gösterir (ders / sınav hazırlığı için).
- **Pafta kodundan** paftayı bulur (örn. `F21-d-24-a-1-c`).
- **Coğrafi koordinattan** (boylam, enlem) o noktanın 1/1.000 paftasına kadar tüm pafta zincirini bulur.
- Son seviyedeki paftanın **köşe koordinatlarını** (Sağa / Yukarı) ED50 gridinde gösterir.
- Pafta içinde bir noktaya tıklayınca o noktanın **ED50, WGS84 ve ITRF96** projeksiyon koordinatlarını verir.
- **3° Gauss-Krüger** ve **6° UTM** dilimleri arasında geçiş yapılabilir.

## Pafta bölümleme sistemi

| Ölçek | Nasıl bölünür? | Boyut | Ad örneği |
|---|---|---|---|
| 1/250.000 | Türkiye indeksi (şehir adlı) | 1° enlem × 1°30′ boylam | `ANKARA` |
| 1/100.000 | 1/250.000 → 2 × 3 = **6** pafta | 30′ × 30′ | `F21` |
| 1/50.000 | 1/100.000 → 2 × 2 = **4** pafta (`a b / d c`) | 15′ × 15′ | `F21-d` |
| 1/25.000 | 1/50.000 → 2 × 2 = **4** pafta (`1 2 / 4 3`) | 7′30″ × 7′30″ | `F21-d1` |
| 1/10.000 | 1/50.000 → 5 × 5 = **25** pafta (`01`–`25`) | 3′ × 3′ | `F21-d-24` |
| 1/5.000 | 1/10.000 → 2 × 2 = **4** pafta (`a b / d c`) | 1′30″ × 1′30″ | `F21-d-24-a` |
| 1/2.000 | 1/5.000 → 2 × 2 = **4** pafta (`1 2 / 4 3`) | 45″ × 45″ | `F21-d-24-a-1` |
| 1/1.000 | 1/2.000 → 2 × 2 = **4** pafta (`a b / d c`) | 22,5″ × 22,5″ | `F21-d-24-a-1-c` |

### Dikkat edilecek noktalar

- **1/100.000 adlandırması:** Harf satırı (kuzeyden güneye `D E F G H I J K L M N O P R`),
  sayı sütunu (batıdan doğuya) gösterir. Örnek: `F21`.
- **Saat yönünde numaralama:** 2 × 2 bölmelerde sıra `a → b → c → d` (veya `1 → 2 → 3 → 4`)
  saat yönündedir. Bu yüzden sol alt köşe `d`, sağ alt köşe `c` olur:

  ```
  ┌───┬───┐      ┌───┬───┐
  │ a │ b │      │ 1 │ 2 │
  ├───┼───┤      ├───┼───┤
  │ d │ c │      │ 4 │ 3 │
  └───┴───┘      └───┴───┘
  ```

- **1/10.000 numaralaması** soldan sağa, yukarıdan aşağıya `01`'den `25`'e kadar gider.
- 1/50.000'den sonra iki kol vardır: **kadastral** kol (1/10.000 → 1/5.000 → 1/2.000 → 1/1.000)
  ve **topoğrafik** kol (1/25.000). Araçtaki anahtar bu iki kol arasında geçiş yapar.

## Kullanım

1. `index.html` dosyasını tarayıcıda açın (veya canlı demo bağlantısını kullanın).
2. Türkiye haritasında bir **1/250.000** paftaya tıklayın.
3. Alt paftalara tıklayarak 1/1.000'e kadar inin. Üstteki yol çubuğundan (`Türkiye / ANKARA / F21 / …`)
   istediğiniz seviyeye geri dönebilirsiniz.
4. 1/50.000 seviyesinde sol alttaki anahtarla **1/10.000 kadastral** ↔ **1/25.000 topoğrafik** arasında geçin.
5. Arama kutusuna pafta kodu yazın (`F21d24a1c` yazmanız yeterli, tireler otomatik eklenir)
   veya boylam/enlem girerek paftayı bulun.
6. Son seviyedeki paftanın içine tıklayarak noktanın projeksiyon koordinatlarını görün.

## Koordinat hesapları hakkında

- Projeksiyon: Transverse Mercator, `x_0 = 500.000 m`.
  - 3° Gauss-Krüger: DOM 27°, 30°, …, 45°, ölçek faktörü `k = 1`
  - 6° UTM: zon 35–38, ölçek faktörü `k = 0.9996`
- Pafta köşe değerleri, açısal gridin International 1924 (Hayford) elipsoidi üzerindeki
  izdüşümüdür (datum kaydırması yoktur), yani basılı paftalardaki köşe değerleriyle karşılaştırılabilir.
- Nokta popup'ındaki ED50 değeri yaklaşık bir 7 parametreli dönüşüm (EPSG:1784) ile hesaplanır.
  **Ölçme/aplikasyon işleri için değil, eğitim amaçlı kullanın.**

## MaviGIS Profil: arazi kesiti

Bir güzergâh boyunca **boyuna kesit** (yükseklik profili) ve **eğim** grafiği çıkarır.

1. **Çiz** ile haritaya tıklayarak güzergâh noktalarını girin (Enter: bitir, Ctrl+Z: geri al)
   ya da **GPX, KML, KMZ, GeoJSON** dosyasını sayfaya sürükleyip bırakın.
2. **Profil çıkar**'a basın. Güzergâh en fazla 200 noktada, yaklaşık 30 m aralıkla örneklenir.
3. Grafiğin üzerinde gezinince haritada o noktanın yeri gösterilir.
4. Sonucu **CSV** (Excel'de doğrudan açılır, `;` ayraçlı, virgüllü ondalık) veya **PNG** olarak indirin.

Nasıl hesaplanır?

- Yükseklikler [Open-Meteo Elevation API](https://open-meteo.com/en/docs/elevation-api)'den,
  **Copernicus DEM GLO-90** (90 m çözünürlük) modelinden alınır.
- Eğim, her noktanın iki yanında toplam en az 90 m'lik aralıkta `Δh / Δs × 100` ile hesaplanır.
  Daha kısa aralık DEM çözünürlüğünün altında kalır ve sahte yüksek eğimler üretir.
- 90 m DEM ön inceleme içindir. Proje düzeyinde boykesit için arazi ölçüsü veya
  yüksek çözünürlüklü DEM kullanılmalıdır.

## Proje yapısı

```
pafta/
├── index.html                      # MaviGIS Pafta (HTML + CSS + JS)
├── vendor/
│   └── coordinate-engine.min.js    # Proj4js 2.20.9 (MIT): koordinat dönüşümleri
└── profil/
    └── index.html                  # MaviGIS Profil
```

Kullanılan kütüphaneler: [Leaflet 1.9.4](https://leafletjs.com), [Proj4js 2.20.9](https://github.com/proj4js/proj4js) (yerel kopya),
[Chart.js 4](https://www.chartjs.org), [JSZip](https://stuk.github.io/jszip/), [@tmcw/togeojson](https://github.com/placemark/togeojson).
Altlık haritalar © [OpenStreetMap](https://www.openstreetmap.org/copyright) katkıda bulunanlar, © OpenTopoMap, © Esri.

## Kendi bilgisayarında çalıştırma

```bash
git clone https://github.com/jwampie/pafta.git
cd pafta
# index.html dosyasına çift tıklamanız yeterli, ya da:
python -m http.server 8000   # → http://localhost:8000
```

> Not: Altlık harita ve Leaflet internetten yüklendiği için internet bağlantısı gerekir.
