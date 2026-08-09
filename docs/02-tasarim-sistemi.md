# Tasarım Sistemi (bu proje için)

## Renk — sabit, varyantlar arası değişmez
| Rol | Token | Light | Dark |
|-----|-------|-------|------|
| Primary (limon sarısı) | `--p` | #F4E409 | #F4E409 |
| Primary koyu | `--p-d` | #D9CB06 | #E7D708 |
| Primary üzeri metin | `--on-p` | #10263D | #10263D |
| Secondary (parlamento mavisi) | `--s` | #10263D | #16324F |
| Secondary açık | `--s-l` | #1E4870 | #24558A |
| Arka plan | `--bg` | #F4F6F8 | #0B1521 |
| Yüzey (kart) | `--su` | #FFFFFF | #122233 |
| Yüzey-2 | `--su2` | #EEF2F6 | #182C41 |
| Metin | `--tx` | #10263D | #E8EEF4 |
| İkincil metin | `--tx2` | #4A6178 | #9FB3C6 |
| Kenar | `--bd` | #DCE4EC | #24384E |
| Başarı / Uyarı / Hata | `--ok`/`--wn`/`--er` | #1E7A4B / #B26A00 / #B3261E | #45C287 / #E9A93A / #F2857E |

Limon sarısı **yalnızca** birincil eylem, fiyat vurgusu, aktif durum ve marka aksanı için.
Parlamento mavisi taşıyıcı yüzey/başlık rengi. Gradient yok (Flat 2.0).

## Tipografi — Roboto, min 400, min 1rem
| Rol | Boyut | Ağırlık |
|-----|-------|---------|
| Display | 2.25rem | 700 |
| H1 | 1.75rem | 700 |
| H2 | 1.375rem | 700 |
| H3 | 1.125rem | 500 |
| Body | 1rem | 400 |
| Body-strong | 1rem | 500 |
| Caption (min) | 1rem | 400 |
Not: 1rem altına inilmediği için "caption" ayrımı **renk ve ağırlıkla** yapılır, boyutla değil.

## Şekil
- Radius: 12px (kart), 10px (buton/chip), 8px (rozet) — **hiçbiri 12px'i geçmez**.
- Input: kural dışı, pill (999px) kullanılabilir.
- Gölge: `0 1px 2px rgba(16,38,61,.06), 0 2px 8px rgba(16,38,61,.06)` — düşük, yayılmasız.

## Spacing
4 tabanlı: 4 / 8 / 12 / 16 / 20 / 24 / 32 / 40. Mobil kenar boşluğu 16px (320px'te 12px).

## Motion
- `--e`: cubic-bezier(.2,.8,.2,1), süre 160ms (mikro) / 240ms (panel) / 320ms (sayfa).
- Giriş: 8px yukarı + opacity. Fiyat değişimi: sayı flip. CTA: basınç (scale .97).
- `prefers-reduced-motion: reduce` → tüm süreler 0.01ms.
