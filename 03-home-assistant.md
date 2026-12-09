# Installer Home Assistant

Home Assistant (HA) er det program, der samler kalender, opgaver, lys og skærmbilleder.

Jeg bruger **Home Assistant Container** (i Docker), ikke Home Assistant OS, fordi computeren også skal have et skrivebord, så den kan vise skærmen. Ulempen er, at der ikke er "add-ons". Ekstra tjenester kører som egne containere.

## Sig dette til Claude

```text
Installer Docker CE fra Dockers officielle repo (ikke snap) med compose-plugin.
Sæt derefter Home Assistant Container op med en compose.yaml i denne mappe:
network_mode host, genstart automatisk, ikke privileged, config i ./ha-config.
Tidszone Europe/Copenhagen. Forklar hvert sudo-trin, før du kører det.
Test, at siden på port 8123 svarer.
```

## Til sammenligning

```yaml
services:
  homeassistant:
    container_name: homeassistant
    image: ghcr.io/home-assistant/home-assistant:stable
    network_mode: host
    restart: unless-stopped
    environment:
      TZ: Europe/Copenhagen
    volumes:
      - ./ha-config:/config
      - /etc/localtime:/etc/localtime:ro
      - /run/dbus:/run/dbus:ro   # kun nødvendig til Bluetooth
```

## Første gang

1. Åbn <http://localhost:8123>, og opret din administratorbruger.
2. Opret en bruger **uden** administratorrettigheder til selve skærmen, og gerne en til hver i familien.
3. Slå tofaktorlogin til for administratoren.

---

[← Oversigt](README.md) · [Forrige: Få Claude i gang](02-claude.md) · Næste: [Vis den på skærmen](04-skaerm.md)
