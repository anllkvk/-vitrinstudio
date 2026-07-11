# CHANGELOG

> Sistem düzeyindeki değişikliklerin günlüğü. İçerik düzeltmeleri buraya yazılmaz (onlar Decision_Register'da);
> mimari, süreç ve dosya yapısı değişiklikleri yazılır. Her aylık öğrenme döngüsü tek satırla kapanır.

## 2026-07-11 (3) — LGOS uygulaması v3: üretim tezgâhı

- Takvim çok-aylı oldu: yeni ay planları Claude Code'un ürettiği JSON ile "Takvime al" kutusundan içe aktarılıyor (Ağustos yerleşik); sihirbaz 3. ve 6. adım promptları JSON şeması üretecek şekilde güncellendi.
- Yeni **İçgörü** sekmesi: 12 aylık analiz uygulamaya gömüldü — sayfa karnesi, en iyi/batıran gönderiler rakamlarıyla, en iyi saatler, 5 bulgu.
- Yeni **Kaynaklar** sekmesi: marka blog dizini (aktiflik durumlu) + konu havuzu (7 Eylül adayı yerleşik; kullanıcı ekleyebilir, "kullanıldı" işaretlenebilir) — her konudan tek tıkla kural-gömülü üretim promptu.
- Tek içerik brief üreticisi ortak fonksiyona bağlandı; hızlı üretim akışı: İçgörü → Kaynaklar → prompt → Claude Code → JSON → takvim.

## 2026-07-11 (2) — D-016 hedef revizyonu + LGOS uygulaması v2

- **D-016 kaydedildi ve işlendi:** Yönetim taahhüdü "18/18 aksamasız yayın + izlenme +%15–20" oldu; yorum hedefi (eski ≥15) 8–15 bandında "taban oluşturma metriği"ne çevrildi — `yeni-paylasim-stratejisi.md`, `olcum-os.md` ve yönetim maili güncellendi.
- LGOS uygulaması v2 (aynı adres): panel hedef kartları D-016'ya göre yenilendi; 18 pakete görsel üretim durumu rozetleri eklendi (8 hazır / 3 video / 2 carousel / foto / anket sonucu); yönetim maili tek tık kopyalanabilir; karar listesine D-016 girdi.

## 2026-07-11 — Sunum Rev. 3 düzeltmeleri + görsel PDF eki

- `2026-08-Icerik-Onay-Sunumu-Rev3.pptx` (kullanıcının görsel eklenmiş kopyası) onarıldı: caption taşmaları giderildi, kaybolan uzun tireler kanonik Rev-2 metinleriyle geri getirildi, tipografi tek tipe bağlandı (başlık 17 · üst bant 13 · ID 12 · caption 9/0,9 satır aralığı · etiketler 10 kalın — tümü Open Sans). 6 slayt PNG çıktısıyla gözle doğrulandı.
- `08-görseller ve pdf sunum sablonu/2026-08-Icerik-Gorselleri.pdf` üretildi: TDG antetli şablon üzerinde 8 görsel, takvim sırasıyla, **kayıpsız** gömme (Word PDF çıktısı JPEG sıkıştırması yaptığı için pdf-lib ile kuruldu; 0 DCTDecode, orijinal çözünürlük korunmuş). Düzenlenebilir eş: aynı klasörde `.docx`.
- Not: klasördeki "TDG-G-02 ttaas.png" aslında TDG-G-01 görseli, "TDG-G-02r.png" gerçek G-02 — PDF'te doğru paketlerle etiketlendi.

## 2026-07-10 (3) — Blog linkleri teyit edildi + onay sunumu Rev. 2

- **D-013(b) kapandı (hedef: 25 Tem — erken):** Ağustos planındaki 10 hedef URL canlı sitelerden teyit edilip plana işlendi — TDG blogu (Is AI Slowing Down, AI-Enhanced ERP&CRM, RAG karşılaştırması), Ecosh (SFA, activities-vs-goals, 6 Golden Tips, Excel'in gizli maliyetleri — birebir konu eşleşmesi), MultiBrowser (consistent test results), browseemall.com/tour, selenium.academy/appium-catalog, ttaas.net. UTM parametreleri yayın öncesi eklenecek.
- `04-performans/arastirma-os.md` §4b: blog taramasından 7 taze Eylül aday konusu kaydedildi (MultiBrowser CI/CD + happy-path + Playwright yazıları, Ecosh face-to-face + field team, TDG outsourcing + liderlik).
- `06-sunumlar/2026-08-Icerik-Onay-Sunumu-Rev2.pptx` üretildi (22 slayt): tüm Rev. 2 içerik düzeltmeleri + 2 yeni tTaaS slaytı (TTAAS-01/02) + kapakta "18 yayın / Rev. 2" ibaresi. Orijinal sunum karşılaştırma için korundu; onaya **Rev2 dosyası** girer.

## 2026-07-10 (2) — Onaylı Tur-2 kararları plana işlendi

- `2026-08-agustos-icerik-plani.md` → **Rev. 2**: D-002 (30x → "Found late. Paid twice." + yeni açılış), D-003 (#tTaaS, Selenium.Academy), D-005 (T-04 → 27 Ağu; anket 5 gün; **TTAAS-01/02 bölümü eklendi → 18 yayın**; üretim gate notları), D-006 (CTA rotasyonu), D-007 (anket seçenekleri widget bloğuna), D-008 (Safari/Excel tonu) + onaylı ECO-01/SEL-01 hook revizyonları ve sunum yerleşim gerekleri
- `2026-08-gorsel-uretim-promptlari.md`: D-011 renk düzeltmeleri (#404040/#EEEEEE/#1A8C96), G-01 başlığı, V-01 overlay + TTAAS-01 yeniden kullanım notu, T-04 tarih/etiket
- `yeni-paylasim-stratejisi.md`: Selenium.Academy yazımı (2 yer)
- `01-sablonlar/icerik-teslimat-formati.md`: örnekteki "30x"e D-002 uyarı notu
- `Decision_Register.md`: D-002/003/005/006/007/008/011 → "Onaylandı ve işlendi"; GM nihai oy şartı 2 kapandı
- Kalan açıklar: D-010 (BEA↔MB kararı), D-013 (25/31 Tem teslimleri), D-001 ön koşulları (8 Ağu), sunumun Rev. 2 ile yeniden üretimi

## 2026-07-10 — LGOS yükseltmesi

**Eklendi:**
- `Decision_Register.md` — Tur 1–2 ajan incelemesinden 15 karar (D-001…D-015) çıkarılıp kayda alındı; 2'si AÇIK (D-010, D-013)
- `SYSTEM_ARCHITECTURE.md` — sistem haritası, aylık döngü, değişmez ilkeler
- `04-performans/arastirma-os.md` — Araştırma OS; iki TDG export dosyasının sayfa eşleşmesi içerik diliyle çözüldü (technologydevelopmentgroup = Global/EN, tdg---technology-development-group = Türkiye/TR)
- `04-performans/olcum-os.md` — Ölçüm OS; D-004 scorecard'ı + 12 KPI + "En İyiler" tabloları
- `02-strateji/ogrenme-os.md` — Öğrenme OS; Hook/CTA/konu/prompt kütüphaneleri kanıtlı olarak tohumlandı
- `02-strateji/bilgi-tabani.md` — Bilgi Tabanı; yazım standardı (D-003) ve görsel kimlik kanonikleştirildi
- `07-ajan-tartismasi/00-ajan-yonetisimi.md` — 4 mevcut ajanın sorumlulukları netleştirildi; 4 yeni ajan eklendi: Fact Checker, Growth Reviewer, Analytics Reviewer, Knowledge Manager

**Değişti (küçük, cerrahi):**
- `02-strateji/icerik-plani.md` — arşiv bandı eklendi (yeni-paylasim-stratejisi yürürlükte)
- `02-strateji/marka-profilleri.md` — TDG sayfa/export eşleşmesi işlendi
- `02-strateji/yeni-paylasim-stratejisi.md` — D-004 KPI revizyonu + D-012 link muafiyeti notu işlendi
- `00-DANISMANLIK-PLANI.md` — klasör rehberi LGOS yapısıyla güncellendi

**Açık işler (öncelik sırasıyla):**
1. Onaylı düzeltmelerin (D-002/003/005/006/007/008/011) `03-icerik-paketleri/` dosyalarına işlenmesi — sunum üretiminden önce zorunlu
2. D-013 teslimleri: blog linkleri (25 Tem), B-plan caption'lar + ilk hafta üretimi (31 Tem)
3. D-010: BrowseEmAll↔MultiBrowser kararı + MultiBrowser sayfa teyidi
4. Takipçi/ziyaretçi taban çizgileri (olcum-os KPI 5–6) — Ağustos başında alınacak

## 2026-07-07 → 2026-07-10 — Kuruluş (geriye dönük özet)

- 7 Tem: Danışmanlık sistemi kuruldu (plan, şablonlar, marka profilleri, varsayımsal 4 haftalık plan)
- 9–10 Tem: 5 sayfanın 365 günlük LinkedIn export'ları alındı (Batur Bey + Ezgi Hanım)
- 10 Tem: Veri analizi (`analiz-2026-07-veri-raporu.md`, 122 gönderi) → veriye dayalı yeni strateji → Ağustos planı (16 içerik) + görsel promptları → 2 turlu ajan incelemesi ("onaylandı şartlarla")
