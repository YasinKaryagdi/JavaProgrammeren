# Een interface maken

Je maakt de interface van **schaakzetChecker**. De gebruiker typt een startvak en een doelvak in, bijvoorbeeld `a2` en `a3`. Daarna kan de gebruiker op een knop klikken.

We maken het venster met **WindowBuilder** in Eclipse. Eerst bouwen en testen we de interface. Op de volgende pagina voegen we de knopcode toe.

## Inhoud

1. Een Java Project aanmaken
2. Een JFrame aanmaken
3. De layout kiezen
4. Componenten plaatsen
5. Namen en teksten aanpassen
6. De startsituatie instellen
7. De interface testen
8. Afkijkhulp

## Een Java Project aanmaken

1. Open Eclipse.
2. Kies **File → New → Java Project**.
3. Geef het project de naam `schaakzetChecker`.
4. Gebruik de JRE en projectinstellingen die je docent voor jullie Eclipse-installatie heeft aangegeven.
5. Rond het aanmaken af met **Finish**.

Het project verschijnt in de Package Explorer.

## Een JFrame aanmaken

Een **JFrame** is het venster van je app.

1. Selecteer de map `src` binnen je project, of het package waarin je werkt.
2. Kies **File → New → Other**.
3. Open **WindowBuilder → Swing Designer → JFrame**.
4. Geef het JFrame de naam `schaakzetChecker`.
5. Klik op **Finish**.

Je werkt nu in het bestand `schaakzetChecker.java`. Laat een eventuele `package`-regel bovenaan staan.

> Zie je WindowBuilder niet staan? Dan is het mogelijk nog niet geïnstalleerd. Kijk nog eens naar de [installatie-instructie](../extra/installatie.md) en zorg ervoor dat je de Windowbuilder hebt toegevoegd.

Onderaan de editor staan de tabbladen **Source** en **Design**:

- in **Design** bouw je de interface;
- in **Source** bekijk en bewerk je de Java-code.

Als je componenten plaatst, maakt WindowBuilder daar automatisch Java-code voor. Je hoeft die code nu nog niet volledig te begrijpen.

## De layout kiezen

Voordat je componenten plaatst, kies je een layout. Een **layout** bepaalt hoe componenten in een venster worden geplaatst.

1. Open het tabblad **Design**.
2. Selecteer het achtergrondpaneel van het venster: de `contentPane`.
3. Kies **Absolute Layout**.

Met Absolute Layout kun je componenten zelf neerzetten en groter of kleiner maken. We gebruiken deze layout voor onze eerste apps.

## Componenten plaatsen

Plaats vanuit het componentenpalet:

- drie labels: **JLabel**;
- drie tekstvelden: **JTextField**;
- een knop: **JButton**.

Gebruik de labels voor de titel en voor uitleg bij de twee invoervelden. Plaats de knop onder de invoervelden. Zet het uitvoerveld daaronder en maak het ruim genoeg voor de melding.

## Namen en teksten aanpassen

Selecteer een component. In **Properties** (linksonderen) kun je onder andere de tekst, afmetingen en variabelenaam aanpassen.

Gebruik deze namen en beginteksten:

| Component | Variabelenaam | Zichtbare tekst / begininhoud |
|---|---|---|
| `JLabel` | `lblTitel` | `schaakzetChecker` |
| `JLabel` | `lblStart` | `Startvak` |
| `JTextField` | `txtStart` | Leeg |
| `JLabel` | `lblDoel` | `Doelvak` |
| `JTextField` | `txtDoel` | Leeg |
| `JButton` | `btnControleer` | `Controleer` |
| `JTextField` | `txtOutput` | `Voer een startvak en een doelvak in.` |

### Naam en tekst zijn verschillend

Bij de knop zijn dit twee verschillende eigenschappen:

- **variabelenaam:** `btnControleer` — deze gebruiken we in de Java-code;
- **zichtbare tekst:** `Controleer` — deze ziet de gebruiker.

Wijzig de variabelenaam via de daarvoor bedoelde eigenschap, bijvoorbeeld **Variable**. Alleen een eventuele property **name** aanpassen hoeft de variabelenaam in de code niet te veranderen. Controleer daarom in Source of de afgesproken naam wordt gebruikt.

Let op hoofdletters en kleine letters. `txtStart` en `txtstart` zijn voor Java verschillende namen.

### Onze naamafspraken

Vanaf dit hoofdstuk gebruiken we:

- `lbl` voor een label;
- `txt` voor een tekstveld;
- `btn` voor een knop.

In eerdere voorbeelden kun je namen als `invoerVeld` en `verplaatsButton` tegenkomen. Die zijn ook geldig. Wij gebruiken nu de voorvoegsels om de componenten gemakkelijk te herkennen.

## De startsituatie instellen

Stel via Properties de volgende beginsituatie in:

1. De titel van het venster is `schaakzetChecker`.
2. `txtStart` en `txtDoel` zijn leeg.
3. `txtOutput` bevat `Voer een startvak en een doelvak in.`
4. Bij `txtOutput` staat **editable** op `false`.
5. De sluitactie van het JFrame staat op **EXIT_ON_CLOSE**.

Met `editable = false` kan de gebruiker niet in het uitvoerveld typen. Je programma kan de tekst straks wel aanpassen.

Controleer ook de opmaak:

- de labels staan naast de juiste invoervelden;
- componenten zijn netjes uitgelijnd;
- alle tekst is leesbaar;
- het uitvoerveld is breed genoeg.

Voor deze oefening is een venster van ongeveer 1000 pixels breed handig. Controleer zelf of de tekst op jouw scherm volledig zichtbaar is.

## De interface testen

1. Sla je bestand op.
2. Kies **Run → Run**, of druk op **Ctrl + F11**.
3. Kies zo nodig **Java Application**.
4. Typ `a2` in het startveld en `a3` in het doelveld.
5. Klik op **Controleer**.

Er verandert nog niets in het uitvoerveld. Dat is normaal: we hebben de componenten geplaatst, maar nog niet aangegeven wat de knop moet doen.

### Controleer

- [ ] Alle componenten staan in beeld.
- [ ] Ik kan in beide invoervelden typen.
- [ ] Ik kan niet zelf in het uitvoerveld typen.
- [ ] De begintekst en venstertitel kloppen.
- [ ] De componenten hebben de afgesproken variabelenamen.
- [ ] De app sluit als ik het venster sluit.

Sluit de app voordat je verderwerkt in Eclipse.

Ga verder met [Een knop laten reageren](knop_laten_reageren.md).

## Afkijkhulp

### Het uitvoerveld niet-bewerkbaar maken

Je kunt dit via de property **editable** instellen. De bijbehorende Java-instructie is:

```java
txtOutput.setEditable(false);
```

Deze regel hoort bij de opbouw van het venster, nadat het uitvoerveld is aangemaakt. Voeg hem niet nog eens toe als WindowBuilder hem al heeft gemaakt.

### Een componentnaam wordt niet herkend

Gebruik deze hulp als je op de volgende pagina in de knopcode bijvoorbeeld `txtStart cannot be resolved` krijgt.

1. Controleer de spelling en hoofdletters.
2. Controleer in Source of het tekstveld echt `txtStart` heet.
3. Controleer of de knopcode bij de juiste knop staat.
4. Maak het tekstveld zo nodig beschikbaar als een **field** van de klasse. WindowBuilder heeft daarvoor vaak een optie als **Convert local to field**.

Een field herken je aan een declaratie binnen de klasse, maar buiten de methoden:

```java
private JTextField txtStart;
```

Binnen de code die het venster opbouwt, wordt dat tekstveld vervolgens aangemaakt:

```java
txtStart = new JTextField();
```

Maak niet zomaar een tweede tekstveld met dezelfde naam. Laat je docent meekijken als je niet zeker weet welke declaratie moet worden aangepast.