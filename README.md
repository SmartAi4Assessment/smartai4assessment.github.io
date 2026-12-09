# SMART-AI4Assessment — Proje Web Sitesi

Erasmus+ KA210-SCH-000452889 projesi için 5 dilli (EN, TR, ES, PL, MK) tek sayfalık web sitesi.

## Klasör yapısı

```
index.html   → sitenin tamamı (tasarım + metinler + 5 dil)
files/       → indirilecek PDF/PPTX dosyaları (rehber, sunum, raporlar)
images/      → galeri ve haber fotoğrafları
```

## GitHub Pages'te yayınlama (yaklaşık 5 dakika)

1. github.com'da ücretsiz hesap açın / giriş yapın.
2. Sağ üstte **+ → New repository**. Ad olarak örneğin `smart-ai4assessment` yazın, **Public** seçin, **Create repository**.
3. Açılan sayfada **uploading an existing file** bağlantısına tıklayın; `index.html`, `files` ve `images` klasörlerini sürükleyip bırakın → **Commit changes**.
4. Depoda **Settings → Pages** menüsüne gidin. *Source*: **Deploy from a branch**, *Branch*: **main** / **(root)** → **Save**.
5. 1–2 dakika sonra siteniz şu adreste açılır:
   `https://KULLANICI-ADINIZ.github.io/smart-ai4assessment/`

## Siteyi güncelleme

`index.html` dosyasını GitHub'da açıp kalem simgesiyle düzenleyebilirsiniz. Sık değişecek her şey dosyanın sonundaki **AYARLAR (CONFIG)** bölümündedir:

| Ne değişecek? | Nereden? |
|---|---|
| Okul e-postası / telefon | `email`, `phone` |
| Polonya ve K. Makedonya ortaklarının adı, şehri | `partners` |
| Rehber / sunum / rapor dosyaları | Dosyayı `files/` klasörüne yükleyin, `files: { guide: "files/rehber.pdf" }` gibi yazın |
| Faaliyet tarihleri ve "Tamamlandı" durumu | `activities` |
| Galeri fotoğrafları | Fotoğrafı `images/` klasörüne yükleyin, `gallery` listesine `{ src: "images/foto.jpg", caption: "Zaragoza 2026" }` ekleyin |
| Haber fotoğrafları | `newsImages` |

Metinlerin kendisi (haberler, hedefler, faaliyet açıklamaları) `const T = { en:{…}, tr:{…}, es:{…}, pl:{…}, mk:{…} }` içinde her dil için ayrı ayrı durur. Yeni haber eklerken `news` listesine 5 dilde de aynı sırayla ekleyin.

## AB görünürlük kuralları — kontrol listesi

- [ ] Footer'daki AB amblemi kodla çizilmiştir. Resmî **"Co-funded by the European Union"** logosunu (Türkiye Ulusal Ajansı / AB görünürlük sayfasından) indirip `images/` klasörüne koymanız ve footer'daki `<svg>` yerine `<img>` olarak kullanmanız önerilir.
- [ ] Sorumluluk reddi metninin Ulusal Ajans'ın güncel önerdiği metinle aynı olduğunu kontrol edin.
- [ ] Proje web sitesi adresini Ulusal Ajans raporlarında ve Erasmus+ Proje Sonuçları Platformu'nda belirtin.
- [ ] Fotoğraflarda öğrenci varsa veli izin belgelerinin alındığından emin olun.
