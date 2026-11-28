# Registro delle decisioni

Decisioni di architettura di Gira, con le alternative scartate. Il dettaglio tecnico è in [SPEC.md](SPEC.md).

## D1 – HLC + LWW al posto di un DAG con merge manuale

**Data:** 28/11/2026 · **Stato:** accettata

**Contesto.** Lo storage è una cartella SharePoint sincronizzata da OneDrive: niente lock, niente transazioni, propagazione con ritardi da secondi a minuti. Due utenti possono modificare lo stesso ticket nello stesso momento.

**Alternativa scartata: DAG con merge manuale.** Ogni revisione puntava ai propri `parents`; due head con lo stesso parent erano un fork, e la GUI chiedeva all'utente di unire campo per campo o con un diff testuale. Problemi:

- Il ritardo di sincronizzazione nasconde i fork invece di crearli: l'unico falso fork è un merge già fatto da un collega e non ancora arrivato, che porta a merge duplicati e a nuovi fork.
- Il merge campo per campo richiede l'antenato comune, non bastano le due head.
- Con la compattazione, le revisioni cancellate lasciano `parents` che puntano a file inesistenti.
- Per un cambio di stato o di assegnatario, chiedere un merge all'utente è un costo sproporzionato.

**Decisione.** Ogni valore si risolve con Last-Writer-Wins sulla coppia `(hlc, userId)`:

- metadati: LWW per singolo campo, liste (label) come OR-set semplificato;
- descrizione: LWW sul testo intero, con `basedOn` solo per rilevare le modifiche concorrenti e mostrare un avviso non bloccante;
- commenti e allegati: LWW per entità.

**Conseguenze.**

- Lo stato converge su tutti i client senza coordinamento e senza interazione dell'utente.
- Una sola funzione di riduzione per tutte le sezioni.
- La compattazione è sicura: ogni delta si applica da solo sopra uno snapshot.
- Con due modifiche concorrenti allo stesso campo, una si perde senza avviso. È accettato: è lo stesso comportamento di Jira. Per la descrizione la versione persa resta in cronologia e l'utente viene avvisato.

## D2 – HLC al posto del timestamp di sistema

**Data:** 28/11/2026 · **Stato:** accettata

**Contesto.** LWW ha bisogno di un ordine totale tra le scritture di client diversi. I PC aziendali possono avere orologi sfasati anche di minuti.

**Alternativa scartata: timestamp di sistema (epoch o ISO 8601 nel nome del file).** Problemi:

- Un client con l'orologio indietro scrive modifiche che risultano "più vecchie" di quelle che ha già letto e quindi perdono, violando la causalità.
- Due scritture nello stesso millisecondo non hanno un ordine.
- ISO 8601 contiene `:`, vietato nei nomi di file SharePoint.

**Decisione.** Hybrid Logical Clock `(l, c)`: `l` epoch in millisecondi, `c` contatore logico. Il client non scende mai sotto il massimo HLC già visto, e a ogni lettura di file altrui si allinea. Serializzazione a lunghezza fissa (`0001732829400123-0003`) così l'ordine alfabetico coincide con l'ordine logico. Pareggi risolti con `userId`.

**Conseguenze.**

- Una modifica fatta dopo averne letta un'altra viene sempre ordinata dopo, anche con orologi sfasati.
- L'HLC resta leggibile come data, con un errore pari alla deriva degli orologi.
- Ogni client deve persistere l'ultimo HLC (`state.json`) e allinearlo all'avvio.

## D3 – Colonna = stato nella prima versione

**Data:** 28/11/2026 · **Stato:** superata da [D7](#d7--stati-del-progetto-posizione-per-board-e-regole-di-colonna)

**Contesto.** Le board kanban hanno colonne scelte dall'utente. Serve capire come una colonna si lega allo stato di una issue.

**Alternativa scartata: posizione per board.** Ogni board avrebbe colonne proprie e ogni issue una posizione per ogni board, indipendente dallo stato. È più flessibile, ma richiede un nuovo dato "issue → colonna per board", l'ordinamento delle card e regole per tenere coerenti stato e posizione.

**Decisione.** In v1 la colonna è lo stato: `status` di una issue è l'id della colonna, e spostare una card scrive `set: { status }` con le stesse regole LWW degli altri campi. L'id è stabile, il nome si cambia a parte. Le board nuove partono da colonne predefinite con id fissi (`todo`, `in_progress`, `done`), così le board create dal modello predefinito condividono gli stessi stati.

**Conseguenze.**

- Nessun dato nuovo oltre alla definizione delle board.
- Due board con colonne diverse non condividono gli stati: una issue è in "Non mappate" nelle board che non hanno la sua colonna.
- Più avanti si aggiungeranno regole al cambio colonna (spostamento libero e, se definito, cambio di stato a scelta): il modello attuale non lo impedisce, perché `status` resta un campo a sé.

## D4 – ID visibile con chiave progetto e utente

**Data:** 28/11/2026 · **Stato:** accettata

**Contesto.** La SPEC iniziale usava `PREFISSO_UTENTE-NNNN`. Con l'introduzione dei progetti l'ID deve dire anche a quale progetto appartiene la issue.

**Alternative scartate.** Solo il prefisso utente: nessuna indicazione del progetto. Solo la chiave progetto (`GIRA-12`): come in Jira, ma due utenti che creano nello stesso momento calcolano lo stesso numero e i duplicati sono frequenti.

**Decisione.** `CHIAVEPROGETTO-USERID-N`, per esempio `GIRA-GIO-12`. `N` è il massimo esistente per la coppia (progetto, utente) più 1. Il numero lo calcola solo l'autore, quindi si hanno duplicati solo se lo stesso utente crea da due PC. L'ID resta un'etichetta: la chiave interna è l'UUID.

**Conseguenze.**

- `userId` non può contenere `_` e `-`, e la chiave progetto deve essere maiuscola e senza `-`.
- Dopo il confronto tra due PC dello stesso utente il duplicato si mostra con un suffisso.
- La chiave del progetto è set-once: vale il primo delta in ordine `(hlc, userId)`.

## D5 – Owner = reporter, con assegnatario opzionale

**Data:** 28/11/2026 · **Stato:** accettata, rivista lo stesso giorno

**Contesto.** I requisiti parlano di "owner" della issue. La SPEC iniziale aveva `assignee` e `reporter`.

**Decisione.** L'owner è il reporter, impostato alla creazione sull'utente corrente e non più modificato. Il campo `assignee` resta nel modello come campo LWW opzionale: è chi ha in carico il lavoro. Una prima versione di questa decisione lo escludeva; è stato reintrodotto subito dopo.

**Conseguenze.**

- Owner e assegnatario sono concetti separati: la issue ha sempre un owner, non sempre un assegnatario.
- L'assegnatario si cambia con le stesse regole LWW degli altri campi: con due modifiche concorrenti ne vince una.

## D6 – Notifiche solo in-app, calcolate in locale

**Data:** 28/11/2026 · **Stato:** accettata

**Contesto.** I watcher hanno senso solo se sanno cosa è cambiato. La SPEC lasciava le notifiche come punto aperto, in un ambiente dove non c'è un server per inviarle.

**Alternative scartate.** Notifiche di sistema Windows e email: richiedono permessi o servizi non disponibili in un ambiente blindato, e non c'è comunque un mittente centrale.

**Decisione.** Le novità si calcolano dal backend locale: file di altri autori su ticket seguiti con HLC maggiore di quello già visto, che sta in `state.json`. Si mostrano come badge e pagina "Novità" nella SPA.

**Conseguenze.**

- Nessun dato condiviso aggiuntivo e nessuna dipendenza esterna.
- Si vede una novità solo mentre l'app è aperta o all'avvio successivo: niente avvisi a PC spento.
- Lo stato "letto" è per installazione: sullo stesso utente da due PC non è sincronizzato.

## D7 – Stati del progetto, posizione per board e regole di colonna

**Data:** 28/11/2026 · **Stato:** accettata (sostituisce D3)

**Contesto.** D3 faceva coincidere colonna e stato. Con più board nello stesso progetto, ogni board con colonne diverse avrebbe stati diversi e una issue sarebbe finita in "non mappate" nelle altre board. In più l'utente vuole spostare le card a mano, e non sempre cambiare stato.

**Alternativa scartata: colonna = stato.** Nessun dato aggiuntivo, ma gli stati dipendono dalla board e la posizione di una card non può essere diversa dallo stato.

**Decisione.**

- Gli **stati** sono del progetto e si definiscono liberamente. `done` è obbligatorio, con id fisso, sempre `final` e non eliminabile.
- Le **colonne** sono della board e non coincidono con gli stati. Ogni issue ha una posizione per board (`placement.<boardId>`, LWW), assente = colonna più a sinistra.
- Le issue **valide** per una board dipendono dal `filter` della board; nella v1 il filtro è `null` e tutte le issue e sub-issue del progetto sono valide per tutte le board.
- Le card si spostano **a mano**. Una colonna può avere **regole**, non obbligatorie; la sola prevista è `setStatus`, che al momento dello spostamento manuale cambia lo stato della issue nello stato indicato.

**Conseguenze.**

- Tutte le board del progetto vedono gli stessi stati e le stesse issue (con il filtro `null`).
- Lo spostamento di una card in una colonna senza regole non cambia lo stato; il cambio di stato dal dettaglio non sposta la card.
- Serve un dato in più sul ticket (`placement.<boardId>`) e uno spostamento scrive un solo delta, con stato e posizione insieme.
- Il formato del `filter` e altre regole oltre `setStatus` restano da definire.

## D8 – Eliminazione logica e archiviazione

**Data:** 28/11/2026 · **Stato:** accettata

**Contesto.** Lo storage è una cartella sincronizzata dove una cancellazione fisica si propaga a tutti i PC e non si ripete. Nei team serve anche togliere dalla vista il lavoro concluso senza perderlo.

**Alternative scartate.** Cancellazione fisica dei file all'eliminazione: irreversibile e propagata subito da OneDrive a tutti. Archiviazione solo per board (una issue archiviata in una board e visibile in un'altra): complica il modello con un dato per board in più e non serve, dato che nella v1 tutte le board vedono le stesse issue.

**Decisione.**

- L'eliminazione è sempre **logica**: tombstone (`deleted`, `active: false`) reversibile. L'applicazione non cancella mai fisicamente i dati delle entità; la compattazione toglie solo i delta già incorporati negli snapshot e non rimuove mai ticket eliminati o archiviati.
- L'**archiviazione** è un flag a parte (`archived`, LWW sul ticket), come Trello: la issue esce da board ed elenchi, resta consultabile e si ripristina nella stessa posizione. Si archivia una issue singola o tutte quelle di una colonna (un delta per issue).

**Conseguenze.**

- Un errore di eliminazione o archiviazione si corregge sempre con un nuovo delta.
- I dati crescono solo; il peso resta contenuto perché gli snapshot comprimono i metadati.
- L'archiviazione vale per tutto il progetto e non si propaga alle sub-issue; "archiviata" non significa "conclusa" per le dipendenze.
- Archiviare tutta una colonna produce tanti delta quante sono le issue.
