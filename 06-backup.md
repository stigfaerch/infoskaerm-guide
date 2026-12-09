# Backup og vejen tilbage

Når familien først bruger skærmen, er det ærgerligt at miste det hele. Der er to slags backup til to slags uheld.

| | **Daglig backup af opsætningen** | **Komplet kopi af disken** |
|---|---|---|
| Indhold | Home Assistant, øvrige tjenester, databaser og adgangskoder | Alt, også Linux og kioskopsætningen |
| Hvornår | Automatisk hver nat | Når alt virker, og efter større ændringer |
| Hvordan | Et script, Claude laver | Start fra en USB-nøgle med fx [Rescuezilla](https://rescuezilla.com), og gem på en ekstern disk |
| Hjælper ved | Fejlslagen ændring eller opdatering | Død disk eller ødelagt system |

## Sig dette til Claude

```text
Lav en natlig backup af hele projektmappen, også databaser og hemmeligheder.
Databaserne skal kopieres, så de er hele. Gem de seneste 14.
Lav en krypteret kopi, jeg kan tage med ud af huset. Jeg skriver selv adgangskoden ind.
Giv besked, hvis backuppen fejler eller er mere end halvandet døgn gammel.
Skriv en gendannelsesvejledning, og test den uden at røre det kørende system.
```

## Regler

- En backup på samme disk hjælper ikke, hvis disken dør. Hav en kopi **et andet sted**, fx NAS, USB-disk eller sky.
- Backuppen indeholder adgangskoder. **Krypter den**, hvis den forlader huset, og gem koden i en password manager.
- Hav mindst én kopi, der ikke altid er tilsluttet.
- En backup, der ikke er testet, ved man ikke om virker.

## Hvis uheldet er sket

1. Gendan diskkopien, eller installer Linux og Docker forfra (trin 2-5).
2. Læg den nyeste daglige backup ind.
3. Start tjenesterne.
4. Tjek skærm, login og enheder.

Gem vejledningen et sted, du kan læse den, **når computeren ikke virker**.

---

[← Oversigt](README.md) · [Forrige: Valgfrit: skån batteriet](05-batteri.md) · Næste: [Beskriv jeres ønsker, og byg](07-oensker.md)
