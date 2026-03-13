# Virtues

*Notes by Aaron Bishop (Dunlar)*

## Compassion

| Change | Trigger |
|--------|---------|
| +5 | Give Tripe to an enemy monster (`PDROP.Event`) |
| +5 | Give Tripe to a friendly pet (`PDROP.Event`, `ITRIPE.Something`) |
| +5 | Give Super Healing Potion to a friendly pet (`ISHEAL.Effect`) |
| +5 | Give Healing Potion to a friendly pet (`IHEAL.Effect`) |
| +2 | Give a kiss to another player — Healer only (`PHEART.Event`) |
| + | Give food to beggars |
| + | Complete certain quests (deliver love letters, return Annigal doll, lead child out of dungeon) |

**Badge effect:** Unable to get new helpers (`GENERIC.MaxHelpers()`)

---

## Dilligence

| Change | Trigger |
|--------|---------|
| +1 | Each room revealed on Automap (`MAPGEN.SetCurrentRoom`) |
| +1 | Breaking crates, barrels, chests, statues |
| +2 | Opening a chest (`CCHEST.SRC`) |
| +? | Casting Mapping (scales with rooms revealed) (`IMAPPING.RevealEffect`) |
| -1 | Entering a previously explored room while below 100 Dilligence |
| -1 | Each breakable left in a room on exit (`CDOOR.SRC`) |

**Badge effect:** Only half experience gains (`EXPERI.C`)

---

## Honor

| Change | Trigger |
|--------|---------|
| +1 | Knocking an enemy down (`STANDARD.DamageAction`) |
| -5 | Hitting an enemy in the back (`PATTACK.Event`) |
| -10 | Hitting an enemy who is knocked out (`STANDARD.DamageAction`) |
| -10 | Backstabbing an enemy with a dagger (`PATTACK.Event`) |

**Badge effect:** Unable to hit enemies on the ground or backstab (`PATTACK.Event`)

---

## Faith

| Change | Trigger |
|--------|---------|
| +5 | Praying while hungry/fasting (flashing red) |
| +1 | Praying while not hungry |
| -1 | Every 34 seconds while wielding an unholy weapon (`STANDARD.WeaponRefresh`) |
| -10 | Eating Meat (`IMEAT.Effect`) |
| -25 | Eating Porc (`IPORC.Effect`) |
| -25 | Casting Animate Dead (`IANIMATE.Effect`) |

**Badge effects:**
- Unholy weapons drain food even faster (`STANDARD.WeaponRefresh`)
- Unable to eat Porc (`IPORC.Event`)
- Unable to eat Meat (`IMEAT.Event`)
- Unable to cast Animate Dead (`IANIMATE.Effect`)

---

## Courage

| Change | Trigger |
|--------|---------|
| +? | Killing an enemy while hurt and not carrying a Wunnup's Cup (`STANDARD.GiveExperience`) |
| -20 | Drinking a Healing Potion (`IHEAL.Effect`) |
| -20 | Drinking a Super Healing Potion (`ISHEAL.Effect`) |
| -100 | Using a Wunnup's Cup (`WSTATUS.Refresh`) |

**Badge effects:**
- Unable to use Wunnup's Cup
- Unable to use Healing Potions (`IHEAL.Effect`)
- Unable to use Super Healing Potions (`ISHEAL.Effect`)

---

## Stat Effects

| Stat | Effects |
|------|---------|
| Strength | Damage bonus, allows use of better weapons and armor, longer bow range |
| Dexterity | Quicker movement, better jumping, less attack delay, allows better weapons, easier ranged aiming, faster animations, higher critical hit chance |
| Intelligence | Experience bonus, allows better spell orbs, used for G'nome tinkering, increases maximum number of helpers |
