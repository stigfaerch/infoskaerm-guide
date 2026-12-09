# Vis den på skærmen

Målet: Computeren tænder, logger selv ind og viser Home Assistant i fuld skærm. Det hedder **kiosktilstand**.

## Grundopsætning: sig dette til Claude

```text
Gør computeren til en kiosk til Home Assistant:
- Ingen dvale, heller ikke når låget lukkes eller maskinen foldes.
- Ingen skærmlås, ingen dæmpning ved inaktivitet og ingen opdateringsbeskeder oven på visningen.
- Chromium i fuld skærm ved login. Vent, til Home Assistant svarer, og start browseren igen, hvis den lukker.
- Ingen fejlbokse, "gendan sider" eller kodeords-popup i browseren, og ingen zoom eller "tilbage" ved swipe.
- Skjul sidemenu og topbjælke på skærmen, men ikke på telefonerne.
- Lås skærmrotationen.
- Gå tilbage til forsiden efter 2 minutter uden berøring.
- Skærmen skal selv genindlæse, når jeg har ændret dashboardet.
```

**Ingen dvale er det vigtigste.** Går computeren i dvale, stopper Home Assistant.

Menu og topbjælke kan fx skjules med tilføjelsen "Kiosk Mode" fra HA's Marketplace. Tjek, at den stadig vedligeholdes.

## Eksempel på startscript

Det her er kernen i det, jeg bruger (Chromium som snap på Ubuntu med Wayland):

```bash
#!/usr/bin/env bash
URL="http://localhost:8123/"   # skift til dit dashboard

# Vent på Home Assistant (op til 5 min)
for _ in $(seq 1 150); do
  curl -s -o /dev/null -m 2 http://localhost:8123/ && break
  sleep 2
done

while true; do
  /snap/bin/chromium --kiosk "$URL" \
    --noerrdialogs --disable-infobars --disable-session-crashed-bubble \
    --no-first-run --password-store=basic \
    --ozone-platform-hint=auto --enable-wayland-ime --wayland-text-input-version=3 \
    --overscroll-history-navigation=0 --disable-pinch
  sleep 5
done
```

## Ting, der drillede hos mig

- **Skærmtastaturet** kom ikke altid frem. De to `wayland`-indstillinger ovenfor hjalp, men løste det ikke helt. Et swipe op fra skærmens nederste kant åbner det.
- **Slukket skærm kunne ikke vækkes med fingeren**, fordi touchskærmen intet sendte, når panelet var slukket. Løsningen blev at dæmpe lysstyrken til 3 % i stedet. Det kan være anderledes på din computer.
- **En trådløs mus** kan vække skærmen uventet.
- **Gammelt indhold efter ændringer:** Browseren gemmer filer længe, så en ændring ikke altid slår igennem. Derfor punktet om genindlæsning ovenfor.
- **Lukning af browseren:** Stopper man kun startscriptet, bliver snap-Chromium kørende, og et nyt script åbner vindue efter vindue. Luk browseren først.

## Op på væggen

Det var svært at finde et godt beslag, der er beregnet til en bærbar som skærm. Jeg brugte i stedet **lister til billedrammer** i toppen og bunden af skærmen. Det fungerer fint.

![Infoskærmen på væggen med billedrammelister i top og bund](billeder/skaerm-paa-vaeg.jpg)

- **Sørg for luft omkring computeren.** Dæk ikke ventilationshullerne, og se efter, hvor luften går ind og ud, før du bygger. Hold øje med varmen de første dage.
- Tænk over, hvor stik og ledninger sidder, før højden og placeringen vælges.
- Brug skruer og rawlplugs, der passer til væggen og vægten.

---

[← Oversigt](README.md) · [Forrige: Installer Home Assistant](03-home-assistant.md) · Næste: [Valgfrit: skån batteriet](05-batteri.md)
