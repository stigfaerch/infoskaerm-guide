# Fra bærbar computer til familiens infoskærm

En guide til at lave en skærm på væggen med kalender, opgaver, indkøb og meget mere, bygget på Home Assistant og sammen med Claude.

Det sværeste er at komme fra "jeg har en computer" til "Home Assistant kører og vises på skærmen". Det får du hjælp til her. Bagefter beskriver du, hvad *jeres* skærm skal kunne, og bygger den sammen med Claude.

Det er en proces, du kan følge, ikke en færdig pakke. Du behøver ikke have prøvet Linux før.

**Et fællesprojekt.** Guiden er et community-projekt, hvor vi hjælper hinanden. Har du et spørgsmål, har du fundet en fejl, eller mangler der noget? Så åbn et *issue* på GitHub, hvor guiden ligger. Her kan andre se spørgsmålet, svare og bidrage, og det gør guiden bedre for alle.

**Virker det for teknisk at kaste sig ud i alene?** Så alliér dig med en, der er tilpas teknisk kyndig. Især installationen af Linux og sikkerheden er gode steder at være to.

## Ansvar

Guiden beskriver, hvordan jeg har gjort. Den er delt som inspiration, uden garanti for, at den virker, er fejlfri, opdateret eller sikker. **Du bruger den på eget ansvar.**

- **Personlige data:** Systemet kan indeholde oplysninger om dig og din familie, fx kalendere, opgaver og billeder. Du har selv ansvaret for, hvad du lægger ind, og hvordan det beskyttes. Tænk især over børns oplysninger.
- **Sikkerhed:** Intet system er sikkert mod alle angreb, heller ikke selvom man gør sig umage. Hold det opdateret, brug stærke adgangskoder og tofaktorlogin, og åbn ikke porte mod internettet.
- **Nedbrud:** Systemet kan gå ned eller miste data. Gør dig ikke afhængig af det til noget, der ikke må svigte, fx alarmer, medicin eller sikkerhed. Hav en anden løsning ved siden af.
  **Tag backup, og test den.** Det er den bedste beskyttelse mod at miste data. Gem en kopi et andet sted end på computeren selv.
- **Claude:** AI kan tage fejl. Læs, hvad den vil gøre, før du godkender.
- **Andres tjenester:** Du skal selv følge vilkårene og betale det, de koster.

Jeg kan ikke holdes ansvarlig for tab, skade, datalæk eller nedbrud, som følger af at bruge guiden.

## Bygge selv eller købe færdigt?

**Fordele ved at bygge selv**
- Det passer præcis til jeres familie, og I bestemmer både udseende og funktioner.
- Data bliver på jeres egen maskine, og I kan se, hvad der sker med dem. Når I bruger AI, sendes kode, samtale og billeder dog til udbyderen, så det er ikke helt lokalt.
- Det kan vokse med familien, og I lærer systemet at kende.
- Det er ikke afhængigt af en leverandør, der kan lukke eller ændre en tjeneste.
- **Med AI som Claude** kan man tænke en funktion igennem, få den bygget og se resultatet på få minutter. Claude kan også forklare, finde fejl og være sparringspartner, når I skal vælge, hvordan systemet skal se ud.

**Ulemper ved at bygge selv**
- Den første del, med at få Linux, Home Assistant og det grundlæggende til at køre, kan være kedelig og tage tid.
- Når det kører, bliver det mere spændende: man beder om en funktion og ser den udfolde sig. Den tid, der går med at bygge, er for mange en del af gevinsten.
- Du er selv ansvarlig for opdateringer, backup og fejl.
- Det kan gå i stykker, når noget i Home Assistant eller et kort ændrer sig.
- Du skal selv finde ud af, hvad der virker bedst for jer. Det er individuelt, og det kan kræve flere forsøg.
- Uden AI er der ingen hjælp ud over dokumentation og fællesskaber.
- Det koster tid, og med AI også et abonnement eller et forbrug, der betales løbende.

**Ved færdige løsninger**
- De er hurtige at sætte op og har support. Leverandøren tager sig typisk af opdateringer og fejl.
- Man er bundet til deres funktioner, data og pris, og prisen er tydelig fra start.
- Nogle bygger på viden om, hvad der fungerer for familier. Det betyder ikke, at en betalt platform automatisk passer bedst til jeres hverdag.

## Trin

1. Hvad du skal bruge (nedenfor)
2. [Installer Linux](01-linux.md)
3. [Få Claude i gang](02-claude.md)
4. [Installer Home Assistant](03-home-assistant.md)
5. [Vis den på skærmen](04-skaerm.md)
6. [Valgfrit: skån batteriet](05-batteri.md)
7. [Backup og vejen tilbage](06-backup.md)
8. [Beskriv jeres ønsker, og byg](07-oensker.md)
9. [Tilpas undervejs](08-tilpas.md)

## Hvad du skal bruge

- En bærbar eller mini-pc, gerne med touchskærm. Min er en ældre 14" 2-i-1 (Lenovo IdeaPad C340, Intel i5 8. generation) med 8 GB RAM. Jeg startede med 4 GB og opgraderede.
- **Mindst 8 GB RAM anbefales.**
- En USB-nøgle på mindst 8 GB og en anden computer til at lave den.
- Netværk.
- Et Claude-abonnement, der giver adgang til Claude Code.

## Anbefalede programmer

Du behøver ikke alle, men de gør det lettere at redigere filer og fejlsøge.

- **Visual Studio Code** (gratis), til at redigere konfigurationsfiler. Udvidelser til YAML og Home Assistant viser fejl med det samme.
- **VS Code med udvidelsen "Remote - SSH"**, så du kan redigere filerne på infoskærmen fra din egen computer.
- **Terminal**, som følger med Ubuntu, til kommandoer.
- **JuiceSSH** (Android), hvis du er lidt teknisk og vil logge ind på infoskærmen fra telefonen. Det er en tredjepartsapp, så vælg den selv.
- **balenaEtcher eller Rufus**, til at lave USB-nøglen.
- **Rescuezilla**, til en komplet kopi af disken.

## Kan man bruge Windows?

Ja, det kan lade sig gøre. Home Assistant skal så køre i en virtuel maskine eller i Docker Desktop, det kræver flere ressourcer, og USB-enheder som en Zigbee-dongle er mere besværlige. Jeg har ikke selv prøvet det, så resten af guiden handler om Linux.

## Andre muligheder for hardware

Guiden bygger på en bærbar computer, men det er ikke den eneste vej. Her er nogle andre muligheder.

| Mulighed | Passer til | Fordele | Ulemper |
|---|---|---|---|
| **All-in-one med touch** | Den, der vil have én enhed med en større skærm, der hænger på væggen | Større skærm. Skærm, computer og touch i én enhed. Brugte kan være billige. | Større strømforbrug. |
| **NAS** (QNAP, Synology eller andre) | Den, der allerede har en NAS til backup og filer | Kører mange ting i Docker på nogle modeller. Kan være en oplagt mulighed, hvis du allerede har en. | Kræver en anden enhed til visning. Ikke lavet til at være hovedcomputer til Home Assistant. |
| **Mini-pc** | Den, der vil have en lille computer til Home Assistant, som kan stå skjult | Lille og billig. Kan bruges til Home Assistant. | Kræver en skærm til visning. |
| **Raspberry Pi** | Den, der vil have en billig og lille løsning og gerne vil bygge selv | Billig, lille og lavt strømforbrug. | Mindre kraftig end en pc. Kræver en skærm til visning. Ikke testet af mig. |
| **Tablet** | Den, der har en tablet liggende | Skærmen er allerede der. Tabletten kan bruges til andet. | Batteriet står hele tiden på strøm, og det kan slide det ned. Skal have sin egen kioskopsætning, som jeg ikke har testet. |
| **Skærm med touch** | Den, der vil have en større skærm end tabletten, koblet til NAS, mini-pc eller Raspberry Pi | Skærmen kan vælges frit. Computeren kan stå skjult. | Kræver en computer til at forsyne skærmen. Skærmen skal have strøm. |

## Før du starter

- **Installationen af Linux sletter alt på computeren.** Gem det, du vil beholde.
- **Åbn aldrig porte i routeren** mod Home Assistant. Vil du have adgang udefra, så brug fx Tailscale.
- Læs, hvad Claude vil gøre, før du siger ja, især kommandoer med `sudo` (administratorrettigheder).

## Licens

Guiden er udgivet under [Creative Commons Navngivelse 4.0 (CC BY 4.0)](LICENSE). Du må dele og bearbejde den, også til kommerciel brug, så længe du angiver, hvor den stammer fra.
