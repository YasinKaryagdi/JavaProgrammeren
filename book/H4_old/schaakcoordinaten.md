# Schaakcoördinaten omzetten

Je app kan twee vakken lezen en tonen. Om een beweging te controleren, zetten we ieder vak om naar twee getallen: de kolom en de rij.

Je krijgt de omzettingscode als hulpmiddel. Je hoeft deze omzetting niet zelf te bedenken.

## Inhoud

1. Van vak naar twee getallen
2. Eén teken ophalen met charAt
3. De omzettingscode gebruiken
4. De verschillen berekenen
5. Test en denk na
6. Afkijkhulp

## Van vak naar twee getallen

Een schaakbord heeft acht kolommen en acht rijen:

- de kolommen heten `a` tot en met `h`;
- de rijen heten `1` tot en met `8`.

Voor onze berekening nummeren we de kolommen ook van 1 tot en met 8. We noemen het kolomnummer **x** en het rijnummer **y**.

| Vak | x | y |
|---|---|---|
| `a2` | 1 | 2 |
| `c5` | 3 | 5 |
| `h8` | 8 | 8 |

> **Invoerafspraak:** gebruik voorlopig alleen geldige vakken: precies een kleine letter van `a` tot en met `h`, gevolgd door een cijfer van `1` tot en met `8`. Bijvoorbeeld `a2`. Laat geen veld leeg als je de omzetting gaat testen. Foutafhandeling komt later; deze versie controleert de invoer nog niet.

## Eén teken ophalen met charAt

Een `String` bestaat uit tekens. Met `charAt(...)` haal je één teken op. Je geeft de positie van het teken mee; die noemen we de **index**.

**Het tellen begint bij 0.** Bij `"a2"` staat de letter op index 0 en het cijfer op index 1.

Bekijk dit losse voorbeeld:

```java
String vak = "a2";
char letter = vak.charAt(0);
char cijfer = vak.charAt(1);
```

`letter` bevat het teken `'a'` en `cijfer` het teken `'2'`. Dat tweede teken is nog geen getal waarmee je rechtstreeks het rijnummer berekent.

`charAt(2)` gebruiken bij `"a2"` gaat fout: er is geen derde teken.

## De omzettingscode gebruiken

Plaats deze vier regels in je bestaande knopmethode, **na het inlezen van `start` en `doel` en vóór de uitvoerregel**:

```java
int startX = start.charAt(0) - 'a' + 1;
int startY = start.charAt(1) - '0';
int doelX = doel.charAt(0) - 'a' + 1;
int doelY = doel.charAt(1) - '0';
```

### Waarom werkt dit?

Java gebruikt bij het aftrekken de numerieke tekenwaarden. De letters `a` tot en met `h` staan opeenvolgend, net als de cijfers `0` tot en met `9`.

- `'a' - 'a' + 1` geeft 1.
- `'c' - 'a' + 1` geeft 3.
- `'2' - '0'` geeft 2.

Zo krijg je uit tekst de vier getallen die je nodig hebt. Onthoud vooral welke waarde iedere variabele voorstelt.

### Maak de waarden zichtbaar

Vervang je uitvoerregel tijdelijk door:

```java
txtOutput.setText("Start: (" + startX + ", " + startY
        + ") | Doel: (" + doelX + ", " + doelY + ")");
```

Voorspel eerst de vier getallen en voer daarna de tests uit.

| Start | Doel | Verwachte startX, startY, doelX, doelY | Werkelijke waarden | Klopt het? |
|---|---|---|---|---|
| `a2` | `a3` | | | |
| `c5` | `h8` | | | |
| `h8` | `a1` | | | |

## De verschillen berekenen

Voeg onder de vier omzettingsregels toe:

```java
int verschilX = doelX - startX;
int verschilY = doelY - startY;
```

- `verschilX` vertelt hoeveel de kolom verandert.
- `verschilY` vertelt hoeveel de rij verandert.

Een verschil mag negatief zijn. Bij `h8` naar `a8` is `verschilX` gelijk aan `-7`: je gaat zeven kolommen richting `a`.

Vervang de tijdelijke uitvoerregel door:

```java
txtOutput.setText("Van " + start + " naar " + doel
        + " | dx: " + verschilX + ", dy: " + verschilY);
```

Hier zijn `dx` en `dy` korte aanduidingen voor de verschillen.

## Test en denk na

Vul eerst de verwachte verschillen in. Test daarna je app.

| Start | Doel | Verwacht verschilX | Verwacht verschilY | Werkelijke verschillen | Klopt het? |
|---|---|---|---|---|---|
| `a2` | `a3` | | | | |
| `a2` | `h2` | | | | |
| `h8` | `a8` | | | | |
| `d4` | `d4` | | | | |

Beantwoord:

1. Welk verschil is 0 bij een horizontale beweging?
2. Welk verschil is 0 bij een verticale beweging?
3. Wat zijn de twee verschillen als start en doel hetzelfde vak zijn?
4. Waarom zijn negatieve verschillen niet automatisch fout?

Je gaat deze antwoorden gebruiken bij de [eindopdracht](oefening_schaakzetchecker.md).

## Afkijkhulp

Dit fragment hoort in `actionPerformed`. Het vervangt de eerdere inhoud van die methode. Maak geen tweede handler aan.

```java
String start = txtStart.getText();
String doel = txtDoel.getText();

int startX = start.charAt(0) - 'a' + 1;
int startY = start.charAt(1) - '0';
int doelX = doel.charAt(0) - 'a' + 1;
int doelY = doel.charAt(1) - '0';

int verschilX = doelX - startX;
int verschilY = doelY - startY;

txtOutput.setText("Van " + start + " naar " + doel
        + " | dx: " + verschilX + ", dy: " + verschilY);
```