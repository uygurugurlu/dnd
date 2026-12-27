---
type: creature
name: False Harbor
also_known_as: [Sahte Liman, Aç İskele]
cr: 10
size: Gargantuan
creature_type: Monstrosity
alignment: Unaligned
habitat: Coastal, Underwater (Güney Takımadası suları)
treasure: Any
origin: Ager'e özgü derin deniz avcısı; yemi bir balıkçı limanına benzeyen dev bir fener balığı
canon: homebrew
status: usable
tags: [creature, monstrosity, sea, ambush, lure, south-archipelago, cotbc, statblock]
sources:
  - "SRD 5.2 (CC-BY-4.0) — stat block formatı s. 251–254: https://media.dndbeyond.com/compendium-images/srd/5.2/SRD_CC_v5.2.pdf"
  - "CR hesabı: 08-rules/statblocks/cr-math.md"
updated: 2026-12-27
---

# False Harbor — *Sahte Liman*

> *Gece, tam da gerektiği anda beliren bir liman. Işıkları yanıyor, iskelesi sağlam, el sallayanlar var. Hepsi yem.*

**Nerede:** [Güney Takımadası](../../03-ager/continents/south-archipelago/README.md) suları ·
**Oyunda:** 🔒 [Deniz Yaratıkları, 1493](../../06-campaigns/chains-of-the-burning-compact/encounters/sea-creatures-1493.md#8--sahte-liman)

## Görünüş

- Suyun üstünde: dört beş ev, bir iskele, on kadar sarı fener, kıyıda el sallayan insanlar. Hepsi canlının sırtından çıkan **et uzantıları.**
- Suyun altında: ~90 ft'lik kör, solgun bir fener balığı. Ağzı iskelenin tam altında açılır.
- Koku: taze ekmek. Yaklaştıkça altından çürük balık gelir.
- **Akılda kalıcı detay:** El sallayanların hepsi **aynı anda** sallıyor.

## Habitat

- **Resmî etiket:** Coastal, Underwater.
- **Ager'de nerede:** Güney Takımadası'nda, adalar arası derin kanallar. Bilinen limanlara sokulmaz.
- **Yoğunluk:** Çok seyrek. Birinin avlandığı suda ikincisi olmaz.

## Origin

Ager'e özgü. Nereden geldiği bilinmez. Gemi yutan her birey, yuttuğu geminin son uğradığı limanı **taklit etmeyi öğrenir.**

## Alignment gerekçesi

**Unaligned.** Kurnaz görünür, ama planı yoktur: işe yarayan yemi tekrar kurar.

## Davranış ve ekoloji

- **Avlanma:** Gece ve siste yüzeye çıkar, ışıkları yakar, bekler. Günlerce kıpırdamaz.
- **Beslenme:** Ayda bir tekne yeter. Tahtayı ve demiri kusar.
- **Doğal düşmanı:** [Filosırt](fleetback.md). Kabuk ararken limanı ezer geçer.
- **Yaşam döngüsü:** Gençleri tek bir fener ışığı taşır; denizciler onu şamandıra sanır.

## Kültürel yeri

- Takımadada bilmediğin limana gece girilmez. Önce **çan çalınır:** gerçek limanda biri cevap verir.
- [Anchorrest](../../03-ager/continents/south-archipelago/anchorrest.md) denizcileri kayıp gemi için *"iyi bir liman bulmuş"* der.

## Lore kontrolleri

| DC | Beceri | Bilgi |
|---|---|---|
| 10 | History / Survival | Haritada burada liman yok |
| 15 | Perception | El sallayanlar aynı anda sallıyor. İskelenin altında dalga kırılmıyor |
| 15 | Nature | Işıklar canlı. Söndürülürse yem işe yaramaz |
| 20 | Nature | İçine düşen ölmez hemen. Midesinden yeterince canını yakarsan kusar |

---

## Statblock

### False Harbor

*Gargantuan Monstrosity, Unaligned*

**AC** 15 &nbsp;&nbsp;&nbsp; **Initiative** +3 (13)
**HP** 165 (10d20 + 60)
**Speed** 10 ft., Swim 40 ft.

| | MOD | SAVE | | MOD | SAVE | | MOD | SAVE |
|---|:---:|:---:|---|:---:|:---:|---|:---:|:---:|
| **Str** 22 | +6 | +6 | **Dex** 8 | −1 | −1 | **Con** 22 | +6 | +6 |
| **Int** 5 | −3 | −3 | **Wis** 14 | +2 | +6 | **Cha** 16 | +3 | +3 |

**Skills** Perception +6, Stealth +7
**Senses** Blindsight 60 ft., Darkvision 120 ft.; Passive Perception 16
**Languages** —
**CR** 10 (XP 5,900; PB +4)

#### Traits

***Amphibious.*** The harbor can breathe air and water.

***False Appearance.*** While the harbor is motionless at the surface in Dim Light or Darkness, a creature more than 30 feet away must succeed on a DC 17 Intelligence (Investigation) or Wisdom (Perception) check to discern that it isn't a small fishing harbor.

***Harbor Lights.*** The harbor sheds Bright Light in a 60-foot radius and Dim Light for an additional 60 feet. It has ten lanterns, each with AC 15 and HP 10. While all of them are destroyed, it sheds no light and can't use Beckon.

#### Actions

***Multiattack.*** The harbor makes one Bite attack and two Pier Tendril attacks.

***Bite.*** *Melee Attack Roll:* +10, reach 10 ft. *Hit:* 22 (3d10 + 6) Piercing damage. If the target is a Large or smaller creature, it has the Grappled condition (escape DC 18). While Grappled, the target has the Restrained condition, and the harbor can't Bite another target.

***Pier Tendril.*** *Melee Attack Roll:* +10, reach 40 ft. *Hit:* 15 (2d8 + 6) Bludgeoning damage, and if the target is a Large or smaller creature, the harbor can pull it up to 20 feet straight toward itself. If the target is a vehicle, it is moored: its Speed is 0 until the tendril (AC 15, HP 20, Immunity to Poison and Psychic damage) is destroyed.

#### Bonus Actions

***Beckon (Recharge 5–6).*** *Wisdom Saving Throw:* DC 15, each creature within 120 feet that can see the harbor's lights. *Failure:* The target has the Charmed condition until the end of its next turn. On its turn, the Charmed target moves toward the harbor by the safest available route.

***Swallow.*** The harbor swallows one Large or smaller creature it has Grappled with its Bite. The Grappled condition ends, and the target has the Blinded and Restrained conditions, has Total Cover against effects outside the harbor, and takes 14 (4d6) Acid damage at the start of each of the harbor's turns. The harbor can have up to four creatures swallowed at a time.

If the harbor takes 25 damage or more on a single turn from creatures inside it, it regurgitates all swallowed creatures at the end of that turn, each of which falls in a space within 10 feet of the harbor and has the Prone condition. If the harbor dies, a swallowed creature no longer has the Restrained condition and can escape from the corpse using 15 feet of movement, exiting Prone.

**Habitat:** Coastal, Underwater &nbsp;·&nbsp; **Treasure:** Any

---

## CR Doğrulaması

```
Hedef: CR 10   (benchmark: AC 17 · HP 155 · attack +9 · DC 17 · DPR 65)

D-CR: HP 165, çarpan yok → tablo CR 11 (165)
      AC 15 vs beklenen 17 → −2 → −1 CR                                   = D-CR 10
O-CR: Tur 1: Bite 22 + 2 × Tendril 15 = 52
      Tur 2: 52 + Swallow'daki hedefe 14 = 66
      Tur 3: 66
      (52 + 66 + 66) / 3 = 61 → tablo CR 9 (59)
      Attack +10 vs beklenen +8 → +2 → +1 CR                              = O-CR 10
CR  = (10 + 10) / 2 = 10   ✅
```

## Taktik

| Tur | Ne yapar |
|---|---|
| **Önce** | Kıpırdamaz. Gemi 60 ft'e girene ya da ışığa vurulana kadar yem |
| **1** | Beckon, sonra bir Tendril gemiyi bağlar |
| **2+** | En yakındakini ısırır, bonus action ile yutar |
| **Bloodied** | Ağzında biri varsa dalar ve kaçar. Yoksa ışıkları söndürüp batar |

**Zayıf yanları:** On fener · gemiyi tutan tendril kopunca av kaçar · içeriden vurulmak.

## Ganimet

| Parça | Ne işe yarar | Değer |
|---|---|---|
| Fener bezi (10) | Bir hafta soğuk, sarı ışık verir; alev değildir | tanesi 25 gp |
| Midesindeki sandıklar | Yuttuğu teknelerin yükü | 600 gp |

## Nerede karşılaşılır

[Güney Takımadası](../../03-ager/continents/south-archipelago/README.md) açıkları, *Chains of the Burning Compact*, seviye 8.

## Sırlar / Kancalar

> **[DM ONLY]** Taklit ettiği liman, yuttuğu son geminin son uğradığı limandır. Yemi dikkatle inceleyen, kayıp bir geminin **nereden** geldiğini öğrenir.

> **[HOOK]** El sallayanlardan birinin yüzü, partinin tanıdığı birine ait.
