# Opdracht: De verplaatsApp

Je maakt je eerste interface: een app met twee tekstvelden en een knop.

De gebruiker typt tekst in het invoerveld. Na een klik op **Verplaats** verschijnt die tekst in het uitvoerveld en wordt het invoerveld leeggemaakt.

Dit is dezelfde invoer–verwerking–uitvoer die je al kent, maar nu via een venster.

## Inhoud

1. Wat ga je leren?
2. Maak de app met de PDF
3. Begrijp de knopcode
4. Afronden

## Wat ga je leren?

Na deze opdracht kun je:

- een JFrame aanmaken.
- in Design tekstvelden en een knop plaatsen.
- componenten betekenisvolle namen geven.
- een event-handler aan een knop koppelen.
- tekst lezen, tonen en een veld leegmaken.

Je gebruikt deze componentnamen:

| Component | Variabelenaam |
|---|---|
| Invoerveld | `invoerVeld` |
| Uitvoerveld | `uitvoerVeld` |
| Knop | `verplaatsButton` |

De variabelenaam is de naam die je in de code gebruikt. De zichtbare tekst op de knop is `Verplaats`.


## Maak de app met de PDF

Doorloop de stappen in de onderstaande PDF.

```{raw} html
<iframe src="../bestanden/Java1-verplaatsApp.pdf" width="100%" height="700px"></iframe>
```


## Begrijp de knopcode

Deze code komt **binnen `actionPerformed`** van de verplaatsknop:

```java
// De tekst in het invoerVeld wordt verplaatst naar het uitvoerVeld.
String naam;
naam = invoerVeld.getText();
uitvoerVeld.setText(naam);
invoerVeld.setText("");
```

Beantwoord per regel:

1. Waarom heeft `naam` het type `String`?
2. Welke regel leest de invoer?
3. Welke regel toont de uitvoer?
4. Wat betekent `""` in de laatste regel? En wat zou er gebeuren als je het verandert naar `"kaas"`?
5. Wat is het verschil tussen code die bij het starten van het programma wordt uitgevoerd en code die bij een klik wordt uitgevoerd?

De eerste twee instructies kun je ook samen schrijven:

```java
String naam = invoerVeld.getText();
```
Vergelijk deze regel met de twee losse instructies. Welke twee stappen worden hier in een regel uitgevoerd?

Beide vormen geven hetzelfde resultaat. Gebruik de vorm die jij het duidelijkst vindt.


### Denk na

De knop heet `Verplaats`, maar de tekst wordt eerst gekopieerd naar het uitvoerveld en daarna uit het invoerveld gewist.

Wat verandert er als je deze regel weglaat?

```java
invoerVeld.setText("");
```

Voorspel het resultaat. Zet daarna `//` voor de regel (zodat deze regel niet wordt uitgevoerd) en voer het programma uit om je voorspelling te testen. Verwijder tot slot `//` om de oorspronkelijke werking te herstellen.

> Met `//` zetten we een regel in commentaar. Dat betekent dat de code op die regel niet wordt uitgevoerd.

## Afronden

- [ ] Mijn interface heeft twee tekstvelden en een knop.
- [ ] De componentnamen zijn betekenisvol en overal hetzelfde gespeld.
- [ ] De knop leest de huidige invoer.
- [ ] De tekst verschijnt in het uitvoerveld.
- [ ] Het invoerveld wordt daarna leeggemaakt.
- [ ] Ik heb ook een tweede klik zonder nieuwe invoer getest.
- [ ] Ik kan de knopcode uitleggen.

Laat je resultaat zien aan je docent. Lever daarna je .java bestand in op Itslearning.

Ga verder met [De NAWApp](nawapp.md).