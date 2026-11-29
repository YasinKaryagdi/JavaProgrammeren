# Black box: focus op invoer en uitvoer

Als je een programma ontwerpt, hoef je niet meteen te weten hoe je het gaat programmeren. Begin met de vraag: **wat gaat erin en wat moet eruit komen?**

## Inhoud

1. [Een programma als black box](#een-programma-als-black-box)
2. [Voorspel de uitvoer](#voorspel-de-uitvoer)
3. [Bekijk en gebruik het programma](#bekijk-en-gebruik-het-programma)
4. [Test het programma](#test-het-programma)
5. [Extra oefening: welke code past bij welke tabel?](#extra-oefening-welke-code-past-bij-welke-tabel)
6. [Denk na](#denk-na)
7. [Teststappen om te onthouden](#teststappen-om-te-onthouden)

## Een programma als black box

Een **black box** is een doos waar je niet in kunt kijken. Je ziet alleen wat erin gaat en wat eruit komt. Wat er binnenin gebeurt, is op dat moment niet belangrijk.

Zo kun je ook naar een programma kijken. Je beschrijft eerst de **invoer** en de gewenste **uitvoer**. De implementatie, oftewel de code die de invoer verwerkt, komt daarna.

```{figure} ../../figures/blackbox.jpg
---
width: 50%
align: center
---
Je ziet de invoer (input) en de uitvoer (output). Wat er binnenin de black box gebeurt, hoef je nog niet te weten.
```

In dit hoofdstuk werken we met een programma dat **de kleinste van twee gehele getallen print**.

- **Invoer:** twee gehele getallen.
- **Uitvoer:** de kleinste waarde, één keer geprint.
- **Bij gelijke getallen:** het programma print die gedeelde waarde één keer.

We gebruiken de namen `getal1` en `getal2` voor de twee getallen.

> **Nog geen gebruikersinvoer:** in de eerste versie staan de waarden vast in de code. Die waarden zijn de gegevens die het programma verwerkt. In het volgende onderdeel laat je de gebruiker de getallen typen.

## Voorspel de uitvoer

Vul eerst de verwachte uitvoer in. Bekijk de code nog niet.

| `getal1` | `getal2` | Verwachte uitvoer |
|---:|---:|---:|
| 5 | 8 | |
| 8 | 5 | |
| 6 | 6 | |
| -3 | 2 | |
| -2 | -7 | |
| 0 | 4 | |
| 4 | 0 | |
| 0 | 0 | |

Bespreek kort:

1. Waarom staan zowel `5, 8` als `8, 5` in de tabel?
2. Wat moet het programma doen als de getallen gelijk zijn?
3. Welke rijen testen het gedrag bij negatieve getallen en nul?

Bewaar je tabel. Je gebruikt die straks om het programma te testen.

De tabel beschrijft **wat** het programma moet doen. Je hoeft nog niet te weten **hoe** de code dat doet. Verschillende implementaties kunnen hetzelfde gedrag opleveren.

## Bekijk en gebruik het programma

Maak in Eclipse een klasse met de naam `KleinsteGetal`. De bestandsnaam moet `KleinsteGetal.java` zijn.

Gebruik deze code. Als Eclipse bovenaan al een `package`-regel heeft gezet, laat die dan boven de code staan.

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

Sla het bestand op en klik op **Run**. In de **Console** verschijnt:

```text
5
```

Je hoeft nog niet elk onderdeel van de code te begrijpen. Voor nu is dit genoeg:

- De eerste twee regels binnen `main` geven waarden aan `getal1` en `getal2`.
- De `if-else` kiest welke van de twee printregels wordt uitgevoerd.
- `System.out.println(...)` print de waarde tussen de haakjes.

Een `if-else` is een **vertakking**, geen lus: er wordt een keuze gemaakt, geen code herhaald. In het onderdeel over booleans leer je precies hoe die keuze werkt.

### Een methode als black box

Ook een methode kun je als black box gebruiken. In Java herken je een methodeaanroep aan de haakjes achter de naam.

Je gebruikt bijvoorbeeld al `System.out.println(...)`. Je geeft een waarde mee tussen de haakjes en Java laat die op het scherm zien. Je hoeft niet te weten hoe Java het afdrukken intern regelt om deze methode te kunnen gebruiken.

> Iets op het scherm laten zien is niet hetzelfde als een waarde teruggeven. `println()` print een waarde, maar geeft zelf geen resultaatwaarde terug.

## Test het programma

Bij **testen** vergelijk je de verwachte uitvoer met de **werkelijke uitvoer**: wat het programma echt laat zien.

Breid je tabel uit met twee kolommen. Neem je voorspellingen over; verander ze niet alleen omdat het programma iets anders print.

| `getal1` | `getal2` | Verwachte uitvoer | Werkelijke uitvoer | Klopt het? |
|---:|---:|---:|---:|---|
| 5 | 8 | | | |
| 8 | 5 | | | |
| 6 | 6 | | | |
| -3 | 2 | | | |
| -2 | -7 | | | |
| 0 | 4 | | | |
| 4 | 0 | | | |
| 0 | 0 | | | |

Werk voor elke rij zo:

1. Pas alleen de waarden bij `getal1` en `getal2` aan. Laat de rest van de code staan.
2. Sla het bestand op en voer het programma opnieuw uit.
3. Noteer de werkelijke uitvoer uit de Console.
4. Vergelijk die met je verwachting en vul **Klopt het?** in.

Bijvoorbeeld: voor de tweede rij verander je de toekenningen in:

```java
int getal1 = 8;
int getal2 = 5;
```

Je typt de getallen dus nog niet in de Console. Je verandert ze in de code en start het programma opnieuw.

### Waarom meerdere tests?

Een programma kan bij één invoer goed werken en bij een andere invoer een fout maken. Daarom test je verschillende situaties:

- het eerste getal is kleiner;
- het tweede getal is kleiner;
- de getallen zijn gelijk;
- er zijn negatieve getallen;
- een of beide getallen zijn nul.

**Eén geslaagde test bewijst niet dat het programma altijd goed werkt.**

Komt een uitkomst niet overeen met je verwachting? Controleer eerst je voorspelling en de waarden die je hebt ingesteld. Noteer daarna wat er anders is. Verderop leer je hoe je fouten gericht onderzoekt en herstelt.

### Zelf een test bedenken

Bedenk nog één invoerpaar dat niet in de tabel staat.

1. Noteer de getallen en de verwachte uitvoer voordat je het programma uitvoert.
2. Test je invoerpaar.
3. Voeg het resultaat toe aan je tabel.

## Extra oefening: welke code past bij welke tabel?

Deze extra oefening gebruikt andere rekenvoorbeelden. Je onderzoekt opnieuw welk gedrag bij welke code hoort.

Hieronder staan vier tabellen met invoer en uitvoer, en vier Java-codefragmenten. Sleep elk fragment naar de tabel waarvan alle voorbeelden bij het gedrag passen. Gebruik elk fragment precies één keer. Klik daarna op **Controleer**.

In de fragmenten is `invoer` een geheel getal. De berekende waarde wordt opgeslagen in `uitvoer`. Je hoeft de fragmenten niet over te typen.

> **Afkijkhulp:** `*` betekent vermenigvuldigen. `Math.pow(2, invoer)` berekent 2 tot de macht van `invoer`; `(int)` zet het resultaat om naar het type `int`. Je hoeft `Math.pow` en deze omzetting nog niet zelfstandig te kunnen gebruiken.

```{raw} html
<div id="blackbox-match" class="bb-widget">
  <style>
    #blackbox-match { font-family: system-ui, sans-serif; color: #172033; max-width: 1050px; margin: 1rem 0; }
    #blackbox-match * { box-sizing: border-box; }
    #blackbox-match .bb-intro { margin: 0 0 1rem; }
    #blackbox-match .bb-layout { display: grid; grid-template-columns: minmax(230px, .8fr) minmax(450px, 1.5fr); gap: 1rem; align-items: start; }
    #blackbox-match .bb-panel { border: 1px solid #cbd5e1; border-radius: 10px; padding: 1rem; background: #fff; }
    #blackbox-match h3 { font-size: 1.1rem; margin: 0 0 .75rem; }
    #blackbox-match .bb-program { border: 1px solid #94a3b8; border-radius: 8px; padding: .7rem; margin: .6rem 0; background: #f8fafc; cursor: grab; }
    #blackbox-match .bb-program:active { cursor: grabbing; }
    #blackbox-match pre { white-space: pre-wrap; margin: .35rem 0 0; font-size: .88rem; }
    #blackbox-match code { font-family: ui-monospace, SFMono-Regular, Consolas, monospace; }
    #blackbox-match .bb-tables { display: grid; grid-template-columns: repeat(2, minmax(190px, 1fr)); gap: .75rem; }
    #blackbox-match .bb-table-card { border: 1px solid #cbd5e1; border-radius: 8px; padding: .75rem; }
    #blackbox-match .bb-table-card h4 { margin: 0 0 .5rem; }
    #blackbox-match table { border-collapse: collapse; width: 100%; margin-bottom: .6rem; }
    #blackbox-match th, #blackbox-match td { text-align: center; border: 1px solid #cbd5e1; padding: .3rem; }
    #blackbox-match th { background: #f1f5f9; }
    #blackbox-match .bb-drop { min-height: 56px; border: 2px dashed #94a3b8; border-radius: 7px; padding: .55rem; background: #f8fafc; }
    #blackbox-match .bb-drop.bb-over { border-color: #2563eb; background: #eff6ff; }
    #blackbox-match .bb-drop-label { color: #475569; font-size: .9rem; }
    #blackbox-match .bb-assigned { font-weight: 600; }
    #blackbox-match .bb-assigned-code { overflow-x: auto; padding: .45rem; background: #f1f5f9; border-radius: 5px; }
    #blackbox-match button { border: 1px solid #64748b; border-radius: 6px; padding: .4rem .6rem; background: #fff; color: #172033; cursor: pointer; }
    #blackbox-match button:hover { background: #f1f5f9; }
    #blackbox-match .bb-remove { display: block; margin-top: .45rem; font-size: .85rem; }
    #blackbox-match .bb-actions { display: flex; gap: .6rem; margin-top: 1rem; flex-wrap: wrap; }
    #blackbox-match .bb-feedback { min-height: 1.5em; margin: .75rem 0 0; font-weight: 600; }
    @media (max-width: 700px) {
      #blackbox-match .bb-layout { grid-template-columns: 1fr; }
      #blackbox-match .bb-tables { grid-template-columns: 1fr; }
    }
    #blackbox-match .bb-tables {
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: .5rem;
    }

    #blackbox-match .bb-table-card {
      padding: .5rem;
    }

    #blackbox-match .bb-table-card h4 {
      margin-bottom: .35rem;
      font-size: .95rem;
    }

    #blackbox-match table {
      margin-bottom: .4rem;
      font-size: .88rem;
    }

    #blackbox-match th,
    #blackbox-match td {
      padding: .2rem;
    }

    #blackbox-match .bb-drop {
      min-height: 42px;
      padding: .4rem;
    }

    @media (max-width: 420px) {
      #blackbox-match .bb-tables {
        grid-template-columns: 1fr;
      }
    }
  </style>

  <p class="bb-intro">Sleep elk programma naar één tabel. Je kunt een keuze ongedaan maken en opnieuw proberen.</p>
  <div class="bb-layout">
    <section class="bb-panel" aria-label="Java-programma's">
      <h3>Programma’s</h3>
      <div class="bb-programs"></div>
    </section>
    <section class="bb-panel" aria-label="Invoer-uitvoertabellen">
      <h3>Waarnemingen</h3>
      <div class="bb-tables"></div>
    </section>
  </div>
  <div class="bb-actions">
    <button type="button" class="bb-check">Controleer</button>
    <button type="button" class="bb-reset">Opnieuw beginnen</button>
  </div>
  <p class="bb-feedback" aria-live="polite"></p>

  <script>
  (() => {
    const root = document.getElementById('blackbox-match');
    if (!root) return;

    const programs = [
      { id: 'A', title: 'Programma A', code: 'int uitvoer = (int) Math.pow(2, invoer);' },
      { id: 'B', title: 'Programma B', code: 'int uitvoer = invoer + 1;' },
      { id: 'C', title: 'Programma C', code: 'int uitvoer = invoer * invoer;' },
      { id: 'D', title: 'Programma D', code: 'int uitvoer = invoer * 2;' }
    ];

    const tables = [
      { id: '1', rows: [[1, 1], [2, 4], [3, 9]], answer: 'C' },
      { id: '2', rows: [[1, 2], [2, 3], [11, 12]], answer: 'B' },
      { id: '3', rows: [[1, 2], [2, 4], [3, 8]], answer: 'A' },
      { id: '4', rows: [[1, 2], [2, 4], [11, 22]], answer: 'D' }
    ];

    let assignments = {};
    const programsBox = root.querySelector('.bb-programs');
    const tablesBox = root.querySelector('.bb-tables');
    const feedback = root.querySelector('.bb-feedback');

    function render() {
      programsBox.replaceChildren();
      programs.filter(p => !Object.values(assignments).includes(p.id)).forEach(program => {
        const card = document.createElement('div');
        card.className = 'bb-program';
        card.draggable = true;
        card.dataset.program = program.id;
        card.innerHTML = '<strong>' + program.title + '</strong><pre><code></code></pre>';
        card.querySelector('code').textContent = program.code;
        card.addEventListener('dragstart', event => {
          event.dataTransfer.setData('text/plain', program.id);
          event.dataTransfer.effectAllowed = 'move';
        });
        programsBox.appendChild(card);
      });

      tablesBox.replaceChildren();
      tables.forEach(table => {
        const card = document.createElement('div');
        card.className = 'bb-table-card';
        const heading = document.createElement('h4');
        heading.textContent = 'Tabel ' + table.id;
        card.appendChild(heading);

        const htmlTable = document.createElement('table');
        htmlTable.innerHTML = '<thead><tr><th>Invoer</th><th>Uitvoer</th></tr></thead>';
        const body = document.createElement('tbody');
        table.rows.forEach(([input, output]) => {
          const row = document.createElement('tr');
          const inputCell = document.createElement('td');
          const outputCell = document.createElement('td');
          inputCell.textContent = input;
          outputCell.textContent = output;
          row.append(inputCell, outputCell);
          body.appendChild(row);
        });
        htmlTable.appendChild(body);
        card.appendChild(htmlTable);

        const drop = document.createElement('div');
        drop.className = 'bb-drop';
        drop.dataset.table = table.id;
        drop.setAttribute('aria-label', 'Sleep een programma naar Tabel ' + table.id);
        drop.addEventListener('dragover', event => {
          event.preventDefault();
          drop.classList.add('bb-over');
        });
        drop.addEventListener('dragleave', () => drop.classList.remove('bb-over'));
        drop.addEventListener('drop', event => {
          event.preventDefault();
          drop.classList.remove('bb-over');
          const programId = event.dataTransfer.getData('text/plain');
          if (!programs.some(p => p.id === programId)) return;
          Object.keys(assignments).forEach(key => {
            if (assignments[key] === programId) delete assignments[key];
          });
          assignments[table.id] = programId;
          feedback.textContent = '';
          render();
        });

        const assignedId = assignments[table.id];
        if (assignedId) {
          const chosen = programs.find(p => p.id === assignedId);
          const label = document.createElement('div');
          label.className = 'bb-assigned';
          label.textContent = chosen.title;
          drop.appendChild(label);

          const snippet = document.createElement('pre');
          snippet.className = 'bb-assigned-code';
          const code = document.createElement('code');
          code.textContent = chosen.code;
          snippet.appendChild(code);
          drop.appendChild(snippet);

          const remove = document.createElement('button');
          remove.type = 'button';
          remove.className = 'bb-remove';
          remove.textContent = 'Keuze ongedaan maken';
          remove.addEventListener('click', () => {
            delete assignments[table.id];
            feedback.textContent = '';
            render();
          });
          drop.appendChild(remove);
        } else {
          const hint = document.createElement('span');
          hint.className = 'bb-drop-label';
          hint.textContent = 'Sleep een programma hierheen';
          drop.appendChild(hint);
        }
        card.appendChild(drop);
        tablesBox.appendChild(card);
      });
    }

    root.querySelector('.bb-check').addEventListener('click', () => {
      const count = Object.keys(assignments).length;
      if (count < tables.length) {
        feedback.textContent = 'Koppel eerst een programma aan elke tabel.';
        return;
      }
      const correct = tables.filter(table => assignments[table.id] === table.answer).length;
      feedback.textContent = correct === tables.length
        ? 'Helemaal goed! Je hebt alle programma’s aan de juiste tabel gekoppeld.'
        : 'Je hebt ' + correct + ' van de ' + tables.length + ' koppelingen goed. Vergelijk bij elke tabel alle invoer-uitvoerparen en probeer het opnieuw.';
    });

    root.querySelector('.bb-reset').addEventListener('click', () => {
      assignments = {};
      feedback.textContent = '';
      render();
    });

    render();
  })();
  </script>
</div>
```

## Denk na

Probeer eerst zelf een antwoord te geven. Klap daarna het mogelijke antwoord open.

```{raw} html
<details>
  <summary>Wat levert het op om vóór het programmeren vast te leggen wat erin gaat en wat eruit moet komen?</summary>

  <p><strong>Mogelijk antwoord:</strong> Je weet vooraf wat het programma moet doen. Daardoor kun je gerichter programmeren en later controleren of het resultaat aan je verwachting voldoet.</p>
</details>

<details>
  <summary>Hoe helpt een invoer-uitvoertabel om een programma te testen?</summary>

  <p><strong>Mogelijk antwoord:</strong> De tabel legt vast welke uitvoer je bij bepaalde invoer verwacht. Je voert die testgevallen uit en vergelijkt de werkelijke uitvoer met je voorspellingen.</p>
</details>

<details>
  <summary>Waarom test je zowel 5 en 8 als 8 en 5?</summary>

  <p><strong>Mogelijk antwoord:</strong> De kleinste waarde moet niet afhangen van de volgorde. Met deze twee tests controleer je zowel de situatie waarin het eerste getal kleiner is als die waarin het tweede getal kleiner is.</p>
</details>

<details>
  <summary>Wat moet het programma printen als de twee getallen gelijk zijn?</summary>

  <p><strong>Mogelijk antwoord:</strong> Het print die gedeelde waarde één keer. Bij 6 en 6 is de uitvoer dus 6.</p>
</details>

<details>
  <summary>Weet je na één geslaagde test zeker dat het programma altijd goed werkt?</summary>

  <p><strong>Mogelijk antwoord:</strong> Nee. Het programma kan bij die invoer goed werken en bij andere invoer fouten maken. Daarom test je verschillende situaties, zoals een andere volgorde, gelijke waarden, negatieve waarden en nul.</p>
</details>

<details>
  <summary>Wat zou er mis kunnen gaan als je meteen begint met code schrijven?</summary>

  <p><strong>Mogelijk antwoord:</strong> Je kunt code schrijven die wel wordt uitgevoerd, maar niet doet wat nodig is. Ook kun je belangrijke situaties over het hoofd zien. Door eerst het gewenste gedrag vast te leggen, heb je iets om je programma aan te toetsen.</p>
</details>
```

## Teststappen om te onthouden

1. Kies de invoer en schrijf de verwachte uitvoer op.
2. Stel de waarden in de code in.
3. Sla op en voer het programma uit.
4. Noteer de werkelijke uitvoer.
5. Vergelijk en noteer eventuele verschillen.
6. Herhaal dit met andere testgevallen.

In [het volgende onderdeel](input.md) vervang je de vaste waarden door getallen die de gebruiker in de Console typt.

<!-- Antwoordsleutel extra koppelopdracht: Tabel 1 = C, Tabel 2 = B, Tabel 3 = A, Tabel 4 = D. -->