# Een programma als black box

**Hoofdvraag:** wat moet er in het programma gaan, en wat moet eruit komen?

Als je een programma ontwerpt, hoef je niet meteen te weten hoe je het programmeert. Begin met het gewenste gedrag. Een **black box** is een systeem waarvan je de binnenkant nog niet bekijkt. Je geeft invoer en beschrijft welke uitvoer je verwacht.

```{figure} ../../figures/blackbox.jpg
---
width: 50%
align: center
---
Je ziet de invoer (input) en de uitvoer (output). Wat er binnenin de black box gebeurt, hoef je nog niet te weten.
```

## Een programma voor bonuspunten

We willen een programma maken dat **één bonuspunt bij een ingevoerde score optelt**. De gebruiker voert de oorspronkelijke score in. Het programma telt er één bij op en toont de nieuwe score.

Vul eerst zelf de verwachte uitvoer in. Kijk nog niet naar Java-code.

| Invoer: oorspronkelijke score | Verwachte uitvoer: score met één bonuspunt |
|---:|---:|
| 0 | |
| 2 | |
| 11 | |

De drie onderdelen zijn:

- **Invoer:** de oorspronkelijke score.
- **Verwerking:** één punt erbij optellen.
- **Uitvoer:** de nieuwe score.

De tabel legt vast wat het programma moet doen. Later gebruik je dezelfde voorbeelden om de code te testen. Verschillende programma’s kunnen hetzelfde gewenste gedrag opleveren.

## Denk na

```{raw} html
<details>
  <summary>Waarom is het handig om het gewenste gedrag vast te leggen vóór je code schrijft?</summary>
  <p><strong>Mogelijk antwoord:</strong> Je weet vooraf wat het programma moet doen. Daardoor kun je gerichter programmeren en later controleren of het resultaat klopt.</p>
</details>

<details>
  <summary>Hoe helpt de tabel je straks bij het testen?</summary>
  <p><strong>Mogelijk antwoord:</strong> Je voert de voorbeelden in en vergelijkt de uitvoer van het programma met de waarden die je verwachtte.</p>
</details>
```

<details>
  <summary>Antwoordvoorbeeld voor de tabel</summary>
  <p>Bij invoer 0 hoort 1, bij invoer 2 hoort 3 en bij invoer 11 hoort 12.</p>
</details>

## Verder

Je weet nu welke invoer het programma nodig heeft en welke uitvoer je verwacht. Nu zorgen we dat een gebruiker die invoer in de console kan typen: ga verder naar [Tekst invoeren via de console](input.md).
