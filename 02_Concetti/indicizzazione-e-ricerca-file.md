---
tags: [concept, linux, file-directory]
date: 2026-11-01
---

# 📚 Indicizzazione e Ricerca File

## 📖 Spiegazione

Nel sistema operativo Linux la localizzazione di file, directory e binari può essere effettuata con differenti approcci a seconda dell'obiettivo: interrogando un catalogo statico precompilato per ottenere risposte istantanee sull'intero filesystem (`locate`), oppure eseguendo ricerche selettive volte a individuare i soli percorsi di file eseguibili e relative pagine di manuale (`whereis`).

## 🧩 Dettagli

### Ricerca Indicizzata con Database Statico
- **Funzionamento di `locate`:** Non scansiona le partizioni del disco in tempo reale, ma interroga un database centrale precompilato. Questo consente una velocità di ricerca quasi immediata anche su dischi molto capienti.
- **Aggiornamento con `updatedb`:** Il database viene tipicamente aggiornato a cadenza giornaliera (durante la notte) da un processo automatico. I file creati, rinominati o spostati dopo l'ultimo aggiornamento non compariranno nelle ricerche finché il database non viene rigenerato manualmente da `root` con `updatedb`.
- **Filtro dei permessi:** `locate` nasconde i file collocati all'interno di directory per cui l'utente corrente non possiede i permessi di lettura, preservando la riservatezza tra account. L'utente amministratore (root) non è soggetto a tale restrizione.
- **Raffinamento dei risultati:**
  - Opzione `-b` (*basename*): limita il confronto solo al nome finale del file escludendo i componenti del percorso di directory.
  - Carattere di escape `\`: anteposto al termine cercato (es. `\passwd`) forza una corrispondenza esatta, scartando i nomi che contengono la stringa come sottostringa.
  - Opzione `-c`: restituisce unicamente il conteggio numerico delle occorrenze invece della lista completa dei percorsi.

### Localizzazione Mirata di Eseguibili e Manuali
- **Comando `whereis`:** A differenza delle ricerche generiche nel file system, filtra selettivamente il sistema restituendo unicamente i percorsi in cui risiedono i binari eseguibili (es. `/bin`, `/usr/bin`) e i file di documentazione man compressi in formato `.gz` (es. `/usr/share/man`).

## 🔗 Comandi Correlati

- [[locate]]
- [[updatedb]]
- [[whereis]]
- [[which]]

