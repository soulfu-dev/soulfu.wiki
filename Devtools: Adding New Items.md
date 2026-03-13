# Adding New Items

*Notes by Aaron Bishop (Dunlar)*

## Item Slot Ranges

| Range | Type |
|-------|------|
| 0 | ITEM_NONE |
| 1–63 | General items (potions, spell books, Talk, Jump, Shield, etc.) |
| 64–127 | Armor items |
| 128–255 | Weapon items |

## Armor (slots 64–127)

Low 2 bits = magic type: No Magic, +1 Fire, +1 Ice, +1 Volt (count by 4s).

| Item | DEdge | DBash | Magic Types |
|------|-------|-------|-------------|
| Shield | 1 | 1 | 1 Volt |
| Mirror Shield | 2 | 2 | 1 Many (double enchant bonus) |
| Leather Hood | 1 | 0 | 1 Many (double enchant bonus) |
| Chain Helm | 2 | 0 | 1 Volt |
| Light Helm | 3 | 1 | 1 Volt |
| Heavy Helm | 3 | 2 | 2 Volt |
| Ancient Helm | 3 | 2 | 1 Many (double enchant bonus) |
| Leather Cuirass | 1 | 0 | 1 Many (double enchant bonus) |
| Chain Shirt | 2 | 0 | 1 Volt |
| Light Platemail | 3 | 1 | 1 Volt |
| Heavy Platemail | 3 | 2 | 2 Volt |
| Ancient Armor | 3 | 2 | 1 Many (double enchant bonus) |
| Leather Pants | 1 | 0 | 1 Many (double enchant bonus) |
| Chain Lowers | 2 | 0 | 1 Volt |
| Light Leggings | 3 | 1 | 1 Volt |
| Heavy Leggings | 3 | 2 | 2 Volt |
| Ancient Leggings | 3 | 2 | 1 Many (double enchant bonus) |

## Weapons (slots 128–255)

Low 3 bits = magic type: No Magic, +Fire, +Ice, +Volt, +Poison, +Petrify, +Holy, +Unholy (count by 8s).

| Item | DEdge | DBash | DWound | Notes |
|------|-------|-------|--------|-------|
| Dagger | 0–2 | 0 | 1 | quick thrust |
| Short Sword | 1–3 | 0 | 1 | quick thrust |
| Sword | 1–4 | 0 | 1 | chop |
| Great Sword | 1–5 | 0 | 1 | REGISTER, chop |
| Obsidian Blade | 1–6 | 0 | 1 | REGISTER, chop |
| Dragon Sword | 1–7 | 0 | 1 | REGISTER, chop |
| Hammer | 0 | 0–2 | 1 | |
| Pick | 1–1 | 0 | 1–3 | |
| Hatchet | 2–2 | 0 | 1–3 | |
| Mace | 0 | 3–6 | 1 | |
| Broad Axe | 4–5 | 0 | 1–3 | REGISTER |
| War Hammer | 0 | 5–8 | 1 | REGISTER |
| Bow | 1–3 | 0 | 1 | |
| Long Bow | 2–4 | 0 | 1 | |
| Gonne | 2–4 | 0 | 1–3 | |
| Gronnade | 0 | 0 | 3 | REGISTER, +3–5 fire damage |

### Standard Enchantment Modifiers

| Enchant | Effect |
|---------|--------|
| Fire | +2, → Fire |
| Ice | +2, → Ice |
| Volt | +1, → Volt |
| Stone | + Petrify |
| Poison | + Poison |
| Holy | +1 Wound, increases Faith |
| Unholy | + Drain, decreases Faith (or hits if depleted) |

## Equipment Stat Requirements

| Equipment | Str | Dex | Int |
|-----------|-----|-----|-----|
| Leather (Helm/Armor/Legs) | 0 | 0 | 0 |
| Chain (Helm/Armor/Legs) | 15 | 0 | 0 |
| Light (Helm/Armor/Legs) | 20 | 0 | 0 |
| Heavy (Helm/Armor/Legs) | 25 | 0 | 0 |
| Ancient (Helm/Armor/Legs) | 30 | 0 | 0 |
| Dagger | 0 | 0 | 0 |
| Short Sword | 0 | 10 | 0 |
| Sword | 0 | 15 | 0 |
| Obsidian Blade | 0 | 20 | 0 |
| Great Sword | 0 | 25 | 0 |
| Dragon Sword | 0 | 30 | 0 |
| Hammer | 0 | 0 | 0 |
| Mattock | 10 | 0 | 0 |
| Mace | 15 | 0 | 0 |
| Hatchet | 20 | 0 | 0 |
| Morning Star | 25 | 0 | 0 |
| Broad Axe | 30 | 0 | 0 |
| Shield | 20 | 0 | 0 |
| Unseeing / Shock / Burn / Freeze | 0 | 0 | 10 |
| Unlock / Storm Brand / Flame Brand / Ice Brand | 0 | 0 | 15 |
| Magic Jump / Poison Cloud / Lightning Bolt / Missile | 0 | 0 | 20 |
| Teleport / Petrify / Null Magic / Minor Summons | 0 | 0 | 25 |
| The Unseen / Fireball / Iceball / Levitate | 0 | 0 | 30 |
| Toxic Rain / Drain Mana / Charm / Major Summons | 0 | 0 | 35 |

## Item File List

| Filename | Item Name | Notes |
|----------|-----------|-------|
| IDAGGER | Dagger | |
| ISSWORD | Short Sword | |
| ISWORD | Sword | |
| IOSWORD | Obsidian Blade | |
| IGSWORD | Great Sword | |
| IDSWORD | Dragon Sword | |
| IHAMMER | Hammer | |
| IMACE | Mace | |
| IMSTAR | Morning Star | |
| IPICK | Mattock | |
| IHATCHT | Hatchet | |
| IBAXE | Broad Axe | |
| IHELMA-E | Helm types | |
| IBODYA-E | Body armor types | |
| ILEGSA-E | Leg armor types | |
| IORB | Spell Orb | 24 variants, spell type done with overlay |
| ISHIELD | Shield | |
| IGONNE | Shotgonne | |
| IBOW | Reflex Bow | |
| IQUIVER | Quiver of Arrows | 10 versions, needs both action slots for bow |
| IELVEN | Elven Arrows | 10 versions, needs both action slots for bow |
| IAMMO | Box of Ammo | 10 versions, needs both action slots for gonne |
| IHEAMMO | High Explosive Ammo | 10 versions |
| IHEAL | Healing Potion | mix with Kiss → super healing potion |
| IMANA | Mana Potion | mix with Kiss → super mana potion |
| ISHEAL | Super Healing Potion | |
| ISMANA | Super Mana Potion | |
| IFOOD | Food Ration | |
| IMEAT | Monster Meat | 4 variants (Preserved/Fresh/Good/Edible), same image |
| IRMEAT | Rotten Monster Meat | |
| IPORC | Porc Meat | 4 variants, same image |
| IRPORC | Rotten Monster Porc | |
| ISALT | Preserve | |
| IJUMP | Jump | |
| ITALK | Talk | |
| IKISS | Kiss | |
