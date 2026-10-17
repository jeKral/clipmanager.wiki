# Nastavení

Otevřeš: **pravý klik na ikonu ve šperk → Nastavení** (nebo ikona kola v panelu).

## Licence

- Stav licence: **Platná licence** (zelená) / **Milostné období** (oranžová) / **Licence blokována** (červená)
- Pokud je licence aktivní: zobrazuje se **tarif** (SOLO / TEAM) a **platnost do**
- Aktivace: zadej sériové číslo ve formátu `CLIP-SOLO-RRRRMMDD-XXXXXXXXXXXXXXXXXXXX-xxxxxxxx` a stiskni **Aktivovat**
- **ID instalace** — jedinečné ID tvého zařízení (slouží při podpoře a aktivaci); tlačítko **Kopírovat** ho zkopíruje

## Obecné

| Volba | Default | Popis |
|---|---|---|
| Spustit při přihlášení | vypnuto | Registrová ClipManager do startovacích položek (macOS 13+, `SMAppService`) |
| Automaticky vložit (Cmd+V) po výběru | zapnuto | Klik na položku vloží obsah do aktivní aplikace; jinak se položka jen vloží do schránky |
| Limit historie | 100 položek | 1–10 000; starší položky se ořezávají |

## Klávesová zkratka

- Zobrazuje aktuální zkratku (default **⇧⌘V**).
- Tlačítko „Změnit…“ — úprava zkratky bude dostupná v další verzi.

## Ukládání

| Volba | Default | Popis |
|---|---|---|
| Zachovat historii přes restart | zapnuto | Pokud vypnuto, historie žije jen do restartu aplikace |
| Uloženo položek | — | Aktuální počet položek |
| Vymazat historii (zachovat připnuté) | — | Vymaže vše kromě připnutých |

## Telemetrie

- **Posílat anonymní telemetrii** (default: zapnuto) — verze, OS, architektura, anonymizované ID instalace, stav licence. Obsah schránky se **nikdy** neodesílá. Podrobnosti: [Soukromí](Soukromi).
- **Adresa relay služby** — licenci + telemetrie; default `http://127.0.0.1:8787`
- **Hlásit chybu…** — anonymní bug report (podrobnosti níže)

## Aktualizace

- **Kontrolovat aktualizace automaticky** (default: zapnuto) — kontroluje nové verze přes GitHub Releases
- **Zkontrolovat nyní** — ruční kontrola

## Přístupnost

- Automatické vkládání (simulace Cmd+V) vyžaduje oprávnění **Přístupnost**
- Tlačítko **Otevřít nastavení** zavede do System Settings → Privacy & Security → Accessibility

## Hlášení chyb

„Hlásit chybu…“ (v nastavení i v menu šperk) vytvoří anonymní report:

- verze, macOS, architektura, anonymizované ID instalace, poslední 200 řádků logu
- **Relay dostupný a telemetrie zapnuta** → issue se vytvoří na GitHubu automaticky, jsi anonymní
- **Relay nedostupný** → otevře se prefílovaný formulář bug issue v prohlížeči

Nikdy se neodesílá: obsah schránky, seznam otevřených aplikací, cokoli osobního.
