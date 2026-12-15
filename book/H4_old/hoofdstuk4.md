# H4 Van console naar interface

Tot nu toe typte je invoer in de Console en verscheen de uitvoer daar ook. In dit hoofdstuk maak je een programma met een venster, invoervelden en een knop.

We bouwen stap voor stap aan **SchaakzetChecker**. Eerst laat je het programma de ingevoerde vakken tonen. Daarna zet je de vakken om naar getallen en controleer je of een toren deze beweging mag maken op een leeg schaakbord.

Je gebruikt de variabelen, berekeningen en vertakkingen die je al kent. Nieuw is hoe je programma met de gebruiker communiceert.

## Dit leer je

Na dit hoofdstuk kun je:

- een eenvoudige interface maken met labels, tekstvelden en een knop;
- componenten een duidelijke naam geven;
- invoer lezen met `getText()` en uitvoer tonen met `setText()`;
- uitleggen wanneer de code van een knop wordt uitgevoerd;
- met aangeboden code schaakvakken omzetten naar getallen;
- een torenbeweging controleren en je programma testen.

**Basisdoel voor de eerste GUI-les:** je interface werkt en een klik toont de ingevoerde start- en doelpositie. De coördinaten en torencontrole zijn de vervolgstappen. Je docent geeft aan hoe ver je deze les komt.

## Dit hoofdstuk bevat

1. [Van console naar interface](van_console_naar_interface.md)  
   Je onderzoekt wat verandert als invoer en uitvoer via een venster verlopen. Je leert wat een interface en een gebeurtenis zijn.

2. [Een interface maken](interface_maken.md)  
   Je maakt in WindowBuilder een venster met labels, tekstvelden en een knop. Je geeft de componenten de afgesproken namen.

3. [Een knop laten reageren](knop_laten_reageren.md)  
   Je leest tekst uit de invoervelden en toont die na een klik in het uitvoerveld. Je onderzoekt wat gebeurt bij een tweede klik.

4. [Schaakcoördinaten omzetten](schaakcoordinaten.md)  
   Je zet bijvoorbeeld `a2` om naar twee getallen. Daarna bereken je de verschillen tussen start en doel.

5. [Opdracht: controleer een torenbeweging](oefening_schaakzetchecker.md)  
   Je breidt je eigen programma uit met een controle, test verschillende bewegingen en levert je bestand in.

## Starten in Eclipse

Maak een Java Project met de naam `SchaakzetChecker`. Maak daarin een Swing-`JFrame` met dezelfde naam. De stappen staan bij [Een interface maken](interface_maken.md).

Werk het hele hoofdstuk verder in hetzelfde bestand: `SchaakzetChecker.java`.

> **Let op:** met visueel programmeren bedoelen we hier het ontwerpen van een interface. De berekeningen en keuzes schrijf je nog steeds in Java.
