---
type: meta
title: Saha Tahtası — Dört Cevap'ın Ekipleri
campaign: New Campaign
canon: homebrew
status: usable
tags: [four-answers, field-ops, tracker, factions, new-campaign, dm-tool]
board_date: "Feast of the Moon 1495 DR ⬜ (30 Uktar ile 1 Nightal arası)"
board_day: D+19
updated: 2026-12-16
---

# Saha Tahtası

> *Dört faction kıtanın dört ucunda çalışıyor sanılıyor.*
> *Bu tahta, aynı anda kaç tanesinin aynı sokakta olduğunu gösteriyor.*

**Yukarı:** [Dört Cevap](../README.md) · [Sahnedeki Güçler](../../README.md) ·
[New Campaign](../../../README.md)

---

## Bu klasör ne işe yarar

[Dört Cevap](../README.md) dosyaları **faction'ların ne olduğunu** anlatır.
Bu klasör **şu an ne yaptıklarını** tutar. Aralarındaki fark:

| Faction dosyaları | Saha Tahtası |
|---|---|
| Kimlik, ideoloji, lider, mekanik | **Ekipler.** Kim, kaç kişi, nerede |
| Değişmez | **Her oturumda değişir** |
| Kampanya boyunca sabit | Tarihli. Bugünün tarihi frontmatter'da |

| Dosya | Ne var içinde |
|---|---|
| **README.md** *(buradasın)* | Tahtanın kendisi: ekip listesi, şehir görünümü, mesafe tablosu, güncelleme protokolü |
| [calithra-standoff.md](calithra-standoff.md) | ⭐ **Açılış durumu** — dört faction'ın aynı anda Calithra'da olduğu hafta |
| [first-communion-teams.md](first-communion-teams.md) | FC ekipleri — beş halka, beş iş |
| [iron-concord-teams.md](iron-concord-teams.md) | IC kolları — Sekizinci Kol, Ledger masası, kule keşfi |
| [level-hand-teams.md](level-hand-teams.md) | LH hücreleri — ve **el afişi kodu** |
| [unfettered-wind-teams.md](unfettered-wind-teams.md) | UW hücreleri — ve neden Vane'in satırı boş |

---

## 1. Kod sistemi

Her ekibin sabit bir kodu var. Kod değişmez; **konum değişir.**

| Önek | Faction |
|---|---|
| **FC-** | [The First Communion](../the-first-communion.md) |
| **IC-** | [The Iron Concord](../the-iron-concord.md) |
| **LH-** | [The Level Hand](../the-level-hand.md) |
| **UW-** | [The Unfettered Wind](../the-unfettered-wind.md) |

`-0` her zaman **liderin kendi ekibidir.** Diğer numaralar kuruluş sırasına göre.

### Durum işaretleri

| İşaret | Anlam |
|---|---|
| 🟢 **Yerleşik** | Şehirde, çalışıyor, kaldığı yer belli |
| 🟡 **Yolda** | İki nokta arasında. `→ hedef (kalan gün)` |
| 🔵 **Bekleme** | Yerinde ama iş yapmıyor; bir tetikleyici bekliyor |
| 🔴 **Temas** | Şu anda birine karşı aktif operasyonda |
| ⬜ **Bilinmiyor** | Tahta bu ekibi göremiyor. **Bu bir hata değil, bir bilgi.** |

---

## 2. Ana Tahta — Feast of the Moon 1495 DR (D+19)

> ✅ **DM kanonu (2026-12-16):** Level Hand ve Unfettered Wind hamleleri ile Brann'ın ölümü onaylandı. *Sonraki hamle* sütunu plandır, henüz olmadı. Communion satırları oynanan oturumlardan. **Iron Concord kolları (IC-1 dışında) D+8'de kaldı;** ayrıca ilerletilecek. Tahtanın D+8 hâli [Calithra Kavşağı](calithra-standoff.md)'nda duruyor.

> **Okuma sırası:** önce bu tablo, sonra [şehir görünümü](#3-şehir-görünümü).
> Bir ekibin ayrıntısı için faction dosyasına git.

| Kod | Ekip | Başında | Şu an | Durum | Neyi kovalıyor | Sonraki hamle |
|---|---|---|---|---|---|---|
| **FC-0** | Ağız | [Ysolde Marr](../the-first-communion.md#ysolde-marr) | Charaxis — [Ay Kuyusu Katedrali](../../../../../04-charaxis/regions/moonwell-cathedral/README.md) | 🔵 | **Kök** | Gwyndor'un dönüşünü beklemek. Yeminini aldı |
| **FC-1** | İkinci Dikiş | [Nerath](../../../../../05-characters/npcs/minor/the-first-communion/nerath.md) | [Ay Kuyusu Katedrali](../../../../../04-charaxis/regions/moonwell-cathedral/README.md) | 🟢 | **Dikişte dokuz gün durabilecek biri** | Sıradaki Grafting'i hazırlamak, Marr beklese de |
| **FC-2** | Bağlayanlar | [Thava Vessek](../../../../../05-characters/npcs/minor/the-first-communion/thava-vessek.md) | [Ay Kuyusu Katedrali](../../../../../04-charaxis/regions/moonwell-cathedral/README.md) | 🟢 | Dikişi **kapatmanın** yolu | Marr'a kapatma ritüelini kabul ettirmek ⬜ |
| **FC-3** | Kurtarıcılar | [Mirel Ashvane](../../../../../05-characters/npcs/minor/the-first-communion/mirel-ashvane.md) | [Ay Kuyusu Katedrali](../../../../../04-charaxis/regions/moonwell-cathedral/README.md) | 🟢 | Kırıkbağ'da kalan yedi kişi | Onlar çıkmadan yeni dikiş açılmasın diye diretmek ⬜ |
| **FC-4** | Geçenler | [Ilrien](../../../../../05-characters/npcs/minor/the-first-communion/ilrien.md) | [Ay Kuyusu Katedrali](../../../../../04-charaxis/regions/moonwell-cathedral/README.md) | 🟢 | Corvane ile Thessa'nın **izi** | Don-88 yoluna bakmak ⬜ |
| **FC-5** | Dinleyiciler | [Corvane Sull](../../../../../05-characters/npcs/minor/the-first-communion/corvane-sull.md) ✝ | — | — | — | Öldü *(S07)*. Yerine kimse atanmadı ⬜ |
| **FC-6** | Öte Yaka | [Saelith Thirne](../../../../../05-characters/npcs/minor/the-first-communion/saelith.md) | [Ay Kuyusu Katedrali](../../../../../04-charaxis/regions/moonwell-cathedral/README.md) | 🟢 | Gwyndor'la **hesap** | O geceyi ona sormak *(o gelen Gwyndor değildi)* |
| **IC-0** | Karargâh | [Marshal Stane](../the-iron-concord.md#marshal-vharra-stane) | **the Fortyday** | 🔵 | Doğu kıyısında hukukî dayanak | Kule programını Ravonia doğusuna açmak |
| **IC-1** | Kayıt Masası | [Aleth Brann](../../../../../05-characters/npcs/minor/the-iron-concord/aleth-brann.md) ✝ | **Calithra — Standing Stone düzlüğü** | 🟢 | Calithra'dan **çıkan** herkesin adı | Yeni memur, kapalı şehir, limanda kayıt |
| **IC-2** | Sekizinci Kol | [Rhoswen Marek](../../../../../05-characters/npcs/minor/the-iron-concord/rhoswen-marek.md) · [Gruvv Ashani](../../../../../05-characters/npcs/minor/the-iron-concord/gruvv-ashani.md) | **Kırıkbağ kordonu** | 🔴 | Ritüeli yapanların **isimleri** | Kordonu daraltmak; ilk tutuklama |
| **IC-3** | Kule Keşfi | [Torvi Sedd](../../../../../05-characters/npcs/minor/the-iron-concord/torvi-sedd.md) | Northcurrent | 🟡 → Calithra (3 gün) | Kuleye **yer** ve **besleme hattı** | Kırıkbağ'ı ölçmek |
| **IC-4** | Warden | [Vashka Durn](../../../../../05-characters/npcs/minor/the-iron-concord/vashka-durn.md) | the Fortyday | 🔵 | *(henüz çağrılmadı)* | "Ölüler konuşuyor" haberi ulaşırsa yola çıkar |
| **LH-0** | the Hand | [Halden Rooke](../../../../../05-characters/npcs/major/halden-rooke/README.md) | **Sparkhold — Cold Ward** | 🔵 | Gücünü kimden aldığını bilmeyen **ölü bir paladin** | Gwyndor'a haber yollamak |
| **LH-1** | the Voice | [Nyrra Delsaeth](../../../../../05-characters/npcs/minor/the-level-hand/nyrra-delsaeth.md) | Sparkhold | 🟢 | **Ravonia'da bir meydan** | Mitingi Midwinter'a, başkente ilan etmek |
| **LH-2** | Dokuzuncu Eldiven | [Selvarr Dhune](../../../../../05-characters/npcs/minor/the-level-hand/selvarr-dhune.md) | **Calithra limanı** | 🔴 | **Kayıp sandık** | İrsaliyenin izini Ravonia'ya sürmek |
| **LH-3** | Kâğıt Kolu | [Tem "Kâğıt" Ossary](../../../../../05-characters/npcs/minor/the-level-hand/tem-ossary.md) | Lirion | 🟡 → Ravonia | Aurelium'da boş bir **duvar** | Akademinin karşısına ilk eli asmak |
| **LH-4** | Ölçüm Kurulu | [Perra Voight](../../../../../05-characters/npcs/minor/the-level-hand/perra-voight.md) | Sparkhold | 🔴 | Kayıp yükün gittiği **kule** | Rooke'un sessizliğinin sebebini sormak |
| **UW-0** | — | **Vane** | ⬜ | ⬜ | ⬜ | ⬜ |
| **UW-1** | Lirion hücresi | [Kesh Duva](../../../../../05-characters/npcs/minor/the-unfettered-wind/kesh-duva.md) | Lirion | 🔵 | Üçüncü hücre liderinin **cevabı** | *"Brann'ı öldürdük, kimi kurtardık?"* diye sormak |
| **UW-2** | İlan ve Kurşun | [Serane Ardo](../../../../../05-characters/npcs/minor/the-unfettered-wind/serane-ardo.md) · [Corr](../../../../../05-characters/npcs/minor/the-unfettered-wind/corr.md) | Yolda | 🟡 → Ravonia | Kralı **kimin gördüğünü** belirleyen adamın adı | Üç Yüz Basamak'ın dibine bir çivi. Kâğıtsız |
| **UW-3** | Gedik | [Ashka](../../../../../05-characters/npcs/minor/the-unfettered-wind/ashka.md) · [Emrys Tal](../../../../../05-characters/npcs/minor/the-unfettered-wind/emrys-tal.md) | Surfwale | 🟡 → Ravonia *(yalnız Emrys)* | İrsaliyedeki **tahsisat numarasının** sahibi | Numarayı bir mühürcüye okutmak |

> **[DM ONLY]** **UW-0 satırı asla doldurulmuyor** ve bu kasıtlı. Vane'in konumu
> tahtada tutulmaz; **sahnede ilan edilir.** Parti bir masada oturur, tavan
> kirişinden bir ses gelir ve o an Vane oradadır. Bir hücre lideri bile onun
> nerede olduğunu bilmez.
>
> Kural: Vane sadece **birinin adı duvara çivilendikten sonra** ve sadece
> **o adamın öldüğü sahnede** görünebilir. Başka hiçbir yerde.

### Aynı anda kaç faction Calithra'da?

D+8'de **dördü de** vardı ve dördü de bunu bilmiyordu. D+19'da yalnız Concord ve Selvarr kaldı.

→ [calithra-standoff.md](calithra-standoff.md)

---

## 3. Şehir Görünümü

Aynı veri, şehirden bakınca. **Masada asıl kullanılan tablo bu:** parti nereye
giderse o satırı oku.

| Şehir / Yer | Kim var | Ne oluyor |
|---|---|---|
| **[Calithra](../../../../../03-ager/continents/ravonia/regions/calithra/README.md)** | IC-1 *(yeni memur)* · LH-2 · *(LH afişleri)* | Brann öldü, Concord şehri *güvenlik için* kapattı. Selvarr limanda sandığını arıyor |
| **Kırıkbağ** *(Calithra'nın 1 gün kuzeyi)* | IC-2 | Kordon duruyor. Ritüelistler Charaxis'te, **yedi kişi hâlâ içeride** |
| **[Ay Kuyusu Katedrali](../../../../../04-charaxis/regions/moonwell-cathedral/README.md)** | FC-0 · FC-1 · FC-2 · FC-3 · FC-4 · FC-6 | Communion'ın neredeyse tamamı tek çatı altında. Galeride phase spider'lar **örgütleniyor** → [S08](../../../sessions/session-08-kisas.md#oynandı) |
| **[Ravonia](../../../../../03-ager/continents/ravonia/cities/ravonia/README.md)** | *Yolda:* LH-3 · UW-2 · Emrys | Sıradaki kavşak → [Ravonia Yolu](../../../arcs/ravonia-yolu.md) |
| **[Northcurrent](../../../../../03-ager/continents/ravonia/sites/northcurrent.md)** | IC-3 *(D+8 kaydı)* | D+8'de dört ekip aynı hafta buradaydı. Öbür üçü gitti |
| **[Surfwale](../../../../../03-ager/continents/karsovia/sites/surfwale.md)** | UW-3 | Konvoy soyuldu, kule parçaları denizde. Sandık Ashka'da |
| **the Fortyday** | IC-0 · IC-4 | Stane'in masası. Modron modeli her sabah kuruluyor |
| **[Sparkhold](../../../05-world-seeds.md#5-sparkhold--hextech-şehri)** | LH-0 · LH-1 · LH-4 | Yarım şehir yük vermiyor. Perra'nın hesabı her duvarda, Rooke susuyor |
| **[Lirion](../../../05-world-seeds.md#3-lirion--aşıklar-yarığının-bard-şehri)** | UW-1 · LH-3 *(çıkıyor)* | Aynı duvarlarda gri eller ve yatay çizgiler üst üste |
| **Kapı R-2** *(Wheatrest doğusu)* | — | Marr geçti. Sabitleme çözük, kapının başında kimse yok |
| **[Silvaerûn](../../../../../03-ager/continents/ravonia/regions/silvaerun/README.md)** | — | Kimse yok. **Ve bu bir bilgi:** Communion doğduğu şehri terk etti |
| **[Hammerfall](../../../../../03-ager/continents/ravonia/regions/hammerfall/README.md)** | — | IC-3'ün sipariş verdiği yer; ekip yok, **sevkiyat var** |

> **[HOOK]** **Northcurrent satırı kampanyanın bedava hediyesi.** Dört faction'ın
> dört ayrı ekibi aynı kalede, aynı hafta. Parti orada bir gece geçirirse dört
> ayrı sahne, dört ayrı ton — ve hiçbiri diğerine bakmıyor.
> [Reveal Kademesi 1](../README.md#revealin-üç-kademesi)'in en ucuz kanıtı.

---

## 4. Mesafe Tablosu

Kara yolu, yürüyerek, günde 24 mil. Atlıysa ×⅔, gemiyle kıyı boyunca ×½.

> **[AÇIK SORU]** Harita bu mesafeleri henüz doğrulamıyor —
> [Calithra'nın konumu](../../../../../03-ager/continents/ravonia/regions/calithra/README.md)
> ve [Lirion'un yakası](../../../05-world-seeds.md#3-lirion--aşıklar-yarığının-bard-şehri)
> hâlâ açık. Aşağısı **çalışan varsayım**; harita netleşince düzeltilir.

| | Calithra | Northcurrent | R-2 | Fortyday | Surfwale | Sparkhold | Lirion |
|---|---|---|---|---|---|---|---|
| **Calithra** | — | 2 | 11 | 9 | 4 *(gemi)* | 13 | 3 |
| **Northcurrent** | 2 | — | 9 | 8 | 2 *(gemi)* | 11 | 1 |
| **R-2** *(Wheatrest d.)* | 11 | 9 | — | 6 | 11 | 20 | 10 |
| **the Fortyday** | 9 | 8 | 6 | — | 10 | 19 | 9 |
| **Surfwale** | 4 | 2 | 11 | 10 | — | 7 | 3 |
| **Sparkhold** | 13 | 11 | 20 | 19 | 7 | — | 12 |
| **Lirion** | 3 | 1 | 10 | 9 | 3 | 12 | — |

> **Portal kısayolu yok.** [Charaxis Kapıları](../../../../../03-ager/planar-sites/portal-network.md)
> sadece Charaxis'e çıkar ve zaten kararsız. **Bu tahta yürüyerek işliyor** —
> [Kapılar Bozuluyor saatinin](../../../06-clocks.md) asıl bedeli bu.

---

## 5. Güncelleme Protokolü

Her oturumdan sonra, sırayla:

1. **Tarihi ilerlet.** Frontmatter'daki `board_date` ve `board_day` güncellenir.
2. **Yoldakileri yürüt.** 🟡 satırlarda kalan gün düşülür; sıfırlanınca ekip
   hedef şehre yerleşir ve durum 🟢 olur.
3. **Tetikleyicileri kontrol et.** Her ekip dosyasında **"Ne olursa hareket eder"**
   bloğu var. Parti bir tetikleyiciye dokunduysa ekip hamlesini yapar.
4. **Hamleyi yaz.** Aşağıdaki [Hareket Defteri](#6-hareket-defteri)'ne satır.
5. **Saati çevir.** Hamle [Dört Cevap saatinin](../../../06-clocks.md#-6-dört-cevap)
   bir dilimine denk geliyorsa dilimi doldur.
6. **Dünyaya yansıt.** Bir ekip bir yerleşimi kalıcı olarak değiştirdiyse
   ilgili yer dosyası güncellenir (CLAUDE.md §5, adım 3 — **atlanmaz**).

### Parti hiçbir şey yapmazsa

Ekipler yine hareket eder. **Bu tahtanın varlık sebebi bu.**
Her oturum arası her ekip **en az bir** hamle yapar; hamle partiye görünmese
bile deftere yazılır. İki oturum sonra parti aynı şehre döndüğünde şehir
değişmiş olmalıdır.

### Yeni ekip açarken

| Alan | Zorunlu mu | Not |
|---|---|---|
| Kod | ✅ | Faction öneki + boştaki en küçük numara |
| Başında | ✅ | **Var olan bir NPC.** Yeni isim uyduruluyorsa önce `Skill(statblock)` |
| Kadro | ✅ | Kaç kişi, ne. Adsız personel için resmî statblock adı yeter *(Guard, Scout, Warrior Veteran)* |
| Şu an | ✅ | Tek bir yer. "Bölgede" yazılmaz |
| Neden orada | ✅ | Bir cümle |
| Neyi kovalıyor | ✅ | **Somut bir nesne, isim ya da kişi.** Soyut hedef yazılmaz |
| Sonraki hamle | ✅ | Parti müdahale etmezse ne olur |
| Ne olursa hareket eder | ✅ | Tetikleyici listesi |
| Partinin gördüğü iz | ✅ | Ekip görünmeden önce masada ne fark edilir |

> **Kural:** *"Neyi kovalıyor"* alanı asla ideoloji olamaz. Level Hand
> "eşitliği" kovalamaz — **bir sandığı** kovalar. İdeoloji faction dosyasında,
> sandık burada.

---

## 6. Hareket Defteri

En yeni üstte. Bir satır = bir ekibin bir hamlesi.

| Gün | Kod | Hamle |
|---|---|---|
| **D+19** | UW-2 | Serane Ravonia yoluna çıktı; Corr üç gün geride |
| D+18 | UW-3 | Emrys irsaliyeyle Ravonia'ya ayrıldı. Ashka Surfwale'de kaldı |
| D+17 | LH-3 | Tem Lirion'dan çıktı; duvarda eller ve çizgiler üst üste kaldı |
| D+16 | LH-2 | Selvarr *Aşağıdaki Ciddi Yer*'in arka kapısına gitti. **Sandık gelmemişti** |
| D+14 | IC-1 | Concord Calithra'yı kapattı; kayıt artık gönüllü değil. Masada yeni bir memur |
| D+14 | LH-1 | Grev başladı: yarım Sparkhold yük vermiyor |
| **D+13** | UW-2 | ⭐ **Aleth Brann öldü.** Ona gitme şansı verilmişti |
| D+12 | UW-3 | Konvoya girildi, kule parçaları denize döküldü, **Selvarr'ın sandığı** da alındı |
| D+11 | LH-4 | Perra hesabı **Rooke'a sormadan** astı |
| D+11 | UW-1 | Kesh üç hücre lideriyle konuştu: iki *evet,* bir sessizlik |
| D+10 | UW-2 | Brann'ın adı Üçüncü Basamak çeşmesinde. *"Üç gün."* |
| **D+8** | — | ★ **Kampanya başlıyor.** Tahtanın açılış hâli yukarıda |
| D+7 | IC-1 | Standing Stone düzlüğünde kayıt masası açıldı |
| D+6 | FC-2 | İkinci deneme; **iki ölü.** Thava ritüeli durdurmayı istedi, Nerath reddetti |
| D+5 | IC-2 | Sekizinci Kol Kırıkbağ'a girdi, kordon kuruldu |
| D+4 | FC-3 | Mirel Calithra'ya vardı; ilk çıkarma *(üç kişi)* |
| D+3 | FC-4 | Ilrien haberi aldı ve **yola çıkmadı** |
| D+2 | — | Kırıkbağ'ın üstündeki gökyüzü Calithra'dan görülmeye başladı |
| D+1 | FC-2 | İlk deneme; bir ölü |
| **D+0** | FC-1 | ⭐ **İkinci Dikiş açıldı** — 12 Uktar 1495 DR |
| D−18 | LH-3 | Tem Calithra'dan ayrıldı; **afişler kaldı** |
| D−21 | LH-3 | Kâğıt Kolu Calithra'ya girdi |

---

## Bağlantılar

| Nereye | Ne |
|---|---|
| [Dört Cevap](../README.md) | Faction'ların kendisi, ilişki matrisi, The Unweave |
| [06-clocks.md](../../../06-clocks.md) | Bu tahta 6. saati besler |
| [03-timeline.md](../../../03-timeline.md) | Oturum sonrası buraya da satır |
| [02-cast.md](../../../02-cast.md) | Kadro listesi |
| [The Loomless Chamber](../the-loomless-chamber.md) | Dört liderin buluştuğu yer — **tahtada görünmez** |
