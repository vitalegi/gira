# Gira – Specifica dello storage su file system condiviso

28/11/2026 · Giorgio Vitale

## Contesto e principi

Gira è un ticketing simil Jira per circa 10 utenti per progetto, senza server centrale: lo storage è una cartella SharePoint sincronizzata da OneDrive su ogni PC. Lo stato di ogni ticket converge da solo su tutti i client, senza lock e senza merge obbligatori.

Ogni cartella monitorata è un **progetto** (stessa accezione di Jira): ha una chiave, un nome, le proprie issue e le proprie board kanban. Una installazione può monitorare più cartelle, quindi più progetti.

Principi:

- **Write-once:** ogni file si scrive una volta e non si modifica né si sovrascrive più.
- **Ordine logico con HLC:** tutte le modifiche si ordinano per (hlc, userId), mai per orologio di sistema.
- **LWW ovunque:** per ogni valore vince la scrittura con l'ordine più alto. Niente DAG.
- **Eliminazione logica:** niente si cancella fisicamente. Eliminare e archiviare sono flag, reversibili, e i dati restano su disco.
- **Compattazione opzionale:** snapshot e indici velocizzano la lettura, ma il sistema è corretto anche senza.
- **Lettore difensivo:** un file illeggibile si ignora e si riprova più tardi, non blocca nulla.

## Architettura e accesso ai file

Ogni PC esegue un'istanza locale di Gira: un backend Quarkus che serve anche la SPA Vue. Il backend legge e scrive le cartelle sincronizzate da OneDrive; non c'è un server centrale né Graph API.

| Componente | Ruolo | Persistenza |
| --- | --- | --- |
| Backend Quarkus | Accesso ai file con `java.nio`, un `WatchService` per ogni progetto, REST + SSE verso la SPA, compattazione con `@Scheduled` | nessuna propria |
| SPA Vue | Build statica servita da Quarkus (`META-INF/resources`); parla solo con il backend locale | nessuna |
| H2 in memoria | Stato ricostruito di tutti i progetti, usato per elenchi, board, filtri e ricerche | nessuna: si ricostruisce a ogni avvio |
| `state.json` locale | Configurazione e informazioni da conservare tra un avvio e l'altro | file in `%LOCALAPPDATA%\Gira\` |
| Cartelle sincronizzate | Unica fonte di verità condivisa, una per progetto | SharePoint via OneDrive |

**Contenuto di `state.json`:**

```json
{
  "schemaVersion": 1,
  "userId": "gio",
  "displayName": "Giorgio Vitale",
  "port": 8765,
  "master": true,
  "hlc": "0001732829400123-0003",
  "projects": [
    {
      "path": "C:\\Users\\gio\\Intesa\\Team - Gira\\gira",
      "lastCompaction": "2026-11-28T14:00:00Z"
    }
  ],
  "lastProject": "C:\\Users\\gio\\Intesa\\Team - Gira\\gira",
  "autoWatch": true,
  "seen": { "7f3c…-uuid": "0001732829400123-0003" },
  "savedFilters": []
}
```

- `userId` è l'identificativo tecnico dell'utente (vedi *Identificativi*): si crea alla prima esecuzione e poi non si cambia. `displayName` è il nome mostrato e si può cambiare; la copia condivisa sta in `users/` (vedi *Utenti*).
- `projects` è la lista dei path monitorati; ognuno è la radice di un progetto. Un path non può stare dentro un altro path monitorato. Si aggiunge e si rimuove a caldo; rimuovere un path non cancella nulla su disco.
- `lastProject` è l'ultimo progetto aperto, `autoWatch` attiva il "segui automaticamente" (vedi *Watcher e novità*), `seen` e `savedFilters` sono preferenze e stato di lettura locali, mai condivisi.
- `state.json` sta fuori dalle cartelle sincronizzate e si riscrive con file temporaneo + `ATOMIC_MOVE`: è l'unico file sovrascritto, perché è locale.
- L'`hlc` si salva prima di confermare ogni scrittura in una cartella condivisa. L'HLC è unico per installazione, non per progetto.

**Prima esecuzione** (se `state.json` non esiste), con una procedura guidata nella SPA:

1. L'utente inserisce il nome visualizzato.
2. Il sistema propone lo `userId` partendo dal `user.name` di Windows, normalizzato secondo le regole di *Identificativi*; l'utente lo può modificare solo in questa fase. Dopo il salvataggio non si cambia.
3. L'utente aggiunge uno o più path da monitorare (si può fare anche dopo, dalle impostazioni).
4. Per ogni path il sistema riconosce il progetto esistente oppure propone di crearne uno (vedi *Progetti*) e registra l'utente in `users/`.
5. Si scrive `state.json`.

**Avvio:**

1. Legge `state.json`.
2. Per ogni progetto: carica in H2 l'ultimo indice globale e ci applica i delta dei metadati non inclusi. Un path non raggiungibile si segnala e non blocca gli altri.
3. Allinea l'HLC al massimo trovato.
4. Avvia un `WatchService` per progetto; descrizioni, commenti e allegati di un ticket si caricano in H2 alla prima apertura.
5. Se `master` è attivo e l'ultima compattazione di un progetto è di oltre 24 ore fa, compatta subito quel progetto.

**Distribuzione:**

- Native image GraalVM (un solo `.exe`, senza Java sul PC) oppure jar con runtime ridotto da `jlink`.
- Avvio automatico al login con un collegamento in `shell:startup`.
- Bind solo su `127.0.0.1`, porta da `state.json`.
- Ogni cartella di progetto va impostata su "Mantieni sempre su questo dispositivo", per evitare file segnaposto di Files On-Demand.

Verifiche da fare prima di partire:

- [ ] Un eseguibile non firmato lanciato dalla cartella utente non è bloccato da AppLocker o dall'antivirus.
- [ ] Un processo può restare in ascolto su `localhost`.
- [ ] La libreria SharePoint del team si sincronizza in locale e accetta "Mantieni sempre su questo dispositivo".
- [ ] In alternativa: accesso alle Liste SharePoint o a Graph, che renderebbero superflua questa architettura.

## Identificativi

| Identificativo | Formato | Uso |
| --- | --- | --- |
| Utente (`userId`) | `[a-z0-9]{2,16}`, es. `gio` | Nei nomi dei file, nell'`author`, nelle liste (watcher) |
| Chiave progetto | `[A-Z][A-Z0-9]{1,9}`, es. `GIRA` | Nell'ID visibile dei ticket |
| Ticket (chiave interna) | UUID v4, immutabile | Nome della cartella e riferimenti tra file |
| Ticket (ID visibile) | `CHIAVE-USERID-N`, es. `GIRA-GIO-12` | Solo per mostrarlo e cercarlo |
| Board, commento, allegato | UUID v4 | Nome della sottocartella |
| Stato (`status`) | `[a-z0-9_]{1,32}`, es. `in_progress` | Chiave dello stato nel progetto e valore di `status` dei ticket; `done` è riservato |
| Colonna di una board | `c_<rand8>`, 8 caratteri base36 casuali | Chiave della colonna nella board e valore di `placement` dei ticket |
| Versione (file) | `<hlc>_<userId>_<rand>` | Id univoco del delta, usato negli snapshot e in `basedOn` |

**`userId`:** niente `_` e niente `-`, perché `_` separa i campi nei nomi dei file e `-` separa i campi nell'ID visibile. La normalizzazione del `user.name` di Windows porta in minuscolo e scarta i caratteri non ammessi.

**ID visibile:** `N` è il massimo `N` esistente per la coppia (chiave progetto, userId) più 1, cercando tra i ticket presenti; lo `userId` si mostra in maiuscolo. Con due PC dello stesso utente può nascere un duplicato: la verità resta l'UUID, e la GUI mostra il duplicato con un suffisso (es. `GIRA-GIO-12·2`). L'ID visibile non cambia se il ticket viene modificato, e non esiste lo spostamento di un ticket tra progetti.

`rand` sono 4 caratteri base36 casuali: garantiscono l'unicità anche se lo stesso utente scrive da due PC con lo stesso HLC.

## HLC (Hybrid Logical Clock)

Ogni scrittura ha un HLC `(l, c)`: `l` è un epoch in millisecondi, `c` è un contatore logico. L'HLC non scende mai sotto i valori già visti dal client, anche se l'orologio del PC è indietro.

**Serializzazione:** `l` su 16 cifre con zeri davanti, `-`, `c` su 4 cifre. Esempio: `0001732829400123-0003`. L'ordine alfabetico coincide con l'ordine logico.

**Regole** (stato locale `(l, c)`):

1. **Scrittura:** `now = Date.now()`. Se `now > l` allora `l = now, c = 0`, altrimenti `c = c + 1`. Il nuovo delta prende `(l, c)`.
2. **Lettura di un delta altrui `(l', c')`:** se `l' > l` allora `l = l', c = c'`; se `l' == l` allora `c = max(c, c')`. La scrittura successiva passa dalla regola 1 e finisce quindi dopo ciò che si è visto.
3. **Ordine totale:** si confronta `(hlc, userId)`; lo `userId` serve solo per i pareggi.

**Persistenza:** lo stato `(l, c)` sta in state.json e si salva prima di confermare ogni scrittura. All'avvio si allinea al massimo HLC trovato tra i file letti, di tutti i progetti.

Per la visualizzazione `l` si mostra come data, con un errore pari alla deriva degli orologi dei client.

## Struttura delle cartelle

Ogni path monitorato è la radice di un progetto. Ogni ticket è una cartella con il suo UUID e quattro sezioni indipendenti. Progetto, utenti, board, indice globale e presenza stanno fuori dai ticket.

```text
<radice progetto>/                           # = path monitorato
├── project/
│   └── <hlc>_<userId>_<rand>.json           # delta del progetto: chiave, nome e stati
├── users/
│   └── <userId>/
│       └── <hlc>_<userId>_<rand>.json       # delta dell'utente: nome visualizzato
├── boards/
│   └── <boardUuid>/
│       └── <hlc>_<userId>_<rand>.json       # delta della board: nome, filtro e colonne
├── index/
│   └── index_<seq>.json                     # stato corrente di tutti i ticket (snapshot)
├── presence/
│   └── <ticketUuid>_<userId>_<hlc>.json     # "sta modificando", con scadenza
└── tickets/
    └── <ticketUuid>/
        ├── meta/
        │   ├── <hlc>_<userId>_<rand>.json   # delta dei metadati
        │   └── _snapshots/snapshot_<seq>.json
        ├── description/
        │   └── <hlc>_<userId>_<rand>.json   # versione completa del testo
        ├── comments/
        │   └── <commentUuid>/
        │       └── <hlc>_<userId>_<rand>.json
        └── attachments/
            └── <attachmentUuid>/
                ├── <nomeFileSanificato>      # binario, immutabile
                └── <hlc>_<userId>_<rand>.json
```

Regole sui nomi:

- Vietati i caratteri `" * : < > ? / \ |`, gli spazi iniziali o finali e i nomi che finiscono con un punto.
- Il percorso completo deve restare sotto i 400 caratteri, contando anche il path di sincronizzazione sul PC: per questo la cartella del ticket è solo l'UUID, senza ID visibile.
- Il nome originale di un allegato sta nel suo JSON; su disco va il nome sanificato.
- I `<seq>` degli snapshot hanno 6 cifre con zeri davanti (`index_000007.json`).

## Modello dati

Ogni file ha la stessa busta; cambia solo il contenuto specifico della sezione. I file dei ticket portano `ticketId`, quelli delle board `boardId`; i file di progetto e utenti non hanno un id di entità, perché l'entità è data dalla cartella.

```json
{
  "schemaVersion": 1,
  "ticketId": "7f3c…-uuid",
  "hlc": "0001732829400123-0003",
  "author": "gio"
}
```

L'id del file è il suo nome senza estensione. L'HLC si ripete dentro il file: il nome da solo non basta come fonte. Per l'autore fa fede il `createdBy` di SharePoint (vedi Sicurezza).

### Progetto

Cartella `project/`: ogni delta contiene solo i campi cambiati, come per i metadati dei ticket.

```json
{
  "schemaVersion": 1,
  "hlc": "0001732829400123-0003",
  "author": "gio",
  "set": { "key": "GIRA", "name": "Gira" },
  "statuses": {
    "todo": { "name": "Da fare", "position": "a0" },
    "in_progress": { "name": "In corso", "position": "a1" },
    "done": { "name": "Fatto", "position": "a2", "final": true }
  }
}
```

| Campo | Tipo | Regola |
| --- | --- | --- |
| `key` | chiave progetto | **set-once:** vale il valore del primo delta in ordine `(hlc, userId)`; i successivi si ignorano |
| `name` | stringa | LWW |
| `statuses.<statusId>.name` | stringa | LWW per campo |
| `statuses.<statusId>.position` | stringa ordinabile | LWW; il client genera una posizione tra i vicini; a parità si ordina per `statusId` |
| `statuses.<statusId>.final` | booleano | LWW; lo stato è "concluso" |
| `statuses.<statusId>.deleted` | booleano | LWW (tombstone) |

**Stati del progetto:** ogni progetto definisce liberamente i propri stati, che sono la fonte dei valori di `status` dei ticket. Lo stato `done` è **obbligatorio**: ha id fisso, è sempre `final` e non si può eliminare (il lettore ignora `deleted` e `final: false` su `done`). I progetti nascono con `todo`, `in_progress` e `done`; il nome si può cambiare, l'id no. Altri stati si possono marcare `final`. Un ticket il cui `status` non corrisponde a nessuno stato attivo si mostra con il primo stato per posizione: il client chiede conferma prima di eliminare uno stato in uso. Un ticket nuovo parte dal primo stato per posizione, salvo scelta diversa.

Un path è un progetto valido se `project/` contiene almeno un delta con `key`. Se due utenti inizializzano la stessa cartella contemporaneamente, vale la chiave del delta con ordine più basso: l'altro client la adotta alla prima lettura e, se aveva già scritto ticket con la sua chiave, i loro ID visibili restano com'erano (l'ID visibile è solo un'etichetta).

### Utenti

Cartella `users/<userId>/`: un utente scrive solo nella propria sottocartella, all'inizializzazione e a ogni cambio di nome.

```json
{
  "schemaVersion": 1,
  "hlc": "0001732829400123-0003",
  "author": "gio",
  "set": { "displayName": "Giorgio Vitale" }
}
```

`displayName` è LWW. L'elenco degli utenti di un progetto è l'elenco delle sottocartelle di `users/`; chi non ha ancora sincronizzato la propria compare con lo `userId` come nome. Alimenta la selezione dei watcher, i filtri per reporter e la visualizzazione di autori e watcher.

### Board e colonne

Un progetto può avere più board kanban. Cartella `boards/<boardUuid>/`: ogni delta contiene solo i campi cambiati.

```json
{
  "schemaVersion": 1,
  "boardId": "b41d…-uuid",
  "hlc": "0001732829400123-0003",
  "author": "gio",
  "set": { "name": "Sprint 12", "filter": null, "deleted": false },
  "columns": {
    "c_k3x9a1b2": { "name": "Da fare", "position": "a0", "rules": { "setStatus": "todo" } },
    "c_p7m2q8w4": { "name": "In corso", "position": "a1", "rules": { "setStatus": "in_progress" } },
    "c_z1n5v6t9": { "name": "Fatto", "position": "a2", "rules": { "setStatus": "done" } }
  }
}
```

| Campo | Tipo | Regola |
| --- | --- | --- |
| `name` | stringa | LWW |
| `filter` | filtro o `null` | LWW; definisce quali issue sono valide per la board. `null` = tutte le issue del progetto. Formato da definire (punto aperto) |
| `deleted` | booleano | LWW (tombstone); eliminare una board non tocca i ticket |
| `columns.<colId>.name` | stringa | LWW per campo |
| `columns.<colId>.position` | stringa ordinabile | LWW; il client genera una posizione tra i vicini; a parità si ordina per `colId` |
| `columns.<colId>.rules.setStatus` | id di stato o `null` | LWW; regola della colonna (vedi sotto) |
| `columns.<colId>.deleted` | booleano | LWW (tombstone) |

- **Stati e colonne sono indipendenti:** lo stato è del progetto, la colonna è della board. Ogni issue ha una **posizione per board** (`placement`, vedi *Metadati dei ticket*); spostare una card è un'azione manuale dell'utente e non cambia lo stato, a meno che la colonna di arrivo abbia una regola.
- **Issue valide per una board:** solo le issue che soddisfano il `filter` della board vi compaiono, sub-issue comprese. Nella prima versione il filtro è `null`: tutte le issue e sub-issue del progetto sono valide per tutte le board del progetto.
- **Issue archiviate:** non compaiono nella board; le azioni "archivia" sulla card e "archivia tutte le issue della colonna" sono descritte in *Eliminazione e archiviazione*.
- **Colonna di default:** una issue valida senza `placement` per la board, o con un `placement` che punta a una colonna eliminata o inesistente, sta nella **colonna più a sinistra** (la prima per posizione tra quelle attive). Non si scrive niente per questo: è un calcolo del lettore.
- **Regole di colonna:** una colonna può avere zero o più regole; non sono obbligatorie. Oggi l'unica prevista è `setStatus`: quando l'utente sposta a mano una card in quella colonna, lo stato della issue passa allo stato indicato dalla regola. Le regole non si applicano alla colonna di default né agli spostamenti di colonna fatti da altro che non sia lo spostamento manuale.
- **Spostamento di una card:** un solo delta dei metadati con `set: { "placement.<boardId>": "<colId>" }` e, se la colonna ha `setStatus`, anche `status`.
- Una board nuova parte con tre colonne predefinite (`Da fare`, `In corso`, `Fatto`) che hanno `setStatus` verso `todo`, `in_progress` e `done`: l'utente le può modificare, riordinare, eliminare, o togliere le regole. Una board deve avere almeno una colonna attiva.
- Il riordino di colonne e le modifiche a colonne diverse si salvano entrambi; due modifiche concorrenti allo stesso campo della stessa colonna: ne vince una (LWW).

### Metadati dei ticket

Solo i campi cambiati. `set` per i valori singoli, `add`/`remove` per le liste.

```json
{
  "...busta": "",
  "set": { "status": "in_progress", "assignee": "mar", "parent": "2a9e…-uuid", "placement.b41d…-uuid": "c_p7m2q8w4" },
  "add": { "labels": ["bug"], "watchers": ["mar"], "dependsOn": ["c4d1…-uuid"] },
  "remove": { "labels": ["ui"] }
}
```

| Campo | Tipo | Regola |
| --- | --- | --- |
| `visibleId` | stringa | LWW, scritto solo alla creazione |
| `title` | stringa | LWW |
| `status` | id di stato del progetto | LWW |
| `reporter` | userId | LWW, scritto solo alla creazione; è l'**owner** della issue |
| `assignee` | userId o `null` | LWW; opzionale, chi ha in carico il lavoro |
| `labels` | lista di stringhe | OR-set semplificato |
| `watchers` | lista di userId | OR-set semplificato |
| `dependsOn` | lista di UUID di ticket | OR-set semplificato |
| `parent` | UUID di ticket o `null` | LWW; la issue è una sub-issue del `parent` |
| `placement.<boardId>` | id di colonna | LWW per board; assente = colonna di default della board |
| `archived` | booleano | LWW; la issue è archiviata (vedi *Eliminazione e archiviazione*) |
| `deleted` | booleano | LWW (tombstone) |

Il primo delta di un ticket contiene tutti i campi iniziali. Lo `status` iniziale è il primo stato del progetto per posizione; se il ticket nasce da una colonna di una board, si scrive anche il suo `placement` e, se la colonna ha `setStatus`, lo `status` è quello della regola. L'owner è il reporter; l'`assignee` è un campo a parte e può restare vuoto. `priority`, `type` e `dueDate` non fanno parte della prima versione e si potranno aggiungere come campi LWW senza cambiare il resto.

**Regole sulle relazioni:**

- Un ticket ha al più un `parent`; una sub-issue può avere a sua volta sub-issue, senza limite di livelli.
- `parent` e `dependsOn` non devono formare cicli. Il client impedisce di chiuderne uno; se due scritture concorrenti ne chiudono uno, il lettore ignora in modo deterministico l'arco con l'ordine `(hlc, userId)` più alto e lo segnala nella GUI.
- Un riferimento a un ticket eliminato o inesistente si mostra come "non disponibile" e non blocca niente. I riferimenti restano dentro il progetto: nessun riferimento tra progetti.
- Eliminare un ticket padre non elimina le sub-issue, che restano senza padre.

### Descrizione

Ogni versione contiene il testo completo e la versione da cui è partita.

```json
{
  "...busta": "",
  "basedOn": "0001732829300000-0000_mar_q9z1",
  "body": "## Passi per riprodurre\n..."
}
```

`basedOn` è `null` nella prima versione.

### Commenti

Una sottocartella per commento; ogni modifica è una nuova versione completa.

```json
{
  "...busta": "",
  "commentId": "c1a2…-uuid",
  "body": "Riprodotto anche in UAT.",
  "deleted": false
}
```

### Allegati

Il binario non cambia mai. Le versioni del JSON gestiscono nome e visibilità; sostituire un file vuol dire caricare un nuovo allegato e disattivare il vecchio.

```json
{
  "...busta": "",
  "attachmentId": "a9b8…-uuid",
  "fileName": "log_errore.pdf",
  "originalName": "log errore: 28/11.pdf",
  "size": 48213,
  "sha256": "e3b0c442…",
  "active": true
}
```

Un allegato è scaricabile solo quando il file binario esiste con `size` e `sha256` corrispondenti: finché il sync non lo ha completato, o se l'hash non torna, la GUI lo segnala come "in sincronizzazione".

## Calcolo dello stato

Lo stato di ogni entità si ottiene con una sola funzione di riduzione sui suoi file, ordinati per `(hlc, userId)`. L'ordine di arrivo dei file non conta: tutti i client arrivano allo stesso risultato.

**LWW (Last-Writer-Wins):** per ogni valore vince la scrittura con la coppia `(hlc, userId)` più alta.

| Sezione | Unità LWW | Note |
| --- | --- | --- |
| Progetto | ogni singolo campo, compresi i campi di ogni stato | `key` è set-once: vince il primo; `done` non si elimina |
| Utenti | `displayName` | |
| Board | ogni campo della board e di ogni colonna | colonne diverse si salvano entrambe |
| Metadati | ogni singolo campo, compreso ogni `placement.<boardId>` | modifiche concorrenti a campi diversi si salvano entrambe |
| Descrizione | il testo intero | conflitto rilevato con `basedOn` |
| Commenti | il commento intero | ordine di visualizzazione = HLC della prima versione |
| Allegati | il JSON dell'allegato | il binario non partecipa |

**Liste (OR-set semplificato):** un valore è presente se esiste un `add` per quel valore con HLC maggiore di ogni `remove` per lo stesso valore. Due aggiunte concorrenti si salvano entrambe; una rimozione cancella solo le aggiunte che ha già visto. Vale per `labels`, `watchers` e `dependsOn`.

**Tombstone:** un ticket si elimina con `set: { deleted: true }`, una board, una colonna o uno stato con `deleted: true`, un commento con `deleted: true`, un allegato con `active: false`. Vedi *Eliminazione e archiviazione*.

**Conflitto sulla descrizione:** se due versioni hanno lo stesso `basedOn`, qualcuno ha modificato in contemporanea. Vince comunque l'HLC più alto. La GUI mostra a chi ha perso un avviso non bloccante con il diff e due azioni: "ripristina la mia" o "unisci a mano". Entrambe creano una nuova versione con `basedOn` uguale alla vincente.

**Relazioni:** dopo la riduzione dei metadati si applicano le regole su `parent` e `dependsOn` (nessun ciclo); le sub-issue e le dipendenze inverse ("blocca") si calcolano in H2 e non si scrivono mai.

## Eliminazione e archiviazione

**Eliminazione logica:** l'applicazione non cancella mai fisicamente dati di una entità (ticket, descrizioni, commenti, allegati, board, colonne, stati, utenti). Eliminare vuol dire scrivere un nuovo delta con il flag di tombstone (`deleted: true`, o `active: false` per gli allegati). Il flag si può riportare a `false` con un nuovo delta, quindi **ogni eliminazione è reversibile**: le entità eliminate sono nascoste dalle viste normali e consultabili in una vista "Eliminate", da cui si possono ripristinare. I binari degli allegati restano su disco. Una cancellazione fisica può avvenire solo fuori da Gira (SharePoint o OneDrive), con il versioning e il cestino di SharePoint come rete di sicurezza.

**Archiviazione (come Trello):** un ticket si archivia con `set: { archived: true }` ed è un'azione distinta dall'eliminazione, pensata per togliere di mezzo il lavoro concluso senza buttarlo.

- Una issue archiviata non compare nelle board né negli elenchi per default; si trova nella vista "Archiviate" (per progetto e, per le board, filtrabile per la colonna da cui proviene) e con filtri e ricerca quando si include esplicitamente l'archivio.
- La posizione in colonna (`placement.<boardId>`) e lo stato non cambiano: **ripristinare** (`archived: false`) rimette la issue dove era, nella stessa colonna di ogni board.
- L'archiviazione vale per tutto il progetto, non per una singola board: la issue sparisce da tutte le board.
- **Archivia una issue:** dal dettaglio o dal menu della card.
- **Archivia tutte le issue di una colonna:** azione del menu della colonna; archivia le issue valide che in quel momento stanno nella colonna (compresa la colonna di default per quelle senza `placement`) e non sono già archiviate. È un delta per issue; prima di eseguire si mostra il numero di issue coinvolte e si chiede conferma. Dopo l'azione la SPEC non tiene un "annulla" speciale: le issue si ripristinano dalla vista "Archiviate", anche in blocco per colonna di provenienza.
- L'archiviazione non si propaga: archiviare un padre non archivia le sub-issue, e una issue archiviata non conta come "conclusa" per le dipendenze (conta solo lo stato `final`).
- Una issue archiviata si può ancora commentare, modificare e ripristinare dal dettaglio; i watcher ricevono la novità come per qualsiasi altro cambio.

## Scrittura e lettura

**Scrittura:**

1. Calcola l'HLC (regola 1) e genera il nome `<hlc>_<userId>_<rand>.json`.
2. Scrivi il file una volta sola, completo. Se possibile scrivi su un nome temporaneo e rinomina; non è però una garanzia, perché il client di sync può propagare le due operazioni separatamente.
3. Non riscrivere, non rinominare e non cancellare mai un file esistente. Eccezioni: la compattazione dei delta già incorporati in uno snapshot e i file di presenza, che sono effimeri.

**Lettura difensiva:**

- Un file che non si parsa, o con `schemaVersion` sconosciuto, si salta e si ritenta alla scansione successiva.
- I file temporanei (`*.tmp`, `~$*`) e le copie di conflitto del sync (`*-NOMEPC.json`) si ignorano; le copie di conflitto si segnalano in un log diagnostico.
- Lo stato ricostruito sta in H2 in memoria: ogni file nuovo segnalato dal WatchService si applica in modo incrementale, e la SPA riceve l'aggiornamento via SSE.
- Oltre al WatchService, una scansione completa gira all'avvio e ogni 5 minuti, per recuperare gli eventi che il WatchService può perdere sulle cartelle sincronizzate.

**Presenza:** quando un utente apre la descrizione in modifica, il backend scrive `presence/<ticketUuid>_<userId>_<hlc>.json` con `expiresAt` a 5 minuti e la rinnova finché l'editor è aperto. Gli altri vedono "Marco sta modificando". È solo un avviso, non un lock: con il ritardo di sync non garantisce nulla. I file scaduti li cancella il loro autore.

## Watcher e novità

I watcher sono gli utenti nell'OR-set `watchers` del ticket. Le notifiche sono **solo in-app**: nessuna notifica di sistema, nessuna email.

- Con `autoWatch` attivo, creare un ticket o commentarlo aggiunge l'utente ai watcher.
- Una **novità** è un file di un altro autore (delta dei metadati, nuova versione della descrizione, commento, allegato) su un ticket seguito dall'utente, con HLC maggiore di `seen[ticketUuid]` in `state.json`. Se `seen` non ha la voce, vale l'HLC dell'`add` con cui l'utente ha iniziato a seguire il ticket.
- Aprire il ticket aggiorna `seen[ticketUuid]` all'HLC massimo visto; la pagina "Novità" e il badge sono calcolati in H2 dal backend locale e non si condividono.
- Le proprie modifiche non generano novità; la voce di `seen` di un ticket eliminato si pota.

## Compattazione e snapshot

Un solo client designato (master) compatta una volta al giorno alle 15:00, quando il PC di lavoro è acceso, **ogni progetto** monitorato in modo indipendente. Se a quell'ora è spento, la compattazione di un progetto parte al primo avvio successivo (vedi `lastCompaction` nella voce del progetto in `state.json`). Il backend la esegue con `@Scheduled(cron = "0 0 15 * * ?")`, solo se `master` è attivo. È solo un'ottimizzazione: se il master è spento il sistema resta corretto, solo più lento da caricare.

**Due livelli:**

- **Snapshot per ticket** (`meta/_snapshots/snapshot_<seq>.json`): stato corrente dei metadati e storico compresso delle modifiche (chi, cosa, quando) per l'audit.
- **Indice globale del progetto** (`index/index_<seq>.json`): stato corrente dei metadati di tutti i ticket del progetto. La lista e la board lo caricano con un solo file.

Descrizioni, commenti, allegati e i file di `project/`, `users/` e `boards/` non si compattano: sono pochi e piccoli, e tutte le versioni restano. La compattazione non rimuove mai un'entità eliminata o archiviata: gli snapshot e l'indice includono anche i ticket con `deleted` o `archived` a `true`, con il loro stato, e ne restano intatte descrizioni, commenti e allegati.

**Contenuto di uno snapshot:**

```json
{
  "schemaVersion": 1,
  "seq": 7,
  "includes": ["0001732829400123-0003_gio_k7f2", "..."],
  "state": { "...": "stato ridotto" },
  "maxHlc": "0001732829400123-0003"
}
```

**Regole:**

1. `includes` elenca esplicitamente gli id dei file incorporati. Chi legge applica sopra lo snapshot ogni delta non elencato, qualunque sia il suo HLC: un file arrivato in ritardo non si perde.
2. Ogni snapshot ha un nome nuovo (`seq + 1`) e non si sovrascrive mai. Si tiene almeno il precedente.
3. Un delta si cancella solo se è in uno snapshot che esiste da almeno 7 giorni. Senza questo periodo di grazia un client potrebbe ricevere la cancellazione prima del nuovo snapshot.
4. Lo snapshot è deterministico (stessi file in ingresso, stesso output), così un secondo compattatore occasionale non crea incoerenze.
5. Se esistono più snapshot, chi legge usa quello con `seq` più alto che riesce a parsare.

## Sicurezza, limiti e punti aperti

**Sicurezza e integrità:**

- `author` e lo `userId` nel nome sono dichiarati dal client. Per l'audit fa fede il `createdBy` di SharePoint, leggibile dalle proprietà del file.
- Chiunque abbia accesso alla libreria può modificare o cancellare file, e una cancellazione locale si propaga a tutti. Il versioning e il cestino di SharePoint fanno da backup.
- Nessuna autorizzazione applicativa: i permessi sono quelli della libreria (e quindi della cartella di ogni progetto).
- Il server locale ascolta solo su `127.0.0.1` e rifiuta ogni richiesta con `Origin` o `Host` diversi da `localhost:<port>`: protegge dalle richieste di altri siti aperti nel browser e dal DNS rebinding.
- La descrizione e i commenti sono Markdown: il rendering sanifica l'HTML, perché il contenuto viene da altri utenti.

**Limiti noti:**

- Con modifiche concorrenti allo stesso campo, una si perde senza avviso (descrizione esclusa, che ha l'avviso).
- La latenza dipende dal client OneDrive: da pochi secondi a minuti.
- Il client OneDrive soffre con molti file piccoli: la compattazione è necessaria in pratica sopra qualche centinaio di ticket.
- Stato e posizione in colonna sono indipendenti: cambiare lo stato dal dettaglio non sposta la card, e spostarla in una colonna senza regole non cambia lo stato.
- Nessuno spostamento di un ticket tra progetti, e nessun riferimento (padre, dipendenza) tra progetti.

**Punti aperti:**

- [ ] Ricerca full-text su descrizioni e commenti: indice locale o sezione nell'indice globale. ID visibile, titolo e label si cercano già dall'indice.
- [ ] Formato del `filter` di una board: nella v1 è sempre `null` (tutte le issue del progetto).
- [ ] Altre regole di colonna oltre `setStatus`.
- [ ] Ordinamento manuale delle card dentro una colonna (oggi per ultima modifica).
- [ ] Campi `priority`, `type`, `dueDate`.
- [ ] Migrazione dello schema quando `schemaVersion` sale.
