# FAQ

## Proč je ve release dva DMG soubory?

`ClipManager-x.y.z-arm64.dmg` je pro **Apple Silicon** (M1/M2/M3/M4…), `ClipManager-x.y.z-x86_64.dmg` pro **Intel**. Nainstaluj ten podle svého procesoru (Přečti → Přečti → Tento počítač / About This Mac). Obě verze fungují identicky.

## Proč po kliku na položku nic nevloží?

Automatické vkládání simuluje Cmd+V a vyžaduje oprávnění **Přístupnost**. Zkontroluj: Nastavení → Přístupnost → „Otevřít nastavení“ → zaškrtni ClipManager. Po povolení aplikaci restartuj.

## Zkratka ⇧⌘V nefunguje

- Zkontroluj, zda jiná aplikace (např. jiný clipboard manager) ji neobsahuje
- Úprava zkratky zatím není dostupná — bude v další verzi
- Aplikaci musí být ve šperk

## Mohu změnit klávesovou zkratku?

Zatím ne — tlačítko „Změnit…“ v Nastavení → Klávesová zkratka je zatím jen oznámení. Navrhni v [Discussions](https://github.com/jeKral/clipmanager/discussions), jakou zkratku preferuješ.

## Kde se ukládá historie?

Lokálně na tvém počítači. Výchozí limit je 100 položek (Nastavení → Obecné, 1–10 000). Zapnuto „Zachovat historii přes restart“ → historie přežije restart aplikace. Připnuté položky se při „Vymazat historii“ nezmazou.

## Jak aktivovat licenci?

Nastavení → Licence → zadej sériové číslo a **Aktivovat**. Formát: `CLIP-SOLO-RRRRMMDD-XXXXXXXXXXXXXXXXXXXX-xxxxxxxx`. Po aktivaci uvidíš tarif a datum platnosti. Pokud je licenční služba nedostupná, běží aplikace v milostném období.

## Co se posílá na server?

Nic z obsahu schránky. Jen verze, OS, architektura, anonymizované ID instalace a stav licence — a to jen když je telemetrie zapnuta (vypneš v Nastavení → Telemetrie). Detaily: [Soukromí](Soukromi).

## Jak nahlásit chybu?

V aplikaci: pravý klik na ikonu ve šperk → **Hlásit chybu…** (anonymní). Nebo ručně: [GitHub Issues](https://github.com/jeKral/clipmanager/issues) → šablona pro bug.

## Chci přispět / navrhnout funkci

- Kód: klonuj [repozitář](https://github.com/jeKral/clipmanager), `swift build && swift test`, pull request
- Návrhy a dotazy: [Discussions](https://github.com/jeKral/clipmanager/discussions)
