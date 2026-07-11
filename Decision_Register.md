# Karar Kayıt Defteri (Decision Register)

> **Amaç:** Yönetim ve ajan turlarında alınan kararların tek kaynağı. Gelecek incelemeler tartışmayı
> tekrarlamaz, karar ID'sine atıf yapar (örn. "D-002 gereği"). Bir kararı yeniden açmak **yeni kanıt** gerektirir.
> **Bakım sahibi:** Knowledge Manager ajanı — `07-ajan-tartismasi/00-ajan-yonetisimi.md`
> **Kaynaklar:** `07-ajan-tartismasi/` Tur 1–2 (10 Tem 2026) ve `02-strateji/yeni-paylasim-stratejisi.md`

## Durum Özeti

| ID | Karar (özet) | Sahip | Durum |
|---|---|---|---|
| D-001 | tTaaS sayfası: Ağustos soft-launch, Eylül 2/ay | GM + içerik sahibi | ✅ Onaylandı |
| D-002 | Rakamsal iddia disiplini — "30x" kaldırıldı | İçerik Üretici + Fact Checker | ✅ Onaylandı ve işlendi |
| D-003 | Bağlayıcı marka yazım standardı | Format Kontrolörü | ✅ Onaylandı ve işlendi |
| D-004 | Tek scorecard: haftalık + aylık ticari KPI, UTM zorunlu | GM + CEO | ✅ Onaylandı |
| D-005 | Ağustos takvim revizyonu (18 yayın) | GM | ✅ Onaylandı ve işlendi |
| D-006 | CTA rotasyonu — 6 kapanış tipi | İçerik Üretici | ✅ Onaylandı ve işlendi |
| D-007 | Anket seçenekleri ≤30 karakter, nihai setler | İçerik Üretici | ✅ Onaylandı ve işlendi |
| D-008 | Üçüncü taraf / rakip iğnelemesi yasağı | CEO | ✅ Onaylandı ve işlendi |
| D-009 | Kültür içeriği sahiciliği + advocacy listesi | GM | ✅ Onaylandı |
| D-010 | BrowseEmAll ↔ MultiBrowser marka ilişkisi | CEO | 🔓 AÇIK |
| D-011 | Görsel prompt renk düzeltmeleri | Format Kontrolörü | ✅ Onaylandı ve işlendi |
| D-012 | Link ilk yoruma + format muafiyetleri | İçerik Üretici | ✅ Onaylandı |
| D-013 | Bağımlılık yönetimi (B-plan caption, link teyidi, üretim gate) | İçerik sahibi | 🔓 AÇIK (son tarih: 31 Tem) |
| D-014 | Grup genelinde ayda ≥3 video | İçerik Üretici | ✅ Onaylandı |
| D-015 | Teknik içerik yalnızca ürün sayfalarında, carousel formatında | İçerik Üretici | ✅ Onaylandı |
| D-016 | Ağustos hedef seti revizyonu — yorum hedefi taban metriğine çevrildi | İçerik sahibi | ✅ Onaylandı ve işlendi |

> ✅ **Uygulama notu (güncellendi 10 Tem 2026):** D-002, D-003, D-005, D-006, D-007, D-008 ve D-011
> `03-icerik-paketleri/` dosyalarına ve stratejiye **birebir işlendi** (plan Rev. 2 — 18 yayın).
> GM Tur 2 nihai oy şartı 2 kapandı. Kalan açıklar: D-010 (BEA↔MB kararı) ve D-013 (31 Tem teslimleri).

---

## Karar Detayları

### D-001 — tTaaS sayfası aktivasyonu
- **Problem:** En güçlü kanıtlanmış içerik kendi sayfasında sıfır görünür; ama boş kapasiteyle sayfa açmak ayda +4 kalıcı taahhüt ve düzensizlik cezası riski.
- **Kanıt:** tTaaS gönderisi TDG Global yıllık rekoru (1.635 izlenme, iki dilde kanıtlı); düzensiz takvimin erişimi kestiği 12 aylık veri (Bulgu 5).
- **Karar:** Sıfır ek üretimli soft-launch — 12 Ağu: V-01 video uyarlaması tTaaS sayfasından native + TDG Global repost; 26 Ağu: G-01 statik EN uyarlaması. Sayfa yöneticisi + banner (1128×191) / logo (400×400) / About metni **8 Ağustos'a kadar** hazır ve format onaylı. Eylül: 2 gönderi/ay soft-launch; kapasite testi geçilirse Ekim'de 4/ay.
- **Durum:** ✅ Onaylandı (CEO + GM uzlaşması, Tur 2)
- **İş etkisi:** Kanıtlanmış en yüksek getirili ürün içeriği kendi kanalına taşınır; ~1 saat/ay ek operasyonla yeni satış kanalı açılır.
- **Etkilenen dosyalar:** `03-icerik-paketleri/2026-08-agustos-icerik-plani.md`, `02-strateji/yeni-paylasim-stratejisi.md`

### D-002 — Rakamsal iddia disiplini ("30x" vakası)
- **Problem:** "Production bug = 30x cost" iddiası kaynaksız; QA kitlesi bu "yazılım folklorunu" bilir, sorgulanırsa marka güvenilirliği zedelenir.
- **Kanıt:** Üç ajan bağımsız olarak aynı riski işaretledi; rakamın IBM'e atfedilen doğrulanamaz kaynak olduğu tespit edildi (İçerik Üretici, Tur 1).
- **Karar:** Rakam tamamen çıkarıldı. Nihai açılış: *"The most expensive bug you'll ship this year is the one your users find before you do."* Görsel başlığı: **"Found late. Paid twice."** Genel kural: şirketi bağlayan her rakam/sıklık iddiası ya kaynaklanır ya kaldırılır; teyitsizler ⚠️ ile işaretlenir ("her hafta bir müşteri soruyor" dahil).
- **Durum:** ✅ Onaylandı ve işlendi (10 Tem 2026 — caption, görsel promptu, V-01 overlay; şablon örneğine uyarı notu eklendi)
- **İş etkisi:** İtibar riski sıfırlanır; Fact Checker ajanının kuruluş gerekçesidir.
- **Etkilenen dosyalar:** `2026-08-agustos-icerik-plani.md` (TDG-G-01), `2026-08-gorsel-uretim-promptlari.md` (G-01, V-01 overlay)

### D-003 — Bağlayıcı marka yazım standardı
- **Problem:** #TaaS jenerik etiketi marka görünürlüğünü rakiplere kaptırıyor; "Selenium Academy" tescilli yazımı ihlal ediyor.
- **Kanıt:** Format Kontrolörü Tur 1 bulgu 1 ve 3; İçerik Üretici mutabakatı.
- **Karar:** Yazım tablosu bağlayıcıdır (kanonik kopya: `02-strateji/bilgi-tabani.md` §Terminoloji). Özet: tTaaS/#tTaaS, Selenium.Academy (hashtag'de #SeleniumAcademy), jenerik kavram daima açık yazılır ("Test as a Service" — asla "TaaS").
- **Durum:** ✅ Onaylandı ve işlendi (plan, promptlar, strateji tablosu; sunum slaytları yeniden üretimde uygulanacak)
- **İş etkisi:** Marka etiketi trafiği rakiplere/jenerik akışa kaçmaz; tescil tutarlılığı korunur.
- **Etkilenen dosyalar:** `2026-08-agustos-icerik-plani.md`, sunum slaytları, `bilgi-tabani.md`

### D-004 — Tek ölçüm çerçevesi: scorecard + ticari KPI + UTM
- **Problem:** Hedef tablosu yalnızca izlenme/yorum sayıyordu; tıklama, takipçi, demo talebi yoktu ("Biz beğeni değil müşteri arıyoruz" — CEO). Haftalık ölçüm ritmi tanımsızdı.
- **Kanıt:** CEO Tur 1 itiraz 3 + GM Tur 1 şart 4; Tur 2'de birleştirildi.
- **Karar:** Tek sayfalık scorecard — **haftalık katman** (her Cuma 15 dk, içerik sahibi): izlenme, yorum, anket oyu, ilk-yorum link tıklaması. **Aylık katman** (CEO ile okunur): sayfa başına net takipçi artışı, toplam tıklama, tTaaS/Ecosh web yönlendirmesi, demo/DM talebi. Tüm ilk-yorum linklerine **UTM zorunlu**. Strateji KPI'ı revize: TDG sayfaları + Ecosh 4/ay, ürün sayfaları 2/ay. Uygulama: `04-performans/olcum-os.md`.
- **Durum:** ✅ Onaylandı — 1 Ağustos'tan itibaren işler
- **İş etkisi:** İçerik yatırımı ticari sonuçla (trafik, takipçi, lead sinyali) ölçülür hâle gelir.
- **Etkilenen dosyalar:** `04-performans/olcum-os.md`, `02-strateji/yeni-paylasim-stratejisi.md`

### D-005 — Ağustos takvim revizyonu (16 → 18 yayın)
- **Problem:** 28 Ağustos'ta çift marka çakışması + anket zinciri kırıktı (7 günlük anket 28 sabahı kapanmamış oluyor); ilk haftaya üretim yığılması.
- **Kanıt:** GM Tur 1 şart 1–2; GM Tur 2 revize takvim tablosu.
- **Karar:** Anket süresi 5 gün (kapanış 26 Ağu Çar); TDG-T-04 → **27 Ağu Perşembe** (görseli 27 sabahı üretilir); ECO-04 28 Cuma'da yalnız kalır. TTAAS-01 (12 Ağu) ve TTAAS-02 (26 Ağu) eklendi → 18 yayın / ~16 üretim. Tüm ilk hafta teslimatları **31 Temmuz EOD** onaylı; V-02 yetişmezse statik görsele düşer (otomatik değil — son çare, CEO çekincesi). Bağlayıcı takvim: GM Tur 2 tablosu.
- **Durum:** ✅ Onaylandı ve işlendi (T-03/T-04 tarihleri, TTAAS-01/02 bölümü, üretim gate notları)
- **İş etkisi:** Yayın çakışması ve boş slot riski kapanır; Cuma hipotezi temiz test edilir.
- **Etkilenen dosyalar:** `2026-08-agustos-icerik-plani.md`, `2026-08-gorsel-uretim-promptlari.md` (T-04 tarihi)

### D-006 — CTA rotasyonu
- **Problem:** 16 gönderinin ~14'ü aynı "soru + 👇" kalıbıyla bitiyordu — kitle yorgunluğu ve "template" algısı.
- **Kanıt:** İçerik Üretici Tur 1; rotasyon tablosu Tur 2 teslimatı.
- **Karar:** 6 kapanış tipi rotasyonu: Soru+👇 (6) / Anket (2) / Agree-disagree (2) / Deneyim paylaşımı (3) / Tag-a-colleague (2) / Sessiz kapanış (1). Aynı sayfada üst üste aynı kalıp gelmez. Kanonik kütüphane: `02-strateji/ogrenme-os.md` §CTA Kütüphanesi.
- **Durum:** ✅ Onaylandı ve işlendi (G-02 agree/disagree, G-04 + BEA-01 tag, T-04 sessiz kapanış, ECO-02 emoji standardı, anket 🔘 temizliği)
- **İş etkisi:** Etkileşim çeşitliliği; sayfa başına 4 gönderilik ayda kalıp sırıtması engellenir.
- **Etkilenen dosyalar:** `2026-08-agustos-icerik-plani.md`, `ogrenme-os.md`

### D-007 — Anket seçenekleri: LinkedIn 30 karakter limiti
- **Problem:** "Yönetim beklentisi gerçekçi değil" (33 kr.) yayında kesilirdi.
- **Kanıt:** İçerik Üretici Tur 1 (teknik bulgu); Tur 2 nihai setler.
- **Karar:** TR: Veri altyapısı hazır değil / Yetkin ekip bulunamıyor / **Gerçekçi olmayan beklentiler** / Bütçe/maliyet belirsizliği. EN: A dedicated QA team / Developers themselves / Shared: QA + dev pairing / **External testing partner**. Kural: anket seçeneği ≤30 karakter, marka reklamı gibi durmaz.
- **Durum:** ✅ Onaylandı ve işlendi (seçenekler caption'dan çıkarılıp operasyon bloğuna alındı; T-04 prompt etiketi de uyarlandı)
- **Etkilenen dosyalar:** `2026-08-agustos-icerik-plani.md` (TDG-G-03, TDG-T-03)

### D-008 — Üçüncü taraf / rakip iğnelemesi yasağı
- **Problem:** "We all know the answer" (Safari iması) ve "what Excel can't do" kurumsal sayfada üçüncü tarafı olumsuz konumlandırıyor.
- **Kanıt:** CEO Tur 1 talep 4; Format Tur 1 bulgu 10.
- **Karar:** Kurumsal sayfalarda rakip/üçüncü taraf iğnelemesi yapılmaz. Uygulama: "We all know the answer" → *"The answer might surprise you — test it."*; Excel cümlesi → *"here's what Excel was never designed to do"*.
- **Durum:** ✅ Onaylandı ve işlendi (BEA-01 Safari iması kaldırıldı, ECO-04 Excel tonu yumuşatıldı)
- **Etkilenen dosyalar:** `2026-08-agustos-icerik-plani.md` (BEA-01, ECO-04)

### D-009 — Kültür içeriği sahiciliği + employee advocacy listesi
- **Problem:** 25 Ağustos kültür gönderisi gerçek fotoğraf bekliyor; Ağustos izin sezonunda "şirketten alınacak" sahipsiz. Repost desteği plansız.
- **Kanıt:** İznik gönderisi %27,2 ER ile veri setinin şampiyonu ama 184 izlenmede kaldı (Bulgu 4) — advocacy eksikliği.
- **Karar:** Kültür içeriğinde yapay/stok görsel yasak, yalnız gerçek fotoğraf + gerçek hikâye. Fotoğraf sorumlusu isimle atanır, teslim **18 Ağustos**; gelmezse gönderi Eylül'e kayar, yerine hazır yedek girer. Repost için 3–5 çalışan ismi **önceden** belirlenir.
- **Durum:** ✅ Onaylandı — sorumlu isim ataması bekliyor
- **İş etkisi:** En yüksek ER'li içerik tipi erişim motoruna dönüşür; itibar korunur.
- **Etkilenen dosyalar:** `2026-08-agustos-icerik-plani.md` (TDG-G-04)

### D-010 — BrowseEmAll ↔ MultiBrowser marka ilişkisi 🔓
- **Problem:** BrowseEmAll sayfasından MultiBrowser blog linki veriliyor; müşteri hangi ürünü alacağını bilmeli. MultiBrowser LinkedIn sayfasının varlığı bile teyitsiz.
- **Kanıt:** CEO Tur 1 talep 4; `marka-profilleri.md` [BEKLENİYOR] alanı.
- **Karar:** **HENÜZ ALINMADI.** İki ürünün LinkedIn ilişkisi tek paragraflık karara bağlanacak (tek çatı mı, ayrı sayfalar mı); MultiBrowser sayfası varlığı Ağustos'tan önce teyit edilecek.
- **Durum:** 🔓 AÇIK — CEO'nun vazgeçilmez şartlarından; kapanmadan Eylül planı yazılmamalı
- **Etkilenen dosyalar:** `marka-profilleri.md`, gelecek ay planları

### D-011 — Görsel prompt renk düzeltmeleri
- **Problem:** Promptlarda kurumsal palet dışı kodlar: #2B2B2B (koyu), yeşil vurgu, #D9D9D9 (açık gri).
- **Kanıt:** Format Tur 1 bulgu 4, 5, 8; kurumsal palet `bilgi-tabani.md` §Görsel Kimlik.
- **Karar:** #2B2B2B → **#404040** (G-01, B-01, B-02, V-01, V-03); "green accents" → **teal #1A8C96** (S-01); #D9D9D9 → **#EEEEEE** (T-04).
- **Durum:** ✅ Onaylandı ve işlendi (tüm hex kodları düzeltildi; B-02/V-01/V-03'teki kodsuz "dark charcoal" ifadelerine #404040 eklendi)
- **Etkilenen dosyalar:** `2026-08-gorsel-uretim-promptlari.md`

### D-012 — Link ilk yoruma + muafiyetler
- **Problem:** Dış linkli gönderinin erişimi algoritma tarafından kısılır; ama her gönderi tipi link gerektirmez.
- **Kanıt:** Strateji Kural 2; Format Tur 1 bulgu 9 (ECO-03 link eksiği + muafiyet önerisi).
- **Karar:** Blog kaynaklı her gönderide link ilk yoruma (UTM'li — D-004). **Muafiyet:** anket, kültür ve topluluk-sorusu gönderilerinde link zorunlu değil. ECO-03'e "6 Golden Tips" linki eklenir.
- **Durum:** ✅ Onaylandı — muafiyet notu stratejiye işlendi
- **Etkilenen dosyalar:** `yeni-paylasim-stratejisi.md`, `2026-08-agustos-icerik-plani.md` (ECO-03)

### D-013 — Bağımlılık yönetimi ve üretim gate'leri 🔓
- **Problem:** Anket sonucuna / yorumlara / şirketten gelecek malzemeye bağlı içerikler boş slot riski taşıyor; blog linkleri teyitsiz.
- **Kanıt:** CEO Tur 1 talep 5; GM Tur 1 şart 3.
- **Karar:** (a) Her bağımlı içerik için B-planı caption **31 Temmuz'a kadar** yazılır. (b) Tüm blog/hedef URL'leri (ttaas.net dahil) **25 Temmuz'a kadar** teyit edilir. (c) Yönetim onayı **24–31 Temmuz** haftasında alınır. (d) İlk hafta teslimatları 31 Temmuz EOD onaylı.
- **Durum:** 🔓 AÇIK — **(b) KAPANDI 10 Tem:** 10 hedef URL'nin tamamı canlı sitelerden teyit edilip plana işlendi (UTM parametreleri yayın öncesi eklenecek). Kalan: (a) B-plan caption'lar, (c) yönetim onayı, (d) üretim gate.
- **Etkilenen dosyalar:** `2026-08-agustos-icerik-plani.md`

### D-014 — Video kuralı: grup genelinde ayda ≥3
- **Problem:** En yüksek performanslı format sistematik kullanılmıyordu.
- **Kanıt:** Video her sayfada görsel/metni geçti — TDG Global 720 vs 644 izlenme; TDG TR ER %7,64 vs %4,78; yıllık rekortmen tTaaS gönderisi video (Bulgu 6).
- **Karar:** Her ay en az 3 içerik video (Ağustos: V-01 tTaaS, V-02 TR vizyon, V-03 BrowseEmAll). Üretim: Veo + CapCut/Canva overlay. V-02 yalnızca 31 Tem gate'i kaçarsa statik görsele düşer.
- **Durum:** ✅ Onaylandı
- **Etkilenen dosyalar:** `yeni-paylasim-stratejisi.md`, `2026-08-gorsel-uretim-promptlari.md`

### D-015 — Teknik içerik yalnızca ürün sayfalarında, carousel formatında
- **Problem:** Teknik blog özetleri kurumsal sayfalarda sistematik batıyor.
- **Kanıt:** TDG TR: CSS Hyphenation 154, Placeholder 177, E2E Isolation 140 izlenme (sayfa ort. yarısının altı); BrowseEmAll: background-blend-mode 60 (Bulgu 2).
- **Karar:** CSS/test-detayı içerikler kurumsal TDG sayfalarından çekilir; yalnızca ürün/akademi sayfalarında ve 5–7 sayfalık carousel (PDF) formatında yayınlanır.
- **Durum:** ✅ Onaylandı — Ağustos planı bu kurala uygun yazıldı
- **Etkilenen dosyalar:** `yeni-paylasim-stratejisi.md` (Kural 4), tüm gelecek planlar

### D-016 — Ağustos hedef seti revizyonu (D-004'ün yorum hedefini revize eder)
- **Problem:** "≥15 yorum/ay" hedefi savunulabilir değildi: 18 gönderi × gerçekçi izlenme (~9–13 bin) × B2B yorum oranı = 5–13 yorum bandı; ayrıca anket oyları hem oy KPI'ına hem yorum hedefine çift sayılıyordu ve çalışan katılımı bizim kontrolümüzde değil.
- **Kanıt:** İzlenme/yorum oranı matematiği; 12 aylık geçmişte en iyi gönderilerin dahi 0 yorum alması (kitle konuşmaya alışkın değil — ilk ay alışma ayı).
- **Karar:** Yönetime taahhüt edilen birincil hedef: **18/18 paylaşım aksamasız + sayfa başına ortalama izlenme %15–20 artış**. Yorum, "taban oluşturma metriği" olarak izlenir (beklenti bandı 8–15, taahhüt değil); anket oyları (≥30/anket) ve çalışan yorumları ayrı sayılır. Eylül yorum hedefi, Ağustos gerçek verisiyle konur.
- **Sahip:** İçerik sahibi (Anıl Kavak) — 11 Tem 2026
- **Durum:** ✅ Onaylandı ve işlendi (strateji, olcum-os, LGOS uygulaması, yönetim maili metni)
- **İş etkisi:** İlk ay "hedef tutmadı" algı riski sıfırlanır; yönetim önünde savunulabilir, kontrol edilebilir taahhüt.
- **Etkilenen dosyalar:** `yeni-paylasim-stratejisi.md`, `04-performans/olcum-os.md`, LGOS uygulaması

---

## Kayıt Kuralları

1. Yeni karar = yeni D-numarası; mevcut karar asla yerinde değiştirilmez, revizyon yeni kayıtla yapılır ("D-016, D-001'i revize eder" gibi).
2. Her ajan incelemesi, mevcut bir kararı ilgilendiren konuda **tartışma açmak yerine D-ID'ye atıf yapar**; yeniden açma yalnızca yeni kanıtla.
3. Ay sonu döngüsünde Knowledge Manager: durum alanlarını günceller, AÇIK kararları rapora taşır.
