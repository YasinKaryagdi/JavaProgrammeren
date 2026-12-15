# Opdracht: controleer een torenbeweging

Je hebt een app die start- en doelvakken leest en de verschillen berekent. Nu laat je de app bepalen of een toren de ingevoerde beweging mag maken.

Werk verder in `SchaakzetChecker.java`. Gebruik de componenten en variabelen uit de eerdere onderdelen.

## Inhoud

1. De afspraken
2. Voorspel de uitvoer
3. Controleer je basisversie
4. Maak de torencontrole
5. Test en verbeter
6. Extra uitdagingen
7. Afronden
8. Afkijkhulp

## De afspraken

Een toren mag horizontaal of verticaal bewegen, over één of meer vakken. Een diagonale beweging mag niet. Naar hetzelfde vak gaan telt niet als een beweging.

**In deze app:**

- staat alleen een toren op het bord;
- zijn er geen andere stukken die in de weg staan;
- controleren we niet op slaan of schaak;
- gebruiken we voorlopig alleen geldige vakken zoals `a2` en `h8`.

We controleren dus een **torenbeweging op een leeg bord**, niet alle regels van een echte schaakpartij.

## Voorspel de uitvoer

Vul eerst alleen **Verwacht resultaat** in: toegestaan of niet toegestaan. Bekijk de code nog niet.

| Start | Doel | Verwacht resultaat | Werkelijk resultaat | Klopt het? |
|---|---|---|---|---|
| `a2` | `a3` | | | |
| `a2` | `h2` | | | |
| `a2` | `b3` | | | |
| `d4` | `d4` | | | |
| `h8` | `a8` | | | |
| `d6` | `d2` | | | |

Bespreek met je buur:

1. Welke rijen testen horizontaal en welke verticaal bewegen?
2. Waarom testen we ook een beweging naar hetzelfde vak?
3. Waarom staat er een beweging naar links én een beweging naar beneden in de tabel?

## Controleer je basisversie

Voordat je uitbreidt:

- heeft je interface de afgesproken componentnamen;
- zijn de invoervelden bij het starten leeg;
- is het uitvoerveld niet bewerkbaar;
- leest je knop de huidige invoer opnieuw;
- toont je app de juiste coördinaten en verschillen.

Werkt dit nog niet? Gebruik de [afkijkhulp bij de coördinaten](schaakcoordinaten.md#afkijkhulp).

## Maak de torencontrole

Een horizontale beweging verandert de kolom, maar niet de rij. Een verticale beweging verandert de rij, maar niet de kolom. In beide gevallen moet de toren echt van vak veranderen.

### Stap 1: schrijf de voorwaarden in woorden

Vul aan voordat je programmeert:

- Horizontaal: `verschilY` is … en `verschilX` is …
- Verticaal: `verschilX` is … en `verschilY` is …
- Toegestaan: horizontaal … verticaal.

### Stap 2: maak booleans

Maak na de verschilberekening drie boolean-variabelen:

- `horizontaal`;
- `verticaal`;
- `toegestaan`.

Gebruik de vergelijkingsoperatoren `==` en `!=`. Combineer voorwaarden met `&&` en `||`, zoals in H3.

Je mag de hele controle ook in één boolean schrijven, maar zorg dat je de onderdelen kunt uitleggen.

### Stap 3: pas de uitvoer aan

Vervang de vaste uitvoerregel door een `if-else` die `toegestaan` gebruikt.

Bij `a2` en `a3` verschijnt bijvoorbeeld:

```text
Van a2 naar a3 | dx: 0, dy: 1 | Toegestane torenbeweging.
```

Bij `a2` en `b3` verschijnt:

```text
Van a2 naar b3 | dx: 1, dy: 1 | Geen toegestane torenbeweging.
```

De vakken en verschillen in je uitvoer moeten overeenkomen met de ingevoerde waarden. Maak je venster en uitvoerveld breed genoeg om de volledige melding te lezen.

## Test en verbeter

Gebruik alle zes rijen van je voorspeltabel. Klik bij iedere nieuwe invoer op de knop, noteer de werkelijke uitvoer en vergelijk die met je verwachting.

Gaat een test niet goed?

1. Controleer je invoer en je voorspelling.
2. Controleer de vier coördinaten en de twee verschillen.
3. Onderzoek welke boolean of tak verkeerd uitpakt. Toon tijdelijk extra waarden in het uitvoerveld of gebruik een tijdelijke printregel in de Console.
4. Verbeter je code en herhaal de mislukte test.
5. Voer daarna alle zes tests opnieuw uit.

Test ook meerdere bewegingen achter elkaar **zonder de app opnieuw te starten**.

## Extra uitdagingen

Maak eerst de torencontrole af. Je docent geeft aan of je deze uitbreidingen doet.

### A. Lege invoer

Toon `Vul beide velden in.` als minstens één invoerveld leeg is. De coördinaatomzetting mag dan niet worden uitgevoerd.

Controleer dus de invoer **vóór `charAt(...)`**. Je kunt `start.equals("")` gebruiken om te onderzoeken of `start` leeg is. Hetzelfde kan met `start.isEmpty()`.

Gebruik een `if-else`: toon bij lege invoer de melding en zet de omzetting en verdere verwerking in de `else`-tak.

Deze controle voorkomt alleen lege invoer. Ze controleert nog niet of bijvoorbeeld `i9` een geldig vak is.

### B. Reset

Voeg een knop toe met de naam `btnReset` en de tekst `Reset`. Bij een klik worden beide invoervelden leeg en verschijnt de oorspronkelijke uitvoertekst:

```text
Voer een startvak en een doelvak in.
```

Test reset na een toegestane en na een niet-toegestane beweging.

### C. Ook een loper

Maak een aparte versie die een loperbeweging op een leeg bord controleert. Een loper beweegt diagonaal. Pas ook de titel en meldingen aan.

**Hint:** met `Math.abs(verschilX)` krijg je het verschil zonder minteken. Vergeet niet dat hetzelfde vak nog steeds niet is toegestaan.

### AI als hulpmiddel

Als je docent AI toestaat, vraag dan om uitleg of een hint bij één onderdeel. Voorspel wat voorgestelde code doet en test die voordat je haar gebruikt. Noteer welke hulp je hebt gebruikt. Je moet iedere gebruikte regel zelf kunnen uitleggen.

## Afronden

Controleer vóór het inleveren:

- [ ] Mijn bestand heet `SchaakzetChecker.java` en mijn klasse heet `SchaakzetChecker`.
- [ ] Mijn componentnamen kloppen met de eerdere onderdelen.
- [ ] Mijn app leest bij iedere klik de huidige start- en doelpositie.
- [ ] De coördinaten en verschillen worden correct berekend.
- [ ] Horizontale en verticale bewegingen zijn toegestaan.
- [ ] Diagonale bewegingen en hetzelfde vak zijn niet toegestaan.
- [ ] Alle tekst is leesbaar en het uitvoerveld is niet bewerkbaar.
- [ ] Ik heb alle zes tests uitgevoerd en de resultaten genoteerd.
- [ ] Ik kan uitleggen wat `getText()`, `setText()` en mijn voorwaarden doen.
- [ ] Tijdelijke debuguitvoer is verwijderd of in commentaar gezet.

Lever je `.java`-bestand in via de opdracht die je docent aangeeft.

> **Alleen de basisroute gemaakt?** Je docent geeft aan of je deze les de versie met invoer en uitvoer inlevert, of ook de torencontrole. Geef duidelijk aan welke onderdelen werken.

## Afkijkhulp

- `getText()` haalt tekst uit een veld op.
- `setText(...)` vervangt de tekst van een veld.
- `==` vergelijkt getallen of tekens; strings vergelijk je met `.equals(...)`.
- `!=` betekent: niet gelijk aan.
- `&&` betekent: beide voorwaarden moeten waar zijn.
- `||` betekent: minstens één voorwaarde moet waar zijn.
- Met `if (toegestaan)` kies je de tak voor een toegestane beweging.
- Gebruik bij problemen eerst de verschillen om te controleren of de invoer correct is verwerkt.