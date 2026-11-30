# Testen met voorbeelden

**Hoofdvraag:** doet het programma bij verschillende invoer wat we ervan verwachten?

Een programma starten betekent nog niet dat het resultaat klopt. We testen de PuntenApp met de voorbeelden uit [Getallen invoeren en gebruiken](input_getallen.md#voorspel-en-test). Vergelijk steeds de **gewenste uitvoer** met de **werkelijke uitvoer**.

## Test de bonusberekening

De opdracht is: tel één bonuspunt bij de ingevoerde score op. Vul eerst de verwachte uitvoer in. Voer daarna iedere test uit in `PuntenApp.java` en noteer wat het programma echt print.

| Invoer: punten | Gewenste uitvoer: punten met bonus | Werkelijke uitvoer | Klopt het? |
|---:|---:|---:|---|
| 0 | 1 | | |
| 2 | 3 | | |
| 11 | 12 | | |

Een **test** is een controle met bepaalde invoer. Meerdere geslaagde voorbeelden geven vertrouwen, maar bewijzen niet dat het programma voor alle mogelijke invoer goed werkt. Kies daarom tests die verschillende situaties controleren.

## Gewenste uitvoer en voorspelde uitvoer

De **gewenste uitvoer** volgt uit de opdracht. De **voorspelde uitvoer van de huidige code** is wat je denkt dat de code nu zal doen. Die twee kunnen verschillen.

Voorbeeld: de opdracht zegt dat er één bonuspunt bij komt. Stel dat de huidige code deze berekening gebruikt:

```java
// Los codefragment: in de berekening van PuntenApp
int puntenMetBonus = punten + 2;
```

Bij invoer `10` is de gewenste uitvoer `11`. De voorspelde uitvoer van deze huidige code is `12`. De **werkelijke uitvoer** weet je pas nadat je de code hebt uitgevoerd.

## Welke code past bij welke voorbeelden?

Nu bekijken we mogelijke implementaties. Welke code past bij de voorbeelden? Koppel elk programma precies één keer aan de tabel waarvan de invoer-uitvoerparen erbij passen. Sleep een programma naar een tabel. Klik daarna op **Controleer**.

```{raw} html
<div id="blackbox-match" class="bb-widget">
  <style>
    #blackbox-match { font-family: system-ui, sans-serif; color: #172033; max-width: 1050px; margin: 1rem 0; }
    #blackbox-match * { box-sizing: border-box; }
    #blackbox-match .bb-layout { display: grid; grid-template-columns: minmax(230px, .8fr) minmax(450px, 1.5fr); gap: 1rem; align-items: start; }
    #blackbox-match .bb-panel, #blackbox-match .bb-table-card { border: 1px solid #cbd5e1; border-radius: 8px; padding: .75rem; background: #fff; }
    #blackbox-match h3 { font-size: 1.1rem; margin: 0 0 .75rem; }
    #blackbox-match h4 { margin: 0 0 .4rem; font-size: .95rem; }
    #blackbox-match .bb-program { border: 1px solid #94a3b8; border-radius: 7px; padding: .65rem; margin: .55rem 0; background: #f8fafc; cursor: grab; }
    #blackbox-match .bb-program:active { cursor: grabbing; }
    #blackbox-match pre { white-space: pre-wrap; overflow-wrap: anywhere; margin: .35rem 0 0; font-size: .88rem; }
    #blackbox-match code { font-family: ui-monospace, SFMono-Regular, Consolas, monospace; }
    #blackbox-match .bb-tables { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: .55rem; }
    #blackbox-match table { border-collapse: collapse; width: 100%; margin: .35rem 0 .5rem; font-size: .9rem; }
    #blackbox-match th, #blackbox-match td { text-align: center; border: 1px solid #cbd5e1; padding: .25rem; }
    #blackbox-match th { background: #f1f5f9; }
    #blackbox-match .bb-drop { min-height: 44px; border: 2px dashed #94a3b8; border-radius: 7px; padding: .4rem; background: #f8fafc; }
    #blackbox-match .bb-drop.bb-over { border-color: #2563eb; background: #eff6ff; }
    #blackbox-match .bb-drop-label { color: #475569; font-size: .9rem; }
    #blackbox-match .bb-assigned { font-weight: 600; }
    #blackbox-match .bb-assigned-code { overflow-x: auto; padding: .35rem; background: #f1f5f9; border-radius: 5px; }
    #blackbox-match button { border: 1px solid #64748b; border-radius: 6px; padding: .4rem .6rem; background: #fff; color: #172033; cursor: pointer; }
    #blackbox-match button:hover { background: #f1f5f9; }
    #blackbox-match .bb-remove { display: block; margin-top: .4rem; font-size: .85rem; }
    #blackbox-match .bb-actions { display: flex; gap: .6rem; margin-top: .8rem; flex-wrap: wrap; }
    #blackbox-match .bb-feedback { min-height: 1.5em; margin: .7rem 0 0; font-weight: 600; }
    @media (max-width: 700px) { #blackbox-match .bb-layout { grid-template-columns: 1fr; } }
    @media (max-width: 420px) { #blackbox-match .bb-tables { grid-template-columns: 1fr; } }
  </style>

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
      { id: 'A', title: 'Programma A', code: 'int uitvoer = invoer + 3;' },
      { id: 'B', title: 'Programma B', code: 'int uitvoer = invoer + 1;' },
      { id: 'C', title: 'Programma C', code: 'int uitvoer = invoer * invoer;' },
      { id: 'D', title: 'Programma D', code: 'int uitvoer = invoer * 2;' }
    ];
    const tables = [
      { id: '1', rows: [[1, 1], [2, 4], [3, 9]], answer: 'C' },
      { id: '2', rows: [[1, 2], [2, 3], [11, 12]], answer: 'B' },
      { id: '3', rows: [[1, 4], [2, 5], [11, 14]], answer: 'A' },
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
        drop.setAttribute('aria-label', 'Sleep een programma naar Tabel ' + table.id);
        drop.addEventListener('dragover', event => { event.preventDefault(); drop.classList.add('bb-over'); });
        drop.addEventListener('dragleave', () => drop.classList.remove('bb-over'));
        drop.addEventListener('drop', event => {
          event.preventDefault();
          drop.classList.remove('bb-over');
          const programId = event.dataTransfer.getData('text/plain');
          if (!programs.some(p => p.id === programId)) return;
          Object.keys(assignments).forEach(key => { if (assignments[key] === programId) delete assignments[key]; });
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
          remove.addEventListener('click', () => { delete assignments[table.id]; feedback.textContent = ''; render(); });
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
      if (Object.keys(assignments).length < tables.length) {
        feedback.textContent = 'Koppel eerst een programma aan elke tabel.';
        return;
      }
      const correct = tables.filter(table => assignments[table.id] === table.answer).length;
      feedback.textContent = correct === tables.length
        ? 'Helemaal goed! Je hebt alle programma’s aan de juiste tabel gekoppeld.'
        : 'Je hebt ' + correct + ' van de tables.length koppelingen goed. Vergelijk de paren en probeer het opnieuw.';
      if (correct !== tables.length) feedback.textContent = 'Je hebt ' + correct + ' van de ' + tables.length + ' koppelingen goed. Vergelijk alle invoer-uitvoerparen en probeer het opnieuw.';
    });
    root.querySelector('.bb-reset').addEventListener('click', () => { assignments = {}; feedback.textContent = ''; render(); });
    render();
  })();
  </script>
</div>
```

> **Let op bij implementatie:** vier goede koppelingen: Tabel 1 = C, Tabel 2 = B, Tabel 3 = A, Tabel 4 = D.

## Waarom één test niet genoeg is

Een test controleert het programma met één invoer. Een fout kan bij de ene invoer onzichtbaar blijven en bij een andere wel zichtbaar worden. Test dus meerdere voorbeelden en vergelijk die met de opdracht.

## Verder

Een test laat zien **dát** er iets misgaat. Met debug-prints onderzoeken we **waar** het misgaat. Ga verder naar [Fouten opsporen met debug-prints](debuggen.md).

<details>
  <summary>Antwoordsleutel koppeloefening</summary>
  <p>Tabel 1 = C (kwadrateren), Tabel 2 = B (één optellen), Tabel 3 = A (drie optellen), Tabel 4 = D (verdubbelen).</p>
</details>
