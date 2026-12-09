# Installer Linux

Linux er et gratis styresystem ligesom Windows. Jeg valgte **Ubuntu** (med skrivebordet GNOME), fordi touch, skærmtastatur og rotation virker godt der.

## Sådan gør du

1. Gem alt, du vil beholde, et andet sted. **Disken bliver slettet.**
2. Hent Ubuntu Desktop (vælg "LTS") fra <https://ubuntu.com/download/desktop>.
3. Læg den hentede fil på USB-nøglen med et program som balenaEtcher eller Rufus. Det er ikke nok at kopiere filen over.
4. Sæt nøglen i den computer, der skal være infoskærm, og start fra den. Der er typisk en tast, man trykker på lige efter tænd (ofte F12). Søg på "boot menu" og din model.
5. Vælg først at **prøve** Ubuntu uden at installere. Virker wifi, touch og lyd?
6. Installer. Mine valg:
   - Slet disken, og installer Ubuntu.
   - **Automatisk login**, så skærmen selv starter efter et strømsvigt.
   - **Ingen diskkryptering**, for ellers venter maskinen på en kode ved hver genstart. Til gengæld kan den, der får fat i maskinen, læse indholdet.

## Efter installationen

Åbn programmet **Terminal**, og kør de to linjer her, én ad gangen:

```bash
sudo apt update && sudo apt full-upgrade
```

```bash
sudo apt install git curl openssh-server jq
```

Du bliver bedt om din adgangskode. Der vises ikke noget, mens du skriver den.
