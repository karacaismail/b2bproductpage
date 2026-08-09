# B2B / B2C Ürün Detay Sayfası — 12 Paradigma

Alibaba Türkiye + Amazon Türkiye tarzı, **tek üründe 12 farklı tasarım paradigması** sunan,
tam **i18n / l10n / g11n** destekli, mobile-first bir e-ticaret ürün detay sayfası laboratuvarı (PDP Lab).

🔗 **Canlı**: https://karacaismail.github.io/b2bproductpage/

## Özellikler

- **12 tasarım paradigması** (tweaker ile canlı geçiş): Classic Marketplace, B2B Trade Desk, Story Scroll,
  Spec Grid, Conversational (Adaptive AI), Bottom Sheet, Card Deck, Split Compare, Live Commerce,
  Configurator, Trust & Compliance, Ultra Dense.
- **Tweaker paneli**: Tema (dark/light), dil & para birimi (tr-TR ₺ / en-US $ / ar-SA ر.س / de-DE €),
  ekran genişliği (320 / 390 / 768 / 1280), alıcı modu (B2C / B2B), ve paradigma seçimi.
- **Gerçek medya**: Her varyantta ürün görselleri (Unsplash), galeri **video** oynatıcı (otomatik oynatan,
  sessiz, döngülü) ve **3D model** (Sketchfab embed). P1 galeride Görsel / Video / 3D / 360° geçişi.
- **i18n / l10n / g11n**: `Intl.NumberFormat`, `Intl.DateTimeFormat`, `Intl.RelativeTimeFormat`,
  RTL (Arapça) desteği, para birimi dönüşümü, yerelleştirilmiş içerik.
- **Tasarım sistemi**: Primary = limon sarısı, Secondary = parlamento mavisi. Roboto (min 400),
  min font 1rem+, input hariç max 12px radius, Card UI + Flat 2.0, motion-first.
- **Mobile-first**: 320px native temel alınır, geniş ekranlara adaptif.

## Yapı

| Dosya | Açıklama |
|------|----------|
| `index.html` | Ana sayfa — 12 paradigmalı bileşen (dc-runtime şablonu) |
| `support.js` | dc-runtime — React'i CDN'den kendi yükler, şablonu render eder (standalone) |
| `docs/` | Gereksinim analizi, bilgi mimarisi, tasarım sistemi, i18n, paradigmalar, test planı |
| `.nojekyll` | GitHub Pages'in Jekyll işlemesini devre dışı bırakır |

## Çalıştırma

Tamamen statik; herhangi bir HTTP sunucusu yeterli:

```bash
python3 -m http.server 8000
# http://localhost:8000/index.html
```

## Medya kaynakları

- Görseller: [Unsplash](https://unsplash.com)
- Video: [Mixkit](https://mixkit.co)
- 3D model: [Sketchfab](https://sketchfab.com)
