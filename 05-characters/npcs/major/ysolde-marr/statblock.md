---
type: statblock
name: Ysolde Marr
cr: 9
size: Medium
creature_type: Humanoid (Sorcerer)
alignment: Lawful Neutral
canon: homebrew
source: 5e-2024
status: usable
tags: [statblock, npc, first-communion, sorcerer, moonwell-cathedral, cr-9]
sources:
  - SRD 5.2 — stat block formatı ve CR tablosu
  - 08-rules/statblocks/cr-math.md — referans değerler ve doğrulama
  - The First Communion — Confluence Sorcery, Aşama II
updated: 2026-11-29
---

# Ysolde Marr — Statblock

**Yukarı:** [Ysolde Marr](README.md) · [Katedraldeki güçler](../../../../04-charaxis/regions/moonwell-cathedral/02-combat-reference.md) · [Denge kuralları](../../../../08-rules/statblocks/cr-math.md)

> **1495 DR.** Katedralde kullanılacak Aşama II karşılaşması. Daha geniş alanı etkileyen ritüeller için [Confluence Sorcery](../../../../06-campaigns/new-campaign/factions-in-play/the-four-answers/the-first-communion.md#aşama-ii--overlay-1495-kampanya-başı).

### Ysolde Marr

*Medium Humanoid (Sorcerer), Lawful Neutral*

**AC** 17 &nbsp;&nbsp; **Initiative** +2 (12)
**HP** 105 (14d8 + 42)
**Speed** 30 ft.

| | MOD | SAVE | | MOD | SAVE | | MOD | SAVE |
|---|:---:|:---:|---|:---:|:---:|---|:---:|:---:|
| **Str** 8 | −1 | −1 | **Dex** 14 | +2 | +2 | **Con** 16 | +3 | +7 |
| **Int** 15 | +2 | +2 | **Wis** 16 | +3 | +3 | **Cha** 20 | +5 | +9 |

**Skills** Arcana +6, Insight +7, Perception +7, Persuasion +9, Religion +6
**Senses** Darkvision 60 ft.; Passive Perception 17
**Languages** Common, Elvish
**CR** 9 (XP 5,000; PB +4)

#### Traits

***Veil Ward.*** While Marr is wearing no armor, her AC includes her Charisma modifier. She has Advantage on saving throws against spells and other magical effects.

***See Beyond.*** Marr can see into the Border Ethereal and see Invisible creatures and objects within 60 feet of herself.

#### Actions

***Multiattack.*** Marr makes three Planar Strike attacks. She can replace one attack with a use of Half-Phase.

***Planar Strike.*** *Melee or Ranged Attack Roll:* +9, reach 5 ft. or range 90 ft. *Hit:* 16 (2d10 + 5) Force damage plus 4 (1d8) Radiant damage.

***Overlay (1/Day).*** *Wisdom Saving Throw:* DC 17, each creature in a 20-foot-radius Sphere centered on a point Marr can see within 60 feet. *Failure:* 40 (9d8) Force damage. *Success:* Half damage. The Sphere's area is Difficult Terrain until the start of Marr's next turn.

***Half-Phase (1/Day).*** *Charisma Saving Throw:* DC 17, one creature Marr can see within 5 feet. *Failure:* The target shifts into the Border Ethereal until the end of its next turn. While there, it has the Incapacitated condition and its Speed is 0. When the effect ends, it returns to the space it left or the nearest unoccupied space.

#### Bonus Actions

***Ethereal Step (3/Day).*** Marr shifts into the Border Ethereal and moves up to her Speed. During this movement, she can move through creatures and objects, and the movement doesn't provoke Opportunity Attacks. She then returns to the plane she left, occupying the space where she ended the movement or the nearest unoccupied space.

**Habitat:** Arctic (Cyclus Well Cathedral, Charaxis) &nbsp;·&nbsp; **Treasure:** None

## CR Doğrulaması

```text
Hedef: CR 9. Referans AC 16, HP 145, saldırı +8, DC 16, DPR 59.
HP: 14 × (4,5 + 3) = 105. İnisiyatif: Dex +2, skor 12. AC: 10 + 2 + 5 = 17.
+9 saldırı ve DC 17: Cha +5, PB +4. CR 9: 5.000 XP, PB +4.

D-CR: 105 × 1,15 (Magic Resistance) × 1,05 (iki save proficiency) = 126,79.
En yakın HP referansı CR 7 (130). AC 17, referans 15'ten 2 fazla. D-CR 8.

O-CR: tur 1, Overlay 40 × 2 hedef = 80. Tur 2 ve 3, üç Planar Strike = 60 + 60.
Üç tur ortalaması 66,67. En yakın DPR referansı CR 10 (65).
Saldırı +9 ve Overlay DC 17, CR 10 referansıyla aynı. O-CR 10.

Nihai CR = (8 + 10) / 2 = 9.
```

Half-Phase bir saldırı yerine geçer. Ethereal Step hareket sonunda biter. Hasar hesabı Overlay'in iki kişiye yetiştiği açılışı kullanır.

## Taktik

- Önce **Ethereal Step** ile [Y1](../../../../04-charaxis/regions/moonwell-cathedral/01-dungeon.md#y1--communion-kampı) tarafına çekilir ve cemaatine yol açar. Hedefi kuyudan uzaklaşmaktır. Çıkışı tutan birine karşı **Half-Phase** kullanabilir.
- Kaçış yolu kapanırsa menzilli **Planar Strike** ile kuyu çevresindeki taşların gerisinden alan tutar. **Overlay** herkesi etkiler. Marr kendi adamlarının ortasına bırakmaz.
- **Bloodied (52 HP)** olduğunda geri çekilmeye öncelik verir. Ethereal Step tükenirse ve çıkış kapanırsa görüşme teklif eder.
