# Gira – Specifica dello storage su file system condiviso

28/11/2026 · Giorgio Vitale

## Contesto e principi

Gira è un ticketing simil Jira per circa 10 utenti per progetto, senza server centrale: lo storage è una cartella SharePoint sincronizzata da OneDrive su ogni PC. Lo stato di ogni ticket converge da solo su tutti i client, senza lock e senza merge obbligatori.

Principi:

- **Write-once:** ogni file si scrive una volta e non si modifica né si sovrascrive più.
- **Ordine logico con HLC:** tutte le modifiche si ordinano per (hlc, userId), mai per orologio di sistema.
- **LWW ovunque:** per ogni valore vince la scrittura con l'ordine più alto. Niente DAG.
- **Compattazione opzionale:** snapshot e indici velocizzano la lettura, ma il sistema è corretto anche senza.
- **Lettore difensivo:** un file illeggibile si ignora e si riprova più tardi, non blocca nulla.

## Architettura e accesso ai file

Ogni PC esegue un'istanza locale di Gira: un backend Quarkus che serve anche la SPA Vue. Il backend legge e scrive la cartella sincronizzata da OneDrive; non c'è un server centrale né Graph API.

| Componente | Ruolo | Persistenza |
| --- | --- | --- |
| Backend Quarkus | Accesso ai file con `java.nio`, `WatchService` sulla cartella, REST + SSE verso la SPA, compattazione con `@Scheduled` | nessuna propria |
| SPA Vue | Build statica servita da Quarkus (`META-INF/resources`); parla solo con il backend locale | nessuna |
| H2 in memoria | Stato ricostruito dei ticket, usato per board, filtri e ricerche | nessuna: si ricostruisce a ogni avvio |
| `state.json` locale | Configurazione e informazioni da conservare tra un avvio e l'altro | file in `%LOCALAPPDATA%\Gira\` |
| Cartella sincronizzata | Unica fonte di verità condivisa | SharePoint via OneDrive |

**Contenuto di `state.json`:**

```json
{
  "schemaVersion": 1,
  "userId": "gio",
  "giraPath": "C:\\Users\\gio\\Intesa\\Team - Gira\\gira",
  "port": 8765,
  "master": true,
  "hlc": "0001732829400123-0003",
  "lastCompaction": "2026-11-28T14:00:00Z"
}
```

- `userId` si propone dal `user.name` di Windows alla prima esecuzione e poi non si cambia.
- `state.json` sta fuori dalla cartella sincronizzata e si riscrive con file temporaneo + `ATOMIC_MOVE`: è l'unico file sovrascritto, perché è locale.
- L'`hlc` si salva prima di confermare ogni scrittura nella cartella condivisa.

**Avvio:**

1. Legge `state.json`.
2. Carica in H2 l'ultimo indice globale e ci applica i delta dei metadati non inclusi.
3. Allinea l'HLC al massimo trovato.
4. Avvia il `WatchService`; descrizioni, commenti e allegati di un ticket si caricano in H2 alla prima apertura.
5. Se `master` è attivo e l'ultima compattazione è di oltre 24 ore fa, compatta subito.

**Distribuzione:**

- Native image GraalVM (un solo `.exe`, senza Java sul PC) oppure jar con runtime ridotto da `jlink`.
- Avvio automatico al login con un collegamento in `shell:startup`.
- Bind solo su `127.0.0.1`, porta da `state.json`.
- La cartella `gira/` va impostata su "Mantieni sempre su questo dispositivo", per evitare file segnaposto di Files On-Demand.

Verifiche da fare prima di partire:

- [ ] Un eseguibile non firmato lanciato dalla cartella utente non è bloccato da AppLocker o dall'antivirus.
- [ ] Un processo può restare in ascolto su `localhost`.
- [ ] La libreria SharePoint del team si sincronizza in locale e accetta "Mantieni sempre su questo dispositivo".
- [ ] In alternativa: accesso alle Liste SharePoint o a Graph, che renderebbero superflua questa architettura.

## Identificativi

| Identificativo | Formato | Uso |
| --- | --- | --- |
| Ticket (chiave interna) | UUID v4, immutabile | Nome della cartella e riferimenti tra file |
| Ticket (ID visibile) | `PREFISSO_UTENTE-NNNN`, es. `GIO-0042` | Solo per mostrarlo e cercarlo |
| Commento, allegato | UUID v4 | Nome della sottocartella |
| Versione (file) | `<hlc>_<userId>_<rand>` | Id univoco del delta, usato negli snapshot e in `basedOn` |

L'ID visibile si calcola come massimo `NNNN` esistente per quel prefisso + 1, cercando tra i ticket presenti. Con due PC dello stesso utente può nascere un duplicato: la verità resta l'UUID, e la GUI mostra il duplicato con un suffisso (es. `GIO-0042·2`).

`rand` sono 4 caratteri base36 casuali: garantiscono l'unicità anche se lo stesso utente scrive da due PC con lo stesso HLC.

## HLC (Hybrid Logical Clock)

Ogni scrittura ha un HLC `(l, c)`: `l` è un epoch in millisecondi, `c` è un contatore logico. L'HLC non scende mai sotto i valori già visti dal client, anche se l'orologio del PC è indietro.

**Serializzazione:** `l` su 16 cifre con zeri davanti, `-`, `c` su 4 cifre. Esempio: `0001732829400123-0003`. L'ordine alfabetico coincide con l'ordine logico.

**Regole** (stato locale `(l, c)`):

1. **Scrittura:** `now = Date.now()`. Se `now > l` allora `l = now, c = 0`, altrimenti `c = c + 1`. Il nuovo delta prende `(l, c)`.
2. **Lettura di un delta altrui `(l', c')`:** se `l' > l` allora `l = l', c = c'`; se `l' == l` allora `c = max(c, c')`. La scrittura successiva passa dalla regola 1 e finisce quindi dopo ciò che si è visto.
3. **Ordine totale:** si confronta `(hlc, userId)`; lo `userId` serve solo per i pareggi.

**Persistenza:** lo stato `(l, c)` sta in state.json e si salva prima di confermare ogni scrittura. All'avvio si allinea al massimo HLC trovato tra i file letti.

Per la visualizzazione `l` si mostra come data, con un errore pari alla deriva degli orologi dei client.

## Struttura delle cartelle

Ogni ticket è una cartella con il suo UUID e quattro sezioni indipendenti. Indice globale e presenza stanno fuori dai ticket.

```text
gira/
├── index/
│   └── index_<seq>.json                 # stato corrente di tutti i ticket (snapshot)
├── presence/
│   └── <ticketUuid>_<userId>_<hlc>.json # "sta modificando", con scadenza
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
- Il percorso completo deve restare sotto i 400 caratteri: per questo la cartella del ticket è solo l'UUID, senza ID visibile.
- Il nome originale di un allegato sta nel suo JSON; su disco va il nome sanificato.
- I `<seq>` degli snapshot hanno 6 cifre con zeri davanti (`index_000007.json`).

## Modello dati

Ogni file ha la stessa busta; cambia solo il contenuto specifico della sezione.

```json
{
  "schemaVersion": 1,
  "ticketId": "7f3c…-uuid",
  "hlc": "0001732829400123-0003",
  "author": "gio"
}
```

L'id del file è il suo nome senza estensione. L'HLC si ripete dentro il file: il nome da solo non basta come fonte. Per l'autore fa fede il `createdBy` di SharePoint (vedi Sicurezza).

### Metadati

Solo i campi cambiati. `set` per i valori singoli, `add`/`remove` per le liste.

```json
{
  "...busta": "",
  "set": { "status": "IN_PROGRESS", "assignee": "mar" },
  "add": { "labels": ["bug"] },
  "remove": { "labels": ["ui"] }
}
```

| Campo | Tipo | Regola |
| --- | --- | --- |
| `visibleId` | stringa | LWW, scritto solo alla creazione |
| `title` | stringa | LWW |
| `status` | enum | LWW |
| `priority` | enum | LWW |
| `type` | enum (bug, task, story…) | LWW |
| `assignee`, `reporter` | userId | LWW |
| `dueDate` | data ISO `YYYY-MM-DD` | LWW |
| `labels` | lista di stringhe | OR-set semplificato |
| `deleted` | booleano | LWW (tombstone) |

Il primo delta di un ticket contiene tutti i campi iniziali.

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

## Calcolo dello stato

Lo stato di ogni entità si ottiene con una sola funzione di riduzione sui suoi file, ordinati per `(hlc, userId)`. L'ordine di arrivo dei file non conta: tutti i client arrivano allo stesso risultato.

**LWW (Last-Writer-Wins):** per ogni valore vince la scrittura con la coppia `(hlc, userId)` più alta.

| Sezione | Unità LWW | Note |
| --- | --- | --- |
| Metadati | ogni singolo campo | modifiche concorrenti a campi diversi si salvano entrambe |
| Descrizione | il testo intero | conflitto rilevato con `basedOn` |
| Commenti | il commento intero | ordine di visualizzazione = HLC della prima versione |
| Allegati | il JSON dell'allegato | il binario non partecipa |

**Liste (OR-set semplificato):** un valore è presente se esiste un `add` per quel valore con HLC maggiore di ogni `remove` per lo stesso valore. Due aggiunte concorrenti si salvano entrambe; una rimozione cancella solo le aggiunte che ha già visto.

**Tombstone:** un ticket si cancella con `set: { deleted: true }`, un commento con `deleted: true`, un allegato con `active: false`. I file non si cancellano; li rimuove solo la compattazione.

**Conflitto sulla descrizione:** se due versioni hanno lo stesso `basedOn`, qualcuno ha modificato in contemporanea. Vince comunque l'HLC più alto. La GUI mostra a chi ha perso un avviso non bloccante con il diff e due azioni: "ripristina la mia" o "unisci a mano". Entrambe creano una nuova versione con `basedOn` uguale alla vincente.

## Scrittura e lettura

**Scrittura:**

1. Calcola l'HLC (regola 1) e genera il nome `<hlc>_<userId>_<rand>.json`.
2. Scrivi il file una volta sola, completo. Se possibile scrivi su un nome temporaneo e rinomina; non è però una garanzia, perché il client di sync può propagare le due operazioni separatamente.
3. Non riscrivere, non rinominare e non cancellare mai un file esistente (unica eccezione: la compattazione).

**Lettura difensiva:**

- Un file che non si parsa, o con `schemaVersion` sconosciuto, si salta e si ritenta alla scansione successiva.
- I file temporanei (`*.tmp`, `~$*`) e le copie di conflitto del sync (`*-NOMEPC.json`) si ignorano; le copie di conflitto si segnalano in un log diagnostico.
- Lo stato ricostruito sta in H2 in memoria: ogni file nuovo segnalato dal WatchService si applica in modo incrementale, e la SPA riceve l'aggiornamento via SSE.
- Oltre al WatchService, una scansione completa gira all'avvio e ogni 5 minuti, per recuperare gli eventi che il WatchService può perdere sulle cartelle sincronizzate.

**Presenza:** quando un utente apre la descrizione in modifica, il backend scrive `presence/<ticketUuid>_<userId>_<hlc>.json` con `expiresAt` a 5 minuti e la rinnova finché l'editor è aperto. Gli altri vedono "Marco sta modificando". È solo un avviso, non un lock: con il ritardo di sync non garantisce nulla. I file scaduti li cancella il loro autore.

## Compattazione e snapshot

Un solo client designato (master) compatta una volta al giorno alle 15:00, quando il PC di lavoro è acceso. Se a quell'ora è spento, la compattazione parte al primo avvio successivo (vedi `lastCompaction` in `state.json`). Il backend la esegue con `@Scheduled(cron = "0 0 15 * * ?")`, solo se `master` è attivo. È solo un'ottimizzazione: se il master è spento il sistema resta corretto, solo più lento da caricare.

**Due livelli:**

- **Snapshot per ticket** (`meta/_snapshots/snapshot_<seq>.json`): stato corrente dei metadati e storico compresso delle modifiche (chi, cosa, quando) per l'audit.
- **Indice globale** (`index/index_<seq>.json`): stato corrente dei metadati di tutti i ticket. La board lo carica con un solo file.

Descrizioni, commenti e allegati non si compattano: tutte le versioni restano.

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
- Nessuna autorizzazione applicativa: i permessi sono quelli della libreria.
- Il server locale ascolta solo su `127.0.0.1` e rifiuta ogni richiesta con `Origin` o `Host` diversi da `localhost:<port>`: protegge dalle richieste di altri siti aperti nel browser e dal DNS rebinding.

**Limiti noti:**

- Con modifiche concorrenti allo stesso campo, una si perde senza avviso (descrizione esclusa, che ha l'avviso).
- La latenza dipende dal client OneDrive: da pochi secondi a minuti.
- Il client OneDrive soffre con molti file piccoli: la compattazione è necessaria in pratica sopra qualche centinaio di ticket.

**Punti aperti:**

- [ ] Notifiche (assegnazione, menzioni): nessun meccanismo previsto.
- [ ] Ricerca full-text su descrizioni e commenti: indice locale o sezione nell'indice globale.
- [ ] Elenco utenti e prefissi: file di configurazione del progetto o lista fissa.
- [ ] Workflow degli stati: transizioni libere o vincolate.
- [ ] Migrazione dello schema quando `schemaVersion` sale.
