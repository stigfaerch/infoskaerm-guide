# Beskriv jeres ønsker, og byg

Tag en snak med en almindelig Claude-chat, fx i appen med voice mode, før du bygger. Det er lettere at tale sig frem til, hvad familien har brug for, end at skrive det hele ned. Tjek, at tale virker på dansk hos dig.

1. Kopiér **grundteksten**, og udfyld felterne i [klammer].
2. Klip de **moduler** ind, du vil have. Ret frit i teksterne.
3. Tal det igennem.
4. Giv den færdige projektbeskrivelse til Claude Code, og byg **ét modul ad gangen**.

Linjerne "Teknisk hint" bygger på det, der har virket (og ikke virket) hos mig. Lad dem stå med.

## Grundtekst

```text
Jeg vil lave en infoskærm til familien med Home Assistant.

Om os:
- I huset bor: [hvem, og børnenes alder]
- Skærmen skal hænge: [fx i entréen]
- Computeren er: [model, RAM, touch ja/nej]
- Vi bruger især: [Android/iPhone, hvilken kalender]

Vælg, hvordan skærmen skal bygges (behold én):
A) Home Assistants standardkort, evt. med Mushroom og card-mod. Hurtigt i gang og
   nemt at vedligeholde, men der er grænser for udseendet.
B) Et eget kort i JavaScript. Kan se ud og virke præcis, som vi vil, men koden skal
   vedligeholdes, og opdateringer kan kræve rettelser.

Modulerne, vi ønsker, står nedenfor.

Stil mig ét spørgsmål ad gangen om det, du mangler at vide. Lav til sidst en
projektbeskrivelse med faser, jeg kan give til Claude Code.

Tekniske hints til Claude:
- Start med standardkort, medmindre jeg har valgt B. Foreslå først et eget kort, når
  et ønske ikke kan løses ellers, og forklar vedligeholdet.
- Hints i modulerne er erfaringer, ikke krav. Tjek den aktuelle dokumentation, og
  vælg en bedre løsning, hvis der findes en.
- Opdigt aldrig entity-id'er. Find dem i Home Assistant.
- Konfiguration i filer, så den kan versioneres. Hemmeligheder holdes ude af git.
- Ingen porte åbnes mod internettet.
- Skriv til en touchskærm: store knapper, få tryk, og brug ikke kun farve til at
  vise forskel.
```

## Moduler

Vælg få til at begynde med. Resten kan altid komme til. Modulerne er samlet, så det, der bygger på noget andet, står under det. Start altid med det øverste i en gruppe, og tjek linjen "Kræver", for nogle bruger noget fra flere grupper.

```text
Kalender         -> Mærkedage, Skema
Opgaver          -> Bidrag, Stopur, Påmindelser, Årshjul
Personlige sider -> Venter på (også Opgaver), Udlæg, Ryddet op
                 -> Tjek ind -> Belønninger, Mål, Udfordringer, Humør
```

### Kan stå alene

#### Vejr

```text
MODUL: Vejr
Vis vejret nu, time for time i dag og de næste dage.
Kræver: ingenting ekstra.
Teknisk hint:
- Met.no-integrationen følger med Home Assistant.
```

#### Indkøbsliste

```text
MODUL: Indkøb
En fælles indkøbsliste på skærm og telefon med to lister: "Vi mangler", som bare
bliver købt, og "Ønsker", hvor [en voksen] siger ja eller nej. Varer vælges fra
kategorier, så man skriver mindst muligt.
Kræver: ingenting ekstra.
Teknisk hint:
- Brug Home Assistants to-do-lister. "Ønsker" skal have et beskrivelsesfelt til,
  hvem der ønsker, så brug Local To-do.
- Læg varekategorierne i en simpel tekstfil, der er nem at rette.
- Ryd afkrydsede varer om natten.
- Fravalgt: lokal tale til tekst var for langsom og upræcis til børn på en ældre maskine.
```

#### Lys, godnat og vækkelys

```text
MODUL: Lys
Lysscener efter tidspunkt (morgen, dag, aften, godnat), knapper til godnat,
natlys via bevægelsessensor og vækkelys til børnene. Man skal kunne sætte
automatikken på pause.
Kræver: Pærer, dæmpere eller kontakter, der kan styres. Jeg bruger Zigbee med en
dongle (Sonoff ZBDongle-E).
Teknisk hint:
- Der er andre muligheder end Zigbee, fx Matter/Thread, Z-Wave, wifi-enheder (fx Shelly)
  eller lys, man allerede har med egen bro (fx Philips Hue). Spørg, hvad jeg har i
  forvejen, og sammenlign, før jeg køber noget. Foretræk lokal styring uden sky.
- Vælger vi Zigbee: Zigbee2MQTT + Mosquitto som egne containere.
- Sæt donglen på et kort USB-forlængerkabel, væk fra USB 3-porte. Brug stien under
  /dev/serial/by-id/.
- Strømførende enheder forlænger netværket. Tænk over etager.
- En manuel ændring skal vinde over automatikken indtil næste skift.
- Godnat bør kun dæmpe lys, der allerede er tændt.
```

#### Nyt på skærmen

```text
MODUL: Nyheder
Når der kommer nye funktioner, kan familien læse en kort forklaring på skærmen, og
hver person kan se, hvad de ikke har set endnu.
Kræver: eget kort.
Teknisk hint:
- Skriv nyhederne i en simpel fil, og tilføj et punkt, hver gang noget synligt ændres.
```

#### Småting på forsiden

```text
MODUL: Hygge på forsiden
[Vælg: dagens citat eller bibelord, små "Godt at vide"-tips, nedtælling til jul,
sæsonpynt.]
Kræver: ingenting ekstra.
Teknisk hint:
- Læg tekster i simple filer, der kan rettes uden at ændre kode.
```


### Kalender og det, der bygger på den

#### Kalender og "I dag"

```text
MODUL: Kalender
Forsiden skal vise dagens aftaler for hver person og de næste 30 dage for fælles
aftaler. Hver person har sin egen farve.
Kræver: en kalender pr. person og en fælles.
Teknisk hint:
- Google Calendar-integrationen kan oprette og slette aftaler, men ikke rette dem.
  "Ret" må derfor laves som opret ny og slet den gamle.
- Helligdage kan komme fra en helligdagskalender.
- Apple Calendar (ikke afprøvet): Brug CalDAV-integrationen med https://caldav.icloud.com/,
  Apple-id og en app-specifik adgangskode. Der hentes ca. hvert 15. minut. Regn med kun
  at kunne læse aftaler, indtil oprettelse og sletning er testet. Nogle har haft problemer
  med at logge ind på iCloud, så test det, før resten bygges ovenpå.
```

#### Mærkedage

```text
MODUL: Mærkedage
Fremhæv fødselsdage og andre mærkedage, vis alder, og ønsk tillykke på personens egen
side.
Kræver: en kalender til mærkedage.
Teknisk hint:
- Skriv årstallet i titlen eller beskrivelsen, så alderen kan regnes ud.
```

#### Skoleskema og arbejdstider

```text
MODUL: Skema
Vis børnenes skoleskema for de næste skoledage med det, der skal huskes, og en lille
oversigt over, hvornår hvem er på arbejde, og hvor.
Kræver: Kalender og/eller et fast ugeskema.
Teknisk hint:
- Et fast skema kan ligge i en YAML-fil. Spring weekender, helligdage og ferier over.
- Arbejdstider kan filtreres fra personernes kalendere på ord i titlen.
- Tænk over, at arbejdstider på en skærm viser, hvornår huset er tomt.
```


### Opgaver og det, der bygger på dem

#### Opgaver

```text
MODUL: Opgaver
Fælles opgaver, som alle kan tage, og egne opgaver til hver person. Nogle gentages
(hver uge, hver anden uge, kun i sæsonen). Vi vil kunne se, hvem der har lavet hvad.
Opgaver skal kunne oprettes med få tryk:
- Vælg fra et træ med kategorier (Køkken, Rengøring, Tøj ...).
- Personlige "hurtige opgaver", man selv gemmer og kan starte med ét tryk.
- En genvej til det, vi laver tit, med Opret, Start eller Udført.
Kræver: Donetick (egen container).
Teknisk hint:
- Local To-do gemmer ingen historik. Brug Donetick og dens HA-integration.
- Alle på skærmen er samme HA-bruger. Brug donetick.complete_task med
  completed_by_username, så den rigtige får æren.
- Faste opgaver kan stå i én YAML-fil, som et natligt script lægger i Donetick.
- Nyttigt senere: stjerne på det vigtigste, opgaver der først gælder fra en bestemt
  dag, og en visning af de næste dage og af opgaver, der har ventet.
- Opgavetræet kan være en simpel tekstfil. Hurtige opgaver, stopur og "det vi laver
  tit" kræver et eget kort og sandsynligvis lidt egen integration til at gemme data.
```

#### Tag fælles opgaver og se bidrag

```text
MODUL: Bidrag
Man kan tage en fælles opgave ("Jeg tager den"), så de andre kan se det. Er den ikke
lavet efter et døgn, bliver den ledig igen. Man kan vælge, hvem man lavede den sammen
med, og se en oversigt over, hvordan vi hver især hjælper.
Kræver: Opgaver. Kræver et eget kort og en lille egen integration.
Teknisk hint:
- Gem en reservation i stedet for at tildele opgaven i Donetick. Så er en fast opgave
  fælles igen næste gang.
```

#### Stopur og tidsforbrug

```text
MODUL: Stopur
Tryk "Start" på en opgave og "Færdig" bagefter, med mulighed for pause. Uden stopur
vælger man tiden, når man krydser af.
Kræver: Opgaver. Kræver egen integration.
Teknisk hint:
- Uret skal ligge i Home Assistant, ikke i browseren, så man kan starte på skærmen og
  stoppe på telefonen.
- Ét ur pr. person. Spørg efter tiden, hvis et ur tydeligvis har kørt for længe.
```

#### Påmindelser

```text
MODUL: Påmindelse
Man vælger selv, hvornår man går i gang med en opgave, og telefonen ringer på det
tidspunkt.
Kræver: Opgaver og Home Assistant-appen på telefonen.
Teknisk hint:
- Lad folk vælge et klokkeslæt, ikke en varighed.
- På Android kan notifikationer sendes til alarmkanalen (alarm_stream), så de også
  høres på lydløs.
- Uden appen: vis, hvor længe man skal sætte telefonens egen timer til.
```

#### Årshjul

```text
MODUL: Årshjul
Alle faste opgaver over året samlet: ugentlige, hver anden uge, årlige og dem, der kun
gælder en sæson. Vis dem som et hjul med denne og næste måned.
Kræver: Opgaver.
Teknisk hint:
- Hold opgaverne i én YAML-fil og synkronisér til Donetick med et script. Rør kun ved
  opgaver, scriptet selv har oprettet, og arkivér i stedet for at slette.
```


### Personlige sider og det, der bygger på dem

#### Personlige sider

```text
MODUL: Personlige sider
Hver person har sin egen side med sine aftaler og opgaver, vist i en anden
rækkefølge på telefonen end på skærmen.
Kræver: Kalender og/eller Opgaver.
Teknisk hint:
- Man er den person, hvis side man står på. Giv administratorfunktioner kun til
  administratorbrugeren.
```

#### Du venter på

```text
MODUL: Venter på
En huskeliste over det, man venter på fra andre: en pakke, en refusion, et svar. Med en
dato for, hvornår man skal rykke. Børn kan markere, at det er en voksen, de venter på.
Kræver: Opgaver og Personlige sider.
Teknisk hint:
- Kan gemmes som engangsopgaver i Donetick med en label, der holdes ude af de
  almindelige opgavelister.
```

#### Udlæg

```text
MODUL: Udlæg
Hold styr på, hvem der har lagt ud for hvem. Linjer pr. vare med person, saldo og
afregning. Billede af kvitteringen fra telefonen.
Kræver: Personlige sider. Kræver sandsynligvis en egen integration.
Teknisk hint:
- Valgfrit: læs varelinjerne fra billedet med en lille Claude-model via API'et
  (kræver API-nøgle, betales efter forbrug, billedet sendes til Anthropic).
- Lad modellen aflæse tallene og koden regne, og tjek summen mod totalen.
```

#### Ryddet op

```text
MODUL: Ryddet op
Når man rydder op efter andre, tager man et billede, som vises på forsiden med navnet
på den, der ryddede op, men ikke hvem der rodede.
Kræver: Personlige sider og telefoner med kamera.
Teknisk hint:
- Gør billedet mindre, før det gemmes, og gem det lokalt.
- Billeder kan vise mere, end man tænker over. Lad dem forsvinde igen efter nogle dage.
```


### Tjek ind og det, der bygger på det (kræver personlige sider)

#### Tjek ind og beskeder

```text
MODUL: Tjek ind
Når man kommer hjem, trykker man på sit navn, ser dagens aftaler og opgaver og
kvitterer. [En voksen] kan sende en besked, som bliver stående, til den er set.
Til sidst kan der være en lille quiz om dagens tip.
Kræver: Personlige sider.
Teknisk hint:
- Formålet er at kvittere for at have set tingene, ikke at spore, hvem der er hjemme.
- Gem både sendt- og set-tidspunkt for beskeder.
```

#### Belønninger

```text
MODUL: Belønninger
Point for at tjekke ind og hjælpe til. Hver person har sit eget mål, og der er en
fælles belønning, når alle har nået deres.
Kræver: Tjek ind og/eller Opgaver.
Teknisk hint:
- Vis egne fremskridt og stimer, ikke en rangliste mellem søskende.
```

#### Mål

```text
MODUL: Mål
Hver person kan have få personlige mål, og familien få fælles mål. De vurderes dagligt
eller ugentligt med Godt, Nogenlunde eller Svært. En oversigt kan bruges til et
ugentligt familiemøde.
Kræver: Tjek ind. Kræver egen integration.
Teknisk hint:
- Højst 3 mål pr. person. Giv ikke point for vurderingerne.
- Brug forskellige symboler, ikke kun farver.
```

#### Udfordringer

```text
MODUL: Udfordringer
Afgrænsede forsøg, der flytter ens grænser: én gang, hver dag i en periode eller et
antal gange. Man kan lave dem alene eller invitere andre. Det er okay ikke at lykkes;
pointen er at prøve og lære noget.
Kræver: Tjek ind. Kræver egen integration.
Teknisk hint:
- Venlige ord og ingen røde krydser. Lad en voksen godkende, hvor det er relevant.
- Overvej, hvad andre må se.
```

#### Sådan har jeg det

```text
MODUL: Humør
Man kan frivilligt fortælle, hvordan man har det i dag, så de andre kan tage hensyn.
Kræver: Personlige sider eller Tjek ind.
Teknisk hint:
- Det skal altid kunne springes over. Aftal, hvem der må se det.
```

## Idéer til at arbejde videre med

**Det her har jeg ikke bygget eller afprøvet.** Brug det som inspiration. Start med at bede Claude undersøge mulighederne og stille spørgsmål, før noget bygges.

```text
IDÉ: Anmodninger
Børn kan sende en anmodning (må jeg, penge, tur, køb) til en voksen, som svarer ja,
nej, "ja, hvis ..." eller "du får svar senest ...". Kun afsender og voksne ser teksten.
Hint: kræver, at hver person logger ind med sin egen bruger.
```

```text
IDÉ: Tænk selv, ikke kun efter listen
Skærmen skal hjælpe uden at gøre os afhængige af den. Fx "Gå en runde og se, hvor der
er brug for noget", trin der skjules, når man kan dem, og en dag om ugen uden liste.
```

```text
IDÉ: Musik
Afspil musik i huset fra skærmen, fx en 30 minutters oprydningssession med en kort lyd
hvert 5. minut. Hint: Music Assistant som egen container.
```

```text
IDÉ: Madplan
Vis dagens aftensmad og lav en madplan for ugen. Hint: Mealie kan hostes selv og har
en Home Assistant-integration.
```

```text
IDÉ: Entréen efter tidspunkt
Forsiden viser det, man har brug for lige nu (morgen, eftermiddag, aften), så den kan
læses på 3 sekunder i forbifarten.
```

```text
IDÉ: Videohilsen
En voksen optager en kort hilsen, som vises, når personen tjekker ind.
```

```text
IDÉ: Lommepenge
Point eller tid fra opgaver omregnes til en saldo pr. person.
```

```text
IDÉ: Huset
Sensorer til fugt og temperatur med besked om at lufte ud, alarm ved usædvanligt
vandforbrug, eller besked, når hunden venter ved døren.
```

```text
IDÉ: Genkend, hvem der kommer hjem
Skærmen foreslår selv personen, når man kommer ind ad døren. Hint: Bluetooth fra
telefon eller nøglering. Aftal i familien, om I vil have det.
```

---

[← Oversigt](README.md) · [Forrige: Backup og vejen tilbage](06-backup.md) · Næste: [Tilpas undervejs](08-tilpas.md)
