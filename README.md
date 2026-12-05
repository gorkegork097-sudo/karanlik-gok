# Karanlık Gökyüzü Haritası 🌌

Samanyolu fotoğrafçılığı için Türkiye ışık kirliliği haritası. Tek dosya (`index.html`), kurulum gerektirmez.

## Özellikler
- **Gece ışıkları katmanı** – NASA Black Marble (VIIRS) uydu görüntüsü, saydamlık ayarlı
- **Tahmini Bortle (1–9)** – dokunduğun noktanın ~120 km çevresindeki ışıklardan hesaplanır
- **Ay** – evre, aydınlanma %, doğuş/batış
- **Astronomik karanlık** saatleri ve **galaktik merkez** görünürlüğü (yükseklik, yön)
- **Bulut tahmini** – Open-Meteo, 16 güne kadar saatlik
- **Samanyolu çekim skoru (0–100)** ve **30 gecelik takvim**
- **Kayıtlı yerler** – not, elle Bortle, Google/Apple Haritalar yol tarifi, yedekle/geri yükle
- **17 hazır karanlık nokta** (Saklıkent, Nemrut, Tuz Gölü, Kazdağları…), konumuna göre sıralı
- **Kırmızı gece modu** 🔴
- **Çevrimdışı**: Ay/karanlık/galaktik merkez/takvim/kayıtlı yerler internetsiz çalışır

## Telefonda açma
**Android:** `index.html` dosyasını indir → Dosyalar uygulamasından aç → Chrome'u seç.
**iPhone:** Dosyalar uygulamasının önizlemesi JavaScript'i tam çalıştırmaz; aşağıdaki GitHub Pages yolunu kullan.

> Dosyadan açınca bazı telefonlar konum iznini engelleyebilir. O zaman üstteki kutuya koordinat yaz (`38.53, 35.48`) ya da haritaya dokun.

### Daha sorunsuz yol: GitHub Pages (ücretsiz)
1. Depoyu **Public** yap (ücretsiz planda Pages için gerekli).
2. Settings → Pages → Source: `main` / `root` → Save.
3. Birkaç dakika sonra `https://KULLANICIADI.github.io/DEPOADI/` adresinden aç; telefonda “Ana ekrana ekle” ile uygulama gibi kullan.

## Notlar
- Bortle değeri **tahmindir**: dağ gölgesi, yükseklik ve nem hesaba katılmaz. SQM ölçümün varsa yeri kaydedip Bortle'u elle gir.
- Kayıtlı yerler tarayıcının hafızasında durur; tarayıcı verisini silersen gider. **?** sekmesinden yedek al.
- Hazır noktaların konumları yaklaşıktır.

Veri: NASA GIBS / Black Marble 2016 · Open-Meteo · © OpenStreetMap & CARTO · SunCalc · Leaflet
