# LGOS — LinkedIn Growth Operating System · Sistem Mimarisi

> TDG marka ailesinin LinkedIn büyüme sistemi. Bu dosya haritadır: neyin nerede yaşadığını ve
> aylık döngünün nasıl aktığını gösterir. İçerik burada tekrarlanmaz.
> Kuruluş: 7 Tem 2026 (danışmanlık) · LGOS yükseltmesi: 10 Tem 2026.

## Yeni başlayan için okuma sırası

1. `00-DANISMANLIK-PLANI.md` — görev tanımı ve çalışma modeli
2. `02-strateji/yeni-paylasim-stratejisi.md` — yürürlükteki strateji (veriye dayalı)
3. `Decision_Register.md` — alınmış kararlar (tartışmayı tekrarlama, D-ID'ye bak)
4. `02-strateji/bilgi-tabani.md` — markalar, yazım standardı, görsel kimlik (kanonik)

## Sistem Katmanları

| Katman | Dosya | Ne yapar |
|---|---|---|
| **Araştırma OS** | `04-performans/arastirma-os.md` | Veri kaynağı haritası (LinkedIn export'ları = birincil doğruluk kaynağı), rakip/trend katmanı, içgörü hattı |
| **Ölçüm OS** | `04-performans/olcum-os.md` | 12 KPI'lık katalog, haftalık/aylık scorecard, "En İyiler" tabloları |
| **Öğrenme OS** | `02-strateji/ogrenme-os.md` | Aylık öğrenme döngüsü + Hook/CTA/konu/prompt kütüphaneleri (kanıtlı) |
| **Bilgi Tabanı** | `02-strateji/bilgi-tabani.md` | Ürünler, terminoloji (D-003), görsel kimlik — tek kaynak kuralı |
| **Karar Defteri** | `Decision_Register.md` | Tüm kararlar D-ID ile; incelemeler atıf yapar, tekrarlamaz |
| **Ajan Yönetişimi** | `07-ajan-tartismasi/00-ajan-yonetisimi.md` | 8 ajanın sorumluluk sınırları + inceleme akışı |

## Aylık Döngü

```
AYIN SON HAFTASI
  1. Export yenile → analiz raporu (Analytics Reviewer doğrular)     [Araştırma OS]
  2. Öğrenme döngüsü: kütüphaneler + strateji güncellenir             [Öğrenme OS]
  3. Yeni ay planı yazılır — her içerikte "Neden: <veri/D-ID>"        [03-icerik-paketleri/]
  4. Ön kontrol: Fact Checker + Knowledge Manager                     [Ajan Yönetişimi]
  5. Tur 1–2 ajan incelemesi → kararlar Decision_Register'a           [Karar Defteri]
  6. Onaylı düzeltmeler plana İŞLENİR → kurumsal onay sunumu          [06-sunumlar/]
AY BOYUNCA
  7. Yayın + her Cuma 15 dk haftalık scorecard                        [Ölçüm OS]
AY SONU
  8. Aylık ticari özet CEO ile okunur → döngü 1'e döner               [Ölçüm OS]
```

## Klasör Haritası

| Yol | İçerik |
|---|---|
| `00-DANISMANLIK-PLANI.md` | Ana plan, çalışma döngüsü, veri istek listesi |
| `01-sablonlar/` | Teslimat formatı, haftalık rapor şablonu, içerik brief'i |
| `02-strateji/` | Yürürlükteki strateji, marka profilleri, bilgi tabanı, öğrenme OS (`icerik-plani.md` = arşiv) |
| `03-icerik-paketleri/` | Aylık içerik planları + görsel/video üretim promptları |
| `04-performans/` | XLS export'lar (ham veri), aylık analiz raporları, araştırma OS, ölçüm OS |
| `05-görseller ve sunum sablonu/` | Template.pptx, kurumsal görsel örnekleri, videolar |
| `06-sunumlar/` | Aylık onay sunumları (PPTX) |
| `07-ajan-tartismasi/` | Ajan yönetişimi + tur raporları (`turN-<ajan>.md`) |
| `Decision_Register.md` | Karar defteri |
| `CHANGELOG.md` | Sistem değişiklik günlüğü |

## Değişmez İlkeler

1. **Veri anekdotu yener** — iddialar export verisine veya D-ID'ye dayanır (D-002).
2. **Tek kaynak** — bilgi bir dosyada yaşar, gerisi atıf yapar (bilgi-tabani kuralı).
3. **Karar tekrar tartışılmaz** — yeniden açmak yeni kanıt gerektirir (Decision_Register kuralı).
4. **Her içeriğin "Neden:" satırı vardır** — gerekçesiz içerik plana giremez.
5. **Onaylanan düzeltme plana işlenmeden sunum üretilmez** (GM Tur 2 şartı).
