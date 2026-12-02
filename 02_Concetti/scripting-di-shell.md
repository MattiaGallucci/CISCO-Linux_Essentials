---
tags: [concept, linux, shell-scripting]
date: 2026-11-08
---

# 📚 Scripting di Shell

## 📖 Spiegazione

Uno script di shell è un file di testo contenente una sequenza ordinata di comandi che la shell interpreta ed esegue come se fossero digitati manualmente a terminale. Consente di automatizzare procedure ripetitive, combinare strumenti di sistema e implementare logiche dinamiche di controllo.

## 🧩 Dettagli

### Modalità di Esecuzione di uno Script
Esistono due approcci principali per avviare uno script:
1. **Passaggio come argomento a una shell:**
   ```bash
   bash script.sh
   sh script.sh
   ```
   - L'interprete specificato processa direttamente le istruzioni del file.
   - Non sono richiesti permessi di esecuzione sul file (è sufficiente il permesso di lettura).
   - L'eventuale direttiva presente nello shebang viene completamente ignorata.
2. **Esecuzione diretta come programma autonomo:**
   ```bash
   ./script.sh
   ```
   - Richiede l'assegnazione esplicita del permesso di esecuzione (es. `chmod +x script.sh` o `chmod a+x script.sh`), altrimenti il sistema restituisce l'errore `Permission denied`.
   - È obbligatorio anteporre `./` se il file risiede nella cartella di lavoro corrente, poiché la directory attuale non appartiene al percorso di ricerca `$PATH`.
   - Il kernel legge ed applica l'interprete dichiarato nella riga di shebang.

### Lo Shebang (`#!`)
- È la primissima riga di testo di uno script eseguibile e inizia con i caratteri `#!` (chiamati *hash* e *bang* o *crunchbang*), seguiti dal percorso assoluto dell'interprete:
  ```bash
  #!/bin/bash
  ```
- Costituisce lo standard di sistema in ambiente UNIX/Linux per indicare al sistema operativo quale interprete debba elaborare il codice (usato anche per Python, Perl, Ruby).
- Se lo script viene richiamato tramite esecuzione diretta, il sistema avvia l'interprete indicato nello shebang.

### La Variabile PATH e l'Uso di `./`
- Per ragioni di sicurezza, Linux non include la directory di lavoro corrente (`.`) nell'elenco dei percorsi definiti nella variabile `$PATH`.
- Se si digita il nome dello script senza prefisso (es. `script.sh`), la shell restituisce un errore di comando non trovato.
- Spostando lo script all'interno di una cartella registrata nel `$PATH` (ad esempio `~/bin` o `/home/utente/bin`), lo script può essere eseguito digitando semplicemente il suo nome da qualunque punto del file system.

### Convenzioni e Commenti
- Negli script shell, qualsiasi testo che segue il carattere cancelletto `#` è considerato un commento ed è ignorato dalla shell durante l'esecuzione.
- La scrittura degli script richiede l'uso di editor di testo puro da console (quali `nano` o `vi`), poiché gli elaboratori di testo da ufficio introducono formattazioni incompatibili.

## 🔗 Comandi Correlati

- [[bash]]
- [[sh]]
- [[chmod]]
- [[nano]]
- [[vi]]
- [[echo]]
- [[read]]

