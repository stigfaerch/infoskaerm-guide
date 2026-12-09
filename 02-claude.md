# Få Claude i gang

**Claude Code** er Claude, der arbejder direkte på computeren: læser filer, kører kommandoer og bygger det, du beskriver. Du behøver ikke selv kunne programmere eller huske Linux-kommandoer.

## Hvad skal man bruge af AI?

- **Minimum:** Et betalt abonnement hos Anthropic, **Claude Pro**, til ca. 20 USD om måneden (ca. 140 kr.). Claude Code er inkluderet, men ikke i det gratis abonnement.
- Pro forventes at være fuldt ud tilstrækkeligt til det her. Jeg har ikke oplevet at løbe tør for forbrug.
- Guiden tager udgangspunkt i Claude. Vi har valgt det, men andre AI-værktøjer kan også bruges.

**Hvis I vil have særlige funktioner, fx at læse kvitteringer (OCR)**

- Det kræver **API-adgang**, som er en separat konto med forbrug betalt efter brug. Den er ikke inkluderet i abonnementet.
- Forbruget er lille. I vores udlæg koster en kvittering ca. under 1 øre med den mindste model. Man lægger et beløb ind på forhånd, og det bliver brugt, efterhånden som man bruger det.
- Tjek altid de aktuelle priser på Anthropics prisside, før I begynder.

## Installation

Kør i Terminal:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Lav en mappe til projektet, og start Claude der:

```bash
mkdir -p ~/homeassistant && cd ~/homeassistant && claude
```

Første gang logger du ind. Står der noget andet i den officielle vejledning på <https://code.claude.com/docs>, så følg den.

## Claude på telefonen

Installer **Claude-appen** på din telefon, og log ind med samme konto. Den er nyttig til to ting:

- **Tage billeder af noget:** Fx modelnummeret på bunden af computeren, en led-pære, et stik eller en pakke med ledninger. Så kan du spørge, hvad det er, og hvordan det bruges, uden at søge selv.
- **Styre udviklingen fra telefonen:** Med Remote Control kan du arbejde videre på infoskærmen fra sofaen. Se afsnittet "Sådan har jeg arbejdet" nedenfor.

## Gode vaner fra start

- Bed Claude om at oprette en fil, `CLAUDE.md`, med beslutninger om maskinen og familien. Så husker den dem næste gang.
- Bed Claude om at holde styr på ændringerne med **git**. Så kan du altid gå tilbage. Adgangskoder og databaser skal holdes ude.
- Tag én ting ad gangen, og se, at den virker, før du går videre.
- Skriv eller sig, hvad du *ser* og *ønsker*. Du må gerne sende billeder af skærmen.

## Sådan har jeg arbejdet

- **Fra telefonen:** Med **Remote Control** styrer man fra Claude-appen en session, der kører på infoskærmen. Jeg har derfor kunnet udvikle videre uden at stå ved skærmen. Maskinen skal være tændt, og sessionen skal køre. Start den med `/remote-control` inde i Claude Code.
- **Ved skærmen:** Man kan også stå og tale til den og se resultatet med det samme. Tjek, at tale virker på dansk i din opsætning.
- Enkelte godkendelser har jeg ikke kunnet give fra telefonen. Så må det vente, til man er ved skærmen.

---

[← Oversigt](README.md) · [Forrige: Installer Linux](01-linux.md) · Næste: [Installer Home Assistant](03-home-assistant.md)
