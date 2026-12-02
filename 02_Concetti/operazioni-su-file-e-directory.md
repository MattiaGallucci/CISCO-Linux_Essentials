---
tags: [concept, linux, file-directory]
date: 2026-11-03
---

# 📚 Operazioni su File e Directory

## 📖 Spiegazione

In Linux la gestione ordinaria del filesystem comprende le attività fondamentali di creazione, copia, spostamento, ridenominazione ed eliminazione di file e directory. Tali operazioni richiedono particolare cautela a causa della natura permanente e non distruttiva/distruttiva dei comandi, dell'assenza di un cestino di sistema e delle regole specifiche di ricorsione sulle strutture ad albero.

## 🧩 Dettagli

### Irreversibilità e Prevenzione della Sovrascrittura
- **Assenza del Cestino:** L'eliminazione tramite il comando `rm` è definitiva e permanente. Il sistema non prevede alcuna cartella di cestino o comando nativo di recupero (*undelete*). L'uso di `rm` con caratteri jolly (wildcard) può portare alla perdita irreversibile di file.
- **Sovrascrittura Silenziosa:** Per impostazione predefinita, sia `cp` che `mv` sovrascrivono silenziosamente qualsiasi file di destinazione già esistente senza avvisare l'utente.
- **Opzione Interattiva (`-i`):** Interrompe l'operazione richiedendo conferma esplicita (`y`/`n`) per ogni file prima di procedere alla sovrascrittura o all'eliminazione.
- **Opzione No-Clobber (`-n`):** Nega a priori la sovrascrittura per tutti i file, saltando silenziosamente i file già presenti e completando il processo senza interruzioni.
- **Opzione Verbosa (`-v` / `--verbose`):** Stampa a video il log dettagliato delle operazioni effettuate, indicando l'origine e la destinazione formattate con una freccia (`origine -> destinazione`).

### Gestione delle Directory e Ricorsione
- **Copia di Directory (`cp -r` / `cp -R`):** Il comando `cp` ordinario rifiuta di copiare le directory (*omitting directory*). Per forzare la copia dell'intera struttura gerarchica (sottodirectory e file inclusi) è obbligatorio specificare il flag ricorsivo `-r` (o `-R`).
- **Spostamento di Directory (`mv`):** A differenza di `cp`, il comando `mv` sposta nativamente anche intere directory senza richiedere opzioni di ricorsione.
- **Rimozione di Directory (`rm -r` vs `rmdir`):**
  - `rmdir` permette di eliminare in sicurezza una o più directory esclusivamente se sono **completamente vuote**; se contengono elementi, restituisce l'errore `Directory not empty`.
  - `rm -r` forza l'eliminazione ricorsiva e distruttiva della cartella e di tutti i file e sottocartelle in essa contenuti.

### Metadati e Timestamp
- **Comportamento della Copia Standard:** Quando si clona un file, il nuovo file generato assume come orario di ultima modifica (*timestamp*) il momento esatto in cui è stata effettuata la copia.
- **Preservazione degli Attributi (`cp -p`):** L'opzione `-p` (*preserve*) fa sì che la copia mantenga i permessi, i proprietari e i timestamp originali del file sorgente.
- **Creazione di File Segnaposto (`touch`):** Consente di creare rapidamente file vuoti da 0 byte per predisporre segnaposti nel filesystem o aggiornare i timestamp di file preesistenti.

### Ridenominazione come Caso di Spostamento
Nei sistemi Linux standard non esiste un comando binario autonomo denominato `rename`. La ridenominazione dei file viene gestita direttamente tramite il comando `mv`, indicando un nuovo nome file nella stessa cartella oppure contestualmente al trasferimento in un'altra directory (oppure tramite `cp` per generare una copia con nome alternativo).

## 🔗 Comandi Correlati

- [[cp]]
- [[mv]]
- [[rm]]
- [[rmdir]]
- [[mkdir]]
- [[touch]]
- [[ls]]

