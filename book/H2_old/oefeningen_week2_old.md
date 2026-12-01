# Oefening: het kleinste van drie getallen

In deze eindopdracht bouw je het programma uit de eerdere onderdelen verder uit. Eerst voorspel je de uitvoer. Daarna voeg je gebruikersinvoer toe en breid je de vertakking uit.

Je maakt één programma: `KleinsteGetal.java`, met de klasse `KleinsteGetal`.

## Inhoud

1. [Deel 1: stel een invoer-uitvoertabel op](#deel-1-stel-een-invoer-uitvoertabel-op)
2. [Beginprogramma](#beginprogramma)
3. [Deel 2: lees drie getallen in](#deel-2-lees-drie-getallen-in)
4. [Deel 3: breid de vertakking uit](#deel-3-breid-de-vertakking-uit)
5. [Bonus: print ook het op één na kleinste getal](#bonus-print-ook-het-op-één-na-kleinste-getal)
6. [Afronden](#afronden)
7. [Antwoordblad](#antwoordblad)

## Deel 1: stel een invoer-uitvoertabel op

Voor je de code aanpast, voorspel je wat het programma moet printen. Vul in elke rij de **kleinste waarde** in. Schrijf alleen de verwachte eindwaarde op.

| `getal1` | `getal2` | `getal3` | Verwachte uitvoer |
|---:|---:|---:|---:|
| 5 | 8 | 12 | |
| 8 | 5 | 12 | |
| 8 | 12 | 5 | |
| 5 | 5 | 12 | |
| 12 | 5 | 5 | |
| 4 | 4 | 4 | |
| -3 | 2 | 8 | |
| 5 | 0 | -2 | |
| 0 | -4 | -2 | |

Denk bij het invullen aan deze vragen:

- Wat gebeurt er als twee of drie getallen gelijk zijn?
- Wat is de kleinste waarde als getallen negatief zijn of als er nul tussen staat?

Bewaar deze tabel. Na het testen vul je ook de kolommen **Werkelijke uitvoer** in.

## Beginprogramma

Maak in Eclipse het bestand `KleinsteGetal.java` en de klasse `KleinsteGetal`. Als Eclipse bovenaan al een `package`-regel heeft toegevoegd, laat je die staan.

Begin met het programma uit de eerdere onderdelen. Het gebruikt twee **vaste waarden** en print de kleinste van die twee.

```java
public class KleinsteGetal {
    public static void main(String[] args) {
        int getal1 = 5;
        int getal2 = 8;

        if (getal1 < getal2) {
            System.out.println(getal1);
        } else {
            System.out.println(getal2);
        }
    }
}
```

Sla het bestand op en voer het uit. De uitvoer is `5`. Voeg nog geen derde getal of gebruikersinvoer toe voordat je aan het volgende deel begint.

## Deel 2: lees drie getallen in

Pas nu het programma aan zodat de gebruiker drie gehele getallen kan invoeren. De bestaande vertakking gebruikt in deze tussenstap nog maar `getal1` en `getal2`; `getal3` wordt nog niet gebruikt om de kleinste waarde te bepalen.

1. Voeg boven de klasse de import voor `Scanner` toe. Laat een eventuele `package`-regel daarboven staan.
2. Maak in `main` één Scanner met de naam `scanner`.
3. Vervang de twee vaste toekenningen door vragen en `scanner.nextInt()`-aanroepen.
4. Voeg een vraag en een `scanner.nextInt()` voor `getal3` toe.
5. Controleer tijdelijk of je drie getallen goed worden ingelezen door ze te printen. Verwijder die tijdelijke controleprints weer.

Gebruik deze regels als voorbeeld voor de invoer van `getal1` en `getal2`; voeg zelf de derde invoerregel toe:

```java
Scanner scanner = new Scanner(System.in);

System.out.print("Eerste getal: ");
int getal1 = scanner.nextInt();

System.out.print("Tweede getal: ");
int getal2 = scanner.nextInt();
```

De uiteindelijke variabelen moeten `getal1`, `getal2` en `getal3` heten. Voer het programma uit en controleer dat het om drie ingevoerde getallen vraagt. Het is normaal dat de uitkomst in deze tussenstap alleen afhangt van de eerste twee getallen.

## Deel 3: breid de vertakking uit

Pas de `if-else` zo aan dat het programma de kleinste van **alle drie** de ingevoerde getallen print.

- Denk na over welke vergelijkingen je nodig hebt om de drie waarden te vergelijken.
- Gebruik `if-else`-vertakkingen. Je mag vertakkingen in elkaar zetten, zoals in `booleaans_basis.md`.
- Houd rekening met gelijke waarden. De kleinste waarde moet ook dan maar één keer worden geprint.
- Gebruik geen `Math.min`, sorteerfunctie, `&&` of `||` als vervanging voor de vertakkingen.
- Laat tijdelijke controleprints weg uit je eindversie.

Voer het programma uit met alle rijen uit je invoer-uitvoertabel. Vul per test de werkelijke uitvoer en **Klopt het?** in.

| `getal1` | `getal2` | `getal3` | Verwachte uitvoer | Werkelijke uitvoer |
|---:|---:|---:|---:|---:|
| 5 | 8 | 12 | | |
| 8 | 5 | 12 | | |
| 8 | 12 | 5 | | |
| 5 | 5 | 12 | | |
| 12 | 5 | 5 | | |
| 4 | 4 | 4 | | |
| -3 | 2 | 8 | | |
| 5 | 0 | -2 | | |
| 0 | -4 | -2 | | |

Gaat een test niet goed? Noteer wat je verwachtte en wat er werkelijk gebeurde. Zoek de oorzaak en pas je code aan. Voer daarna **alle** tests opnieuw uit.

## Bonus: print ook het op één na kleinste getal

Breid je programma uit zodat het naast het kleinste getal ook het **op één na kleinste getal** print.

**Dubbele waarden tellen mee.** Bij de getallen `2`, `2` en `7` is het kleinste getal `2` en het op één na kleinste getal ook `2`.

Vul voordat je de bonus programmeert de verwachte tweede waarde in.

| `getal1` | `getal2` | `getal3` | Verwacht op één na kleinste |
|---:|---:|---:|---:|
| 1 | 4 | 7 | |
| 4 | 1 | 7 | |
| 4 | 7 | 1 | |
| 2 | 2 | 7 | |
| 2 | 7 | 2 | |
| 7 | 2 | 2 | |
| -3 | 2 | 8 | |
| 5 | 0 | -2 | |
| 4 | 4 | 4 | |

Test ook de bonus. Als je bonus niet lukt, maak je eerst de opdracht voor de kleinste waarde goed af.

## Afronden

Controleer voor je inlevert:

- [ ] De klasse en het bestand heten `KleinsteGetal` en `KleinsteGetal.java`.
- [ ] Het programma leest drie gehele getallen in met `Scanner`.
- [ ] De vertakkingen bepalen de kleinste van alle drie de getallen.
- [ ] De uitvoer is bij gelijke getallen ook correct.
- [ ] Je hebt alle testgevallen uitgevoerd en de resultaten genoteerd.
- [ ] Tijdelijke controleprints zijn verwijderd.
- [ ] Als je de bonus hebt gemaakt, heb je ook die testgevallen gecontroleerd.
- [ ] Je kunt uitleggen welke vergelijkingen je vertakking gebruikt.

Lever je `.java`-bestand in volgens de afspraak van je docent.

## Antwoordblad

> Probeer de opdracht eerst zelf. Open dit antwoordblad pas nadat je de testtabellen hebt ingevuld.

```{raw} html
<details>
  <summary>Antwoorden voor de invoer-uitvoertabel</summary>

  <table>
    <thead><tr><th>getal1</th><th>getal2</th><th>getal3</th><th>Kleinste waarde</th></tr></thead>
    <tbody>
      <tr><td>5</td><td>8</td><td>12</td><td>5</td></tr>
      <tr><td>8</td><td>5</td><td>12</td><td>5</td></tr>
      <tr><td>8</td><td>12</td><td>5</td><td>5</td></tr>
      <tr><td>5</td><td>5</td><td>12</td><td>5</td></tr>
      <tr><td>12</td><td>5</td><td>5</td><td>5</td></tr>
      <tr><td>4</td><td>4</td><td>4</td><td>4</td></tr>
      <tr><td>-3</td><td>2</td><td>8</td><td>-3</td></tr>
      <tr><td>5</td><td>0</td><td>-2</td><td>-2</td></tr>
      <tr><td>0</td><td>-4</td><td>-2</td><td>-4</td></tr>
    </tbody>
  </table>
</details>

<details>
  <summary>Antwoorden voor de bonus</summary>

  <table>
    <thead><tr><th>getal1</th><th>getal2</th><th>getal3</th><th>Op één na kleinste waarde</th></tr></thead>
    <tbody>
      <tr><td>1</td><td>4</td><td>7</td><td>4</td></tr>
      <tr><td>4</td><td>1</td><td>7</td><td>4</td></tr>
      <tr><td>4</td><td>7</td><td>1</td><td>4</td></tr>
      <tr><td>2</td><td>2</td><td>7</td><td>2</td></tr>
      <tr><td>2</td><td>7</td><td>2</td><td>2</td></tr>
      <tr><td>7</td><td>2</td><td>2</td><td>2</td></tr>
      <tr><td>-3</td><td>2</td><td>8</td><td>2</td></tr>
      <tr><td>5</td><td>0</td><td>-2</td><td>0</td></tr>
      <tr><td>4</td><td>4</td><td>4</td><td>4</td></tr>
    </tbody>
  </table>

  <p>Bij drie gelijke getallen tellen de waarden op positie één en twee als de kleinste en op één na kleinste.</p>
</details>
```