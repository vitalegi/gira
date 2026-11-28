# gira

Un Jira che gira ovunque.

Gira è un ticketing simil Jira per piccoli team (circa 10 persone per progetto) che non hanno un server né un tool di ticketing, ma hanno SharePoint. Lo storage condiviso è una cartella SharePoint sincronizzata da OneDrive su ogni PC: niente server centrale, niente database condiviso.

## Come funziona

- Ogni cartella sincronizzata monitorata è un **progetto** con la sua chiave, le sue issue e le sue board kanban; un'installazione può monitorarne più di una.
- Ogni PC esegue un'istanza locale: un backend **Quarkus** che serve anche la SPA **Vue**, in ascolto solo su `127.0.0.1`.
- Il backend legge e scrive la cartella sincronizzata. Ogni modifica è un nuovo file JSON, scritto una volta sola e mai sovrascritto.
- Le modifiche concorrenti si risolvono da sole con **HLC + Last-Writer-Wins**: tutti i client arrivano allo stesso stato senza lock né merge.
- Lo stato dei ticket viene ricostruito a ogni avvio in un **H2 in memoria**; le informazioni locali da conservare stanno in `%LOCALAPPDATA%\Gira\state.json`.
- Un client designato compatta ogni giorno alle 15:00 i file dei metadati in snapshot e in un indice globale, per caricare la board velocemente.

## Prerequisiti

- Una libreria SharePoint del team sincronizzata in locale con OneDrive.
- La cartella `gira/` impostata su **"Mantieni sempre su questo dispositivo"** (niente file segnaposto di Files On-Demand).
- Possibilità di eseguire un processo locale in ascolto su `localhost` (native image GraalVM oppure jar con runtime `jlink`, senza Java installato).

## Documentazione

- [Specifica dello storage](docs/SPEC.md): struttura delle cartelle, modello dati, HLC, calcolo dello stato, compattazione.
- [Registro delle decisioni](docs/DECISIONS.md): le scelte di architettura e le alternative scartate.

## Stato

In progettazione: specifica definita (storage, progetti, board, issue, watcher), implementazione da avviare.
