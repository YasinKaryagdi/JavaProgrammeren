# Booleans en keuzes met if-else

In [het vorige onderdeel](input.md) liet je de gebruiker twee getallen invoeren. De `if-else` bepaalde welke waarde werd geprint.

Nu onderzoeken we hoe die keuze werkt. De vergelijking `getal1 < getal2` levert geen getal op, maar **`true` of `false`**: waar of onwaar.

## Inhoud

1. [Een boolean: waar of onwaar](#een-boolean-waar-of-onwaar)
2. [Waarden vergelijken](#waarden-vergelijken)
3. [Een vergelijking opslaan en printen](#een-vergelijking-opslaan-en-printen)
4. [Een keuze maken met if-else](#een-keuze-maken-met-if-else)
5. [De vergelijking rechtstreeks gebruiken](#de-vergelijking-rechtstreeks-gebruiken)
6. [Een vertakking binnen een vertakking](#een-vertakking-binnen-een-vertakking)
<!-- 7. [Zelf proberen](#zelf-proberen) -->
7. [Onthouden](#onthouden)
8. [Antwoorden en uitleg](#antwoorden-en-uitleg)

## Een boolean: waar of onwaar

Een variabele van het type **`boolean`** heeft één van twee waarden:

- `true`: waar;
- `false`: onwaar.

Een vergelijking kan zo’n waarde opleveren. Bij `getal1 = 5` en `getal2 = 8` is `getal1 < getal2` bijvoorbeeld `true`, omdat `5` kleiner is dan `8`.

> **Let op:** `true` en `false` zijn speciale Java-waarden. Schrijf ze met kleine letters en **zonder aanhalingstekens**. `"true"` is tekst, geen boolean.

## Waarden vergelijken

Een vergelijking stelt een vraag over twee waarden. Java bepaalt of het antwoord `true` of `false` is.

Voor deze tabel gebruiken we `getal1 = 5` en `getal2 = 8`.

| Operator | Betekenis | Voorbeeld | Uitkomst |
|---|---|---|---|
| `==` | is gelijk aan | `getal1 == getal2` | `false` |
| `!=` | is niet gelijk aan | `getal1 != getal2` | `true` |
| `<` | is kleiner dan | `getal1 < getal2` | `true` |
| `>` | is groter dan | `getal1 > getal2` | `false` |
| `<=` | is kleiner dan of gelijk aan | `getal1 <= getal2` | `true` |
| `>=` | is groter dan of gelijk aan | `getal1 >= getal2` | `false` |

> **Let op:** Wij vergelijken variabelen van type `int`, maar je kan ook variabelen van andere typen met elkaar vergelijken.

### Let op: `=` is niet hetzelfde als `==`

- Met `=` ken je een waarde toe aan een variabele.
- Met `==` vergelijk je twee waarden.

```java
boolean getallenZijnGelijk = getal1 == getal2;
```

In deze regel gebeurt **eerst de vergelijking rechts van `=`.** Bij `5` en `8` is de uitkomst `false`. Die waarde wordt opgeslagen in `getallenZijnGelijk`.

## Een vergelijking opslaan en printen

Werk verder in `KleinsteGetal.java`, met de gebruikersinvoer uit [het vorige onderdeel](input.md#het-complete-programma).

Voeg deze regels toe **na het inlezen van `getal2` en vóór de bestaande `if-else`**:

```java
boolean eersteIsKleiner = getal1 < getal2;
System.out.println("Eerste getal kleiner: " + eersteIsKleiner); // tijdelijke printregel
```

De vergelijking wordt opgeslagen in `eersteIsKleiner`. Met de printregel maak je de waarde zichtbaar in de variabele. 

Bij invoer `5` en `8` verschijnt deze melding:

```text
Eerste getal kleiner: true
```

De variabele `eersteIsKleiner` **bevat niet de kleinste waarde**. Ze bevat het antwoord op de vraag: ‘Is het eerste getal kleiner dan het tweede?’

## Een keuze maken met if-else

Een `if-else` gebruikt een boolean om te kiezen welke code wordt uitgevoerd:

- Is de voorwaarde `true`? Dan wordt de **if-tak** uitgevoerd.
- Is de voorwaarde `false`? Dan wordt de **else-tak** uitgevoerd.

Vervang de bestaande `if-else` door dit fragment. Laat de booleanvariabele en tijdelijke printregel erboven staan:

```java
if (eersteIsKleiner) {
    // Dit is de code in de if-tak.
    System.out.println(getal1);
} else {
    // Dit is de code in de else-tak.
    System.out.println(getal2);
}
```

Er wordt precies één tak uitgevoerd. Daarna gaat het programma verder met eventuele code na de hele vertakking.

Bij invoer `5` en `8` verschijnen na de vragen:

```text
Eerste getal kleiner: true
5
```

Bij invoer `8` en `5` verschijnen:

```text
Eerste getal kleiner: false
5
```

De tijdelijke printregel helpt je om de keuze te onderzoeken. De **laatste regel** blijft de kleinste waarde. Verwijder de tijdelijke printregel zodra je de vergelijking begrijpt.

### Haakjes, accolades en inspringing

- De voorwaarde van de tak zetten we in de ronde haakjes `(` en `)`. Deze staat gelijk na de `if`.
- De accolades `{` en `}` geven aan welke regels bij een tak horen.
- Spring de code binnen een tak in met spaties of een tab. Zo zie je makkelijker welke regels bij elkaar horen.


## De vergelijking rechtstreeks gebruiken

Een vergelijking levert zelf al een boolean op. Daarom mag die rechtstreeks tussen de haakjes van `if` staan.

Vervang `if (eersteIsKleiner)` door `if (getal1 < getal2)`. De printregels blijven hetzelfde:

```java
if (getal1 < getal2) {
    System.out.println(getal1);
} else {
    System.out.println(getal2);
}
```

Dit is de schrijfwijze uit ons oorspronkelijke programma. Voor de keuze heeft deze code hetzelfde effect als `if (eersteIsKleiner)`.

Een aparte booleanvariabele is dus **niet verplicht**. Ze kan wel helpen om de voorwaarde een duidelijke naam te geven of de uitkomst te onderzoeken.

Als je de vergelijking rechtstreeks gebruikt, kun je de regel met `boolean eersteIsKleiner` verwijderen. Verwijder ook de tijdelijke printregel als die er nog staat.

## Een vertakking binnen een vertakking

Soms wil je binnen een gekozen tak nog een keuze maken. Dat heet een **geneste vertakking**.

In dit voorbeeld onderscheiden we drie situaties:

1. De getallen zijn gelijk.
2. Het eerste getal is kleiner.
3. Het tweede getal is kleiner.

De buitenste vergelijking is `getal1 <= getal2`. Als die `true` is, weten we nog niet of het eerste getal kleiner is óf dat de getallen gelijk zijn. Daarom vergelijken we binnen die tak nog een keer.

Vervang alleen de bestaande `if-else` door dit fragment:

```java
if (getal1 <= getal2) {
    if (getal1 == getal2) {
        System.out.println("De getallen zijn gelijk.");
    } else {
        System.out.println("Het eerste getal is kleiner.");
    }

    System.out.println(getal1);
} else {
    System.out.println("Het tweede getal is kleiner.");
    System.out.println(getal2);
}
```

De tekstmeldingen laten zien welke tak wordt uitgevoerd. De kleinste waarde wordt nog steeds één keer geprint, op de laatste regel.

### Welke else hoort bij welke if?

- De **binnenste `else`** hoort bij `if (getal1 == getal2)`.
- De **buitenste `else`** hoort bij `if (getal1 <= getal2)`.

De accolades laten zien waar elk blok eindigt. De **inspringingen** helpen je die structuur te lezen.

### Volg de keuzes

Bij invoer `5` en `8`:

1. `getal1 <= getal2` is `true`: het programma gaat de buitenste if-tak in.
2. `getal1 == getal2` is `false`: het voert de binnenste else-tak uit.
3. Het print de melding `Het eerste getal is kleiner.`
4. Na de binnenste vertakking print het `getal1`, dus `5`.

Bij invoer `8` en `5` is de buitenste voorwaarde `false`. Het programma gaat direct naar de buitenste else-tak. **De binnenste vergelijking wordt dan niet uitgevoerd.**

<!-- ## Zelf proberen

### 1. Onderzoek de geneste vertakking

Gebruik de geneste versie hierboven. Deze drie invoerparen staan al in je black-boxtabel, maar nu onderzoek je ook **de voorwaarden, takken en melding**.

Vul vóór het uitvoeren alleen de twee kolommen met **Verwachte** in.

- Noteer bij de voorwaarden eerst de buitenste en daarna de binnenste uitkomst. Schrijf ‘niet uitgevoerd’ als de binnenste vergelijking niet wordt bereikt.
- Noteer bij de takken welke tak of takken worden gekozen en welke tekstmelding je verwacht.

| Invoer: `getal1`, `getal2` | Verwachte voorwaarden | Verwachte takken en melding | Werkelijke takken en melding | Klopt het? |
|---|---|---|---|:---:|
| `5, 8` | | | | |
| `8, 5` | | | | |
| `6, 6` | | | | |

Voer daarna elk testgeval uit. Controleer de melding, volg de gekozen takken in de code en vul de laatste twee kolommen aan.

Vergelijk de **geprinte eindwaarde** met de **Werkelijke uitvoer** in je [black-boxtabel](blackbox.md#voorspel-de-uitvoer). Laat die bestaande tabel staan; je hoeft de eindwaarden niet opnieuw te noteren.

Wijs tot slot aan bij welke `if` iedere `else` hoort. Gebruik de accolades om je antwoord te controleren.

### 2. Onderzoek `<` en `<=` bij gelijke waarden

Ga terug naar de [enkele vertakking met de rechtstreekse vergelijking](#de-vergelijking-rechtstreeks-gebruiken). Gebruik dus niet de geneste versie voor dit onderzoek.

Voer `6` en `6` in.

1. Welke tak kiest `if (getal1 < getal2)`?
2. Voorspel wat er verandert als je alleen `<` vervangt door `<=`: verandert de gekozen tak? Verandert ook de geprinte waarde?
3. Pas de vergelijking aan, voer het programma opnieuw uit en controleer je voorspelling. -->

## Onthouden

- Een `boolean` heeft de waarde `true` of `false`.
- Een vergelijking levert een boolean op.
- `=` kent een waarde toe, terwijl `==` vergelijkt waarden.
- Een `if-else` voert maar een van twee takken uit.
- De voorwaarde mag een booleanvariabele of een vergelijking zijn.
- Bij `<` kan de else-tak ook betekenen dat de waarden gelijk zijn.
- Een geneste vertakking staat binnen een andere tak. Ze wordt alleen bereikt als die buitenste tak wordt gekozen.
- Accolades begrenzen de blokken.
- Inspringing maakt de structuur zichtbaar.

## Antwoorden en uitleg

Probeer de opdrachten eerst zelf. Klap daarna de antwoorden open.

```{raw} html
<details>
  <summary>1. Onderzoek de geneste vertakking</summary>

  <ul>
    <li><strong>5 en 8:</strong> de buitenste voorwaarde is <code>true</code>, de binnenste is <code>false</code>. Het programma kiest de buitenste if-tak en de binnenste else-tak. Melding: ‘Het eerste getal is kleiner.’ Eindwaarde: <code>5</code>.</li>
    <li><strong>8 en 5:</strong> de buitenste voorwaarde is <code>false</code>. De binnenste vergelijking wordt niet uitgevoerd. Het programma kiest de buitenste else-tak. Melding: ‘Het tweede getal is kleiner.’ Eindwaarde: <code>5</code>.</li>
    <li><strong>6 en 6:</strong> de buitenste en binnenste voorwaarde zijn allebei <code>true</code>. Het programma kiest de buitenste if-tak en de binnenste if-tak. Melding: ‘De getallen zijn gelijk.’ Eindwaarde: <code>6</code>.</li>
  </ul>

  <p>De binnenste <code>else</code> hoort bij <code>if (getal1 == getal2)</code>. De buitenste <code>else</code> hoort bij <code>if (getal1 &lt;= getal2)</code>.</p>
</details>

<details>
  <summary>2. Onderzoek &lt; en &lt;= bij gelijke waarden</summary>

  <p>Bij twee keer <code>6</code> is <code>getal1 &lt; getal2</code> onwaar. De enkele vertakking kiest daarom de else-tak en print <code>getal2</code>.</p>

  <p>Met <code>getal1 &lt;= getal2</code> is de voorwaarde waar. Het programma kiest dan de if-tak en print <code>getal1</code>.</p>

  <p><strong>De gekozen tak verandert, maar de geprinte waarde blijft <code>6</code>, omdat beide variabelen dezelfde waarde hebben.</strong></p>
</details>
```

In [de eindopdracht](oefeningen_week2.md) breid je het programma uit naar drie ingevoerde getallen. Je gebruikt vergelijkingen en vertakkingen om de kleinste van die drie te bepalen.
