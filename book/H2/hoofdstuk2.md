# Invoer, uitvoer en testen

In dit hoofdstuk bouw je verder op variabelen, waarden toekennen en printen. Je leert hoe iemand informatie in een Java-programma invoert, hoe je controleert of de uitvoer klopt en hoe je fouten onderzoekt.

We gebruiken steeds dezelfde werkwijze:

**verwachten → uitvoeren → vergelijken → onderzoeken → verbeteren**

We beginnen met het gewenste gedrag van een programma. Daarna maken we een programma dat invoer leest. Met tests vergelijken we de gewenste uitvoer met wat de code voorspelt en wat er werkelijk gebeurt.

## Dit hoofdstuk bevat

1. [Een programma als black box](blackbox.md)  
   Je beschrijft eerst welke invoer een programma krijgt en welke uitvoer je verwacht. Je rekent de verwachte uitkomst uit, zonder al naar code te kijken.

2. [Tekst invoeren via de console](input.md)  
   Je leest een regel tekst met `Scanner` en gebruikt die bijvoorbeeld om een speler te begroeten.

3. [Getallen invoeren en gebruiken](input_getallen.md)  
   Je leest een geheel getal of kommagetal en gebruikt dat in een berekening met de PuntenApp.

4. [Testen met voorbeelden](testen.md)  
   Je voert tests uit, vergelijkt de werkelijke uitvoer met de gewenste uitvoer en koppelt code aan gedrag.

5. [Fouten opsporen met debug-prints](debuggen.md)  
   Je gebruikt tijdelijke prints om te onderzoeken waar een programma afwijkt van wat je verwacht.

6. [Vergelijkingen en booleans](booleaans_basis.md)  
   Je zet een concrete ja/nee-vraag om in een vergelijking die `true` of `false` oplevert.

7. [Toepassen: haal je het doel?](oefeningen_week2.md)  
   Je test en verbetert een programma dat controleert of een speler het doel heeft gehaald.

## De terugkerende PuntenApp

In de eerste pagina’s beschrijf en bouw je stap voor stap een programma dat een naam leest, punten invoert en één bonuspunt optelt. Je gebruikt diezelfde app om te testen en fouten te onderzoeken. In de booleanles vervang je de bonusberekening door een doelcheck op de **ingevoerde punten, zonder bonus**.

