¨SUPSI 2026  
Corso d’interaction design, CV429.01  
Docenti: A. Gysin, G. Profeta  

Progetto 2: NASA 70 Archive

# NASA 70
Autore: Davide Barattini \
[NASA 70](https://davidebarattini.github.io/NASA70/)


## Introduzione e tema
NASA 70 Archive è una piattaforma web progettata per celebrare il settantesimo anniversario della NASA attraverso una raccolta di progetti realizzati a partire dagli archivi digitali dell'agenzia spaziale.
L'obiettivo del progetto è offrire un sistema di esplorazione che permetta agli utenti di scoprire relazioni tra contenuti diversi, superando una semplice organizzazione cronologica o alfabetica.
Attraverso l'utilizzo di tag la piattaforma mette in evidenza i legami esistenti tra i progetti, consentendo di navigare l'archivio seguendo temi, tecnologie, missioni e argomenti condivisi.
Il progetto trasforma quindi l'archivio in una rete di conoscenze interconnesse, favorendo una modalità di scoperta libera e non lineare.


## Riferimenti progettuali
[<img src="doc/network.jpg" width="200" alt="Network">]()\
NASA 70 Archive prende ispirazione dalle piattaforme di archiviazione digitale e dalle visualizzazioni relazionali utilizzate per esplorare grandi quantità di informazioni.
La modalità Connessioni si ispira ai sistemi di network visualization, vista in aula, che permettono di rappresentare visivamente i legami tra elementi diversi. Questo approccio consente di evidenziare temi ricorrenti, contenuti correlati e percorsi di esplorazione alternativi.


## Design dell’interfaccia e modalità di interazione
[<img src="doc/Video.gif" width="500" alt="Video Schermata">]()\
L'esperienza è composta da una Home e da due modalità di navigazione, Connections e Project List, sempre raggiungibili dalla barra di navigazione in alto presente in tutte le pagine.

### Home
[<img src="doc/Home.png" width="500" alt="Home">]()\
La Home presenta il tema del progetto con un breve testo introduttivo e, a fianco, una versione ridotta della rete dei progetti. In questa fase la rete è decorativa: i pianeti sono isolati e non reagiscono a hover o clic.
Cliccando su "Show Connections" la pagina non viene ricaricata: prima si accendono i collegamenti tra i progetti, poi lo stesso riquadro si ingrandisce fino a diventare la vista Connections, che diventa interattiva. In questo modo l'utente capisce che la rete vista in Home e quella esplorabile sono la stessa cosa. Il tasto "indietro" del browser riporta alla Home con la transizione inversa.

### Connessioni
[<img src="doc/Connections.png" width="500" alt="Connessioni">]()\
La modalità Connections permette di visualizzare i progetti attraverso una mappa relazionale.
Ogni progetto viene rappresentato da un pianeta con la sua immagine di anteprima. La disposizione non è casuale: i progetti con più tag in comune con il resto dell'archivio si trovano più vicini al centro, mentre quelli con meno legami stanno ai margini, creando gruppi tematici.
A riposo tutti i pianeti hanno la stessa dimensione e i collegamenti tra i progetti che condividono almeno un tag sono mostrati come linee sottili.
Al passaggio del mouse su un progetto i suoi collegamenti si mettono in evidenza e lungo ogni linea scorrono dei pallini luminosi, tanti quanti sono i tag condivisi con quel progetto. A destra compare l'anteprima del progetto.
Al clic su un progetto questo viene selezionato: gli altri pianeti cambiano dimensione in base al numero di tag che condividono con il progetto selezionato (più tag in comune, più grande il pianeta) e restano attivi solo i progetti collegati. Passando sopra a uno di essi, un tooltip che segue il cursore indica quanti e quali tag condivide con il progetto selezionato ("Shares N tags with…").
Il pannello di anteprima mostra immagine, titolo, autore, data, tag e descrizione, con due pulsanti: "Open Project" apre il progetto e "View in Project List" porta alla card dello stesso progetto nella lista.

Sulla sinistra si trova l'elenco dei tag, disposto in colonna e ordinato per frequenza. Accanto a ogni tag è indicato il numero di progetti che lo utilizzano, cioè quanti pianeti si accenderanno cliccandolo. Di default sono visibili i 10 tag più usati; il pulsante "+N more tags" espande la lista a tutti i tag dell'archivio, che diventa scorrevole (l'ultimo tag visibile è tagliato a metà per far capire che la lista continua).
Selezionando un tag, i progetti che lo contengono restano accesi mentre gli altri si spengono e si raccolgono in basso. Il tag attivo mostra una "×" e cliccandolo di nuovo si toglie il filtro.
Rispetto alla versione precedente l'elenco dei tag è fisso: prima, al clic su un tag, la lista si aggiornava mostrando i 10 tag più usati dai progetti di quella categoria, ora invece restano sempre tutti gli stessi tag, con il loro conteggio, e il pulsante "All tags" è stato sostituito dalla deselezione diretta del tag attivo.

### Archivio (Project List)
[<img src="doc/Project_List.png" width="500" alt="Lista Progetti">]()\
La Project List presenta tutti i progetti sotto forma di archivio consultabile.
La lista è stata ricostruita a card, disposte su una griglia (4 colonne su desktop, 3 e 2 su schermi più piccoli, 1 su mobile). Le card riprendono la stessa struttura dell'anteprima che compare in Connections, così l'utente ritrova le stesse informazioni nello stesso ordine passando da una modalità all'altra.
Ogni card include:
immagine di anteprima, titolo, autore, data di pubblicazione, tag, descrizione (scorrevole se troppo lunga), e i pulsanti "Open Project" e "View in Connections".
L'utente può ordinare i progetti (Recent, Oldest, A–Z, Z–A) e cercarli per nome o autore.
"View in Connections" apre la rete con il progetto già selezionato. Al contrario, arrivando da "View in Project List", la pagina scorre fino alla card del progetto e la evidenzia con una cornice, attenuando le altre card, finché non si clicca fuori, si preme Esc o si modifica la ricerca.


## Tecnologia usata
### Gestione
Tutti i progetti dell'archivio sono raccolti in un dataset JSON (`data.json`). Ogni elemento contiene le informazioni necessarie per la visualizzazione e per la generazione delle connessioni tra i contenuti.
```JavaScript
{
  "titolo": "Project Moonbound",
  "descrizione": "The project isn't just a game. Once all the challenges are completed...",
  "immagine": [
    "projectmoonbound_1.jpg",
    "projectmoonbound_2.jpg"
  ],
  "url": "https://riccardovosti.github.io/projectmoonbound/",
  "data": { "giorno": 1, "mese": 4, "anno": 2028 },
  "autore": "Riccardo Vosti",
  "tags": [
    "game",
    "historical-archives",
    "apollo-program",
    "apollo",
    "2d"
  ]
}
```
I tag rappresentano l'elemento centrale del sistema, poiché vengono utilizzati sia per il filtraggio dei contenuti sia per la costruzione delle relazioni tra i progetti.
Le immagini di anteprima sono state ottimizzate (file più leggeri) e per ogni progetto sono state aggiunte immagini alternative nella cartella `Preview/`.

### Home e Connessioni
Home e Connections sono la stessa pagina: un attributo `data-mode` sul `<body>` indica solo l'aspetto di partenza. Il passaggio da una modalità all'altra avviene nella pagina, rendendo il grafo interattivo senza ricrearlo.
```JavaScript
function activateConnections({ push = true } = {}) {
  document.body.dataset.mode = "connections";
  graph.setInteractive?.(true);   // da decorativo a interattivo
  graph.revealAmbientLinks?.();   // i collegamenti compaiono con un fade
  if (push) history.pushState({ nasa70Mode: "connections" }, "", "explore.html");
  // dopo un breve ritardo il riquadro si apre fino allo stage di Connections
}

window.addEventListener("popstate", () => {
  const wantConnections = /explore\.html/.test(location.pathname);
  if (wantConnections) activateConnections({ push: false });
  else deactivateConnections({ push: false });
});
```

### Connessioni
La rete viene generata automaticamente confrontando i tag condivisi tra i progetti presenti nell'archivio e viene disegnata con D3.js. Il numero di tag condivisi determina la forza della relazione tra due progetti: i progetti più affini tendono a posizionarsi vicini, mentre quelli meno correlati occupano aree più distanti della rete.
Al clic su un progetto, ogni pianeta viene ridimensionato in base ai tag che condivide con quello selezionato:
```JavaScript
function applySelectionSizing(selId) {
  const origin = currentNodes.find((n) => n.id === selId);
  // conta i tag in comune con il progetto selezionato
  for (const n of currentNodes) {
    const c = sharedTagCount(origin, n);
    counts.set(n.id, c);
    if (c > maxCount) maxCount = c;
  }
  // più tag in comune = pianeta più grande
  for (const n of currentNodes) {
    const norm = maxCount > 0 ? (counts.get(n.id) || 0) / maxCount : 0;
    n._selSizeFactor =
      SELECTION_SIZE_MIN_FACTOR + norm * (SELECTION_SIZE_MAX_FACTOR - SELECTION_SIZE_MIN_FACTOR);
  }
  transitionNodeSizes(SELECTION_SIZE_TRANSITION_MS);
}
```
L'elenco dei tag non dipende più dal tag selezionato: contiene sempre tutti i tag dell'archivio, ognuno con il numero di progetti che lo usano.
```JavaScript
function tagsForFilterBar() {
  return legendTagsTopFromNodes(fullModel.nodes, Infinity);
}
```

### Archivio
La Project List viene costruita dinamicamente a partire dal dataset. Per ogni progetto viene generata una card con le stesse informazioni dell'anteprima in Connections.
```JavaScript
<li class="explore-card" id="proj-${node.id}">
  ${heroHtml}
  <h2 class="explore-card__title">${node.titolo}</h2>
  <p class="explore-card__author">${node.autore} · ${published}</p>
  ${cardTagsHtml(node)}
  <div class="explore-card__descWrap">
    <p class="explore-card__desc">${node.descrizione}</p>
  </div>
  <div class="explore-card__actions">
    <a href="${node.url}">Open Project</a>
    <a href="explore.html?focus=${node.id}">View in Connections</a>
  </div>
</li>
```
Questo approccio permette di aggiornare facilmente l'archivio aggiungendo nuovi elementi al dataset senza intervenire sulla struttura dell'interfaccia.


## Target e contesto d’uso
Il progetto è rivolto a:
- pubblico generalista;
- studenti;
- appassionati di spazio.

Il contesto principale è la navigazione web, che consente di esplorare contemporaneamente archivio e rete di connessioni. Il sito è responsive: su mobile l'elenco dei tag si sposta in basso e l'anteprima del progetto compare in un pannello dal fondo dello schermo.
L'esperienza è pensata come esplorazione libera e come strumento per favorire la scoperta di relazioni tra contenuti appartenenti allo stesso ecosistema informativo.
