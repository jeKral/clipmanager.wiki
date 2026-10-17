# Soukromí a telemetrie

## Co se nikdy neodesílá

- **Obsah schránky** — žádný text, HTML ani obrázky nikdy neopustí tvůj počítač
- Seznam otevřených aplikací, soubory, poloha, e-mail, cokoli identifikovatelného

## Co telemetrie obsahují (když je zapnutá)

| Pole | Příklad |
|---|---|
| Verze aplikace | 1.0.0 |
| macOS | 15.1 |
| Architektura | arm64 |
| ID instalace | `a3f9c2e4b1d8` — **anonymizovaná** deterministická transformace reálného ID (stejné zařízení → stejná hodnota, ale reálné ID z ní není odvořitelné) |
| Stav licence | aktivní / grace / off |

Telemetrie jsou **zapnuty defaultně** a vypneš je v Nastavení → Telemetrie.

## Kam se posílají

- Přes **relay službu** (adresa nastavitelná v Nastavení → Telemetrie, default `http://127.0.0.1:8787`)
- Relay slouží k licenční kontrole (validace sériového čísla, stav licence) a k přenosu telemetrie
- **Bug reporty**: když je relay dostupný, vytvoří anonymní GitHub issue (verze, OS, architektura, anonymizované ID, 200 řádků logu); jinak se otevře prefílovaný formulář v prohlížeči

## Licence

- Sériové číslo se ověřuje přes relay; při nedostupné službě běží aplikace v **milostném období**
- **ID instalace** (v Nastavení → Licence) — slouží při aktivaci a podpoře; je to neidentifikátor tvé osoby
- ClipManager **není v sandboxu** — potřebuje globální klávesovou zkratku a simulaci Cmd+V; data se ukládají lokálně (UserDefaults + lokální ukládání historie)

## Vypnutí

- Telemetrie: Nastavení → Telemetrie → vypnout přepínač
- Bug report: nevolat — odesíláš ho jen ty a je anonymní
- Kompletně: ukončit ClipManager a odebrat oprávnění Přístupnost
