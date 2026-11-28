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
