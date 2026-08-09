# Ürün Detay Sayfası — Gereksinim Analizi

## 1. Amaç
Alibaba TR (B2B / toptan / MOQ / tedarikçi) ve Amazon TR (B2C / hızlı teslimat / Prime benzeri / varyant)
paradigmalarını tek bir üründe birleştiren, **mobile-first (320px native)**, tam **g11n/i18n/l10n**
destekli bir Ürün Detay Sayfası (PDP).

## 2. Zorunlu Kısıtlar (brief'ten birebir)
| # | Kısıt | Uygulama |
|---|-------|----------|
| K1 | Dark / Light | `data-theme` + CSS değişkenleri, sistem tercihi + manuel toggle |
| K2 | Mobile first | 320px temel tasarım, 360/390/768/1280 uyarlamaları |
| K3 | Typography first | Roboto, **min font-weight 400**, min font-size **1rem (16px)** |
| K4 | Adaptive AI | Bağlama göre değişen öneri/özet/soru-cevap katmanı |
| K5 | Conversion first | Her ekranda erişilebilir birincil CTA, sticky satın alma çubuğu |
| K6 | Motion first | Giriş, geçiş, mikro-etkileşim; `prefers-reduced-motion` saygısı |
| K7 | Data dense | Ekran başına yüksek bilgi yoğunluğu, tablo/spec/kademeli fiyat |
| K8 | Content first | Kroma değil içerik hiyerarşisi; süs öğesi minimum |
| K9 | Card UI + Flat 2.0 | Kart yüzeyleri, yumuşak gölge, gradient yok, düz renk + ince kenar |
| K10 | Radius | **max 12px** (input hariç — input'ta serbest) |
| K11 | Renk | primary = limon sarısı, secondary = parlamento mavisi — **varyantlar arası değişmez** |
| K12 | Font | Roboto — **varyantlar arası değişmez** |

## 3. Kullanıcı Rolleri
- **B2C alıcı**: tek adet, hızlı teslimat, iade, taksit.
- **B2B alıcı**: MOQ, kademeli fiyat, numune, RFQ (teklif iste), Incoterm.
- **Kurumsal satın almacı**: fatura tipi, vergi no, toplu sipariş, sözleşme.
- **Yurt dışı alıcı**: para birimi, dil, gümrük/vergi öngörüsü, kargo süresi.

## 4. Ana Kullanıcı Hikâyeleri
1. Ürünü 3 saniyede tanımak istiyorum → hero + başlık + fiyat + sosyal kanıt üstte.
2. Varyant seçmeden fiyatın nasıl değiştiğini görmek istiyorum → canlı fiyat + stok.
3. Toptan alacaksam adet arttıkça fiyatın düştüğünü görmek istiyorum → kademeli fiyat tablosu.
4. Kargonun ne zaman geleceğini kendi şehrime göre bilmek istiyorum → konum bazlı teslimat.
5. Kendi dilimde ve para birimimde görmek istiyorum → dil/para/ülke seçici (header 1. katman).
6. Ürünle ilgili soruyu yazıp cevabı hemen almak istiyorum → Adaptive AI paneli.
7. Uzun sayfada kaybolmadan satın alabilmek istiyorum → sticky CTA + bölüm sekmeleri.

## 5. Kabul Kriterleri
- 320px'te yatay kaydırma **yok**.
- Dokunma hedefi **min 44×44px**.
- Hiçbir metin 16px altında değil, hiçbir ağırlık 400 altında değil.
- Tüm etkileşimli öğelerde görünür focus halkası.
- RTL (Arapça) modda düzen tam aynalanır; ikon yönleri döner.
- Fiyat/tarih/sayı biçimleri `Intl` API ile locale'den gelir; string birleştirme ile üretilmez.
- Tema değişimi 1 kare içinde, layout kaymadan uygulanır.
