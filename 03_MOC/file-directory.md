---
tags: [moc, linux, file-directory]
date: 2026-10-28
---

# 🗺️ MOC - File e Directory

## 🐧 Comandi
- [[ls]] - Elenca file e directory con attributi, opzioni di ordinamento e dettagli estesi.
- [[pwd]] - Stampa a video il percorso assoluto della cartella di lavoro corrente.
- [[cd]] - Comando interno per modificare e navigare la directory di lavoro corrente.
- [[whereis]] - Individua i percorsi dei file binari eseguibili e delle relative pagine di manuale.
- [[locate]] - Cerca file e directory nell'intero file system interrogando un database statico precompilato.
- [[updatedb]] - Aggiorna manualmente il database indicizzato utilizzato da locate (richiede root).
- [[cp]] - Copia file e directory ricorsivamente (-r), con opzioni interattive (-i), no-clobber (-n) e preservazione attributi (-p).
- [[mv]] - Sposta e rinomina file e directory con supporto a sovrascrittura protetta (-i, -n) e modalità verbosa (-v).
- [[rm]] - Elimina definitivamente file e directory ricorsivamente (-r) con richiesta di conferma (-i).
- [[rmdir]] - Rimuove in modo sicuro directory vuote.
- [[mkdir]] - Crea una o più nuove directory nel percorso indicato.
- [[touch]] - Crea file vuoti (0 byte) o aggiorna i timestamp di accesso e modifica.
- [[find]] - Esegue ricerche avanzate di file e directory nel filesystem in tempo reale in base a criteri di corrispondenza.
- [[file]] - Determina e mostra il tipo di un file (testo, binario, dati).
- [[stat]] - Mostra i metadati completi di un file o directory (inode, permessi ottali, timestamp).

## 📚 Concetti
- [[indicizzazione-e-ricerca-file]] - Ricerca su database statico, aggiornamento indici e localizzazione di binari e man pages.
- [[gerarchia-del-filesystem]] - Struttura ad albero unificata, directory radice, partizioni, home directory, case-sensitivity e inode.
- [[percorsi-assoluti-e-relativi]] - Navigazione con percorsi assoluti da radice e relativi da directory corrente, scorciatoie (., .., ~) e dot files.
- [[wildcard-e-globbing]] - Metacaratteri jolly (*, ?, []) per il filtraggio e prevenzione dell'esplorazione directory con flag -d.
- [[operazioni-su-file-e-directory]] - Regole di manipolazione, prevenzione della sovrascrittura, rimozione irreversibile e ricorsione.

