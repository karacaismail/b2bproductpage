# Test-First Kontrol Listesi

## A. Kısıt testleri (otomatik denetlenebilir)
- [ ] T1 Hiçbir hesaplanmış `font-size` < 16px.
- [ ] T2 Hiçbir hesaplanmış `font-weight` < 400.
- [ ] T3 `border-radius` ≤ 12px (input/pill hariç).
- [ ] T4 320px viewport'ta `scrollWidth <= clientWidth`.
- [ ] T5 Tüm buton/link hedefleri ≥ 44px yükseklik.
- [ ] T6 Yalnızca izinli palet token'ları kullanılmış (rastgele hex yok).
- [ ] T7 Tema değişiminde hiçbir metin/zemin kontrastı 4.5:1 altına düşmüyor.

## B. i18n testleri
- [ ] T8 4 locale'de de taşma/kırpma yok (DE en uzun).
- [ ] T9 ar-SA'da `dir=rtl`, ikon yönleri ve kaydırma yönü doğru.
- [ ] T10 Fiyat/tarih/sayı `Intl` çıktısıyla eşleşiyor.

## C. Etkileşim testleri
- [ ] T11 Varyant seçimi fiyat/stok/teslimatı günceller.
- [ ] T12 Adet MOQ altına inemez (B2B modda).
- [ ] T13 Sticky CTA her scroll konumunda erişilebilir.
- [ ] T14 `prefers-reduced-motion` ile animasyonlar durur.

## D. Dönüşüm testleri
- [ ] T15 Birincil CTA ilk ekranda görünür (320×568).
- [ ] T16 Sepete ekle → onay geri bildirimi 200ms içinde.
