---
tags: [concept, linux, archivi]
date: 2026-11-03
---

# 📚 Archiviazione e Compressione

## 📖 Spiegazione

L'archiviazione e la compressione sono due tecniche distinte ma complementari impiegate per ottimizzare lo stoccaggio locale e il trasferimento dati:

- **Archiviazione:** aggrega file multipli o intere strutture di directory all'interno di un unico file contenitore, azzerando l'overhead di gestione e facilitando il trasporto. Di per sé non riduce le dimensioni dei dati.
- **Compressione:** riduce la dimensione fisica dei file mediante algoritmi che eliminano o codificano le informazioni ridondanti.

Spesso le due tecniche vengono combinate generando archivi compressi, che richiedono un processo inverso di decompressione ed estrazione (*un-archiving*).

## 🧩 Dettagli

### Metodologie di Compressione

- **Lossless (Senza perdita):** garantisce l'integrità assoluta dei dati. Il file ripristinato è bit-per-bit identico alla versione originaria. Risulta obbligatoria per codice sorgente, file di testo, documenti e registri di log.
- **Lossy (Con perdita):** elimina porzioni di dati marginali o impercettibili per massimizzare il risparmio di spazio. Il file decompresso differisce leggermente dall'originale. È applicata tipicamente ai formati multimediali (audio, video, immagini come JPEG).
- **Nota sulle iterazioni:** applicare algoritmi di compressione su file già compressi (es. immagini JPEG o archivi `.gz`) non comporta ulteriori riduzioni di spazio. Reiterare compressioni di tipo lossy provoca una degradazione irreversibile della qualità.

### Confronto Strumenti e Algoritmi di Compressione

| Strumento | Algoritmo | Estensioni | Caratteristiche |
| :--- | :--- | :--- | :--- |
| `gzip` / `gunzip` | Lempel-Ziv | `.gz` | Standard storico veloce e bilanciato. |
| `bzip2` / `bunzip2` | Burrows-Wheeler block sorting | `.bz`, `.bz2` | Compressione mediamente superiore a gzip, maggior uso di CPU. |
| `xz` / `unxz` | LZMA | `.xz` | Massima efficienza e tasso di compressione elevato, decompressione rapida. |
| `zip` / `unzip` | Deflate | `.zip` | Standard de facto Windows, preserva i file sorgenti. |

### Comportamento Distruttivo vs Non Distruttivo

- **Strumenti dedicati (`gzip`, `bzip2`, `xz`):** operano direttamente sul singolo file sostituendolo con la sua versione compressa e distruggendo il sorgente originario. Durante la decompressione (`gunzip`, `bunzip2`, `unxz`), l'archivio compresso viene rimosso a favore del file ripristinato.
- **Comandi integrati (`zip`, `tar`):** non distruggono i file sorgenti. `zip` crea una copia compressa autonoma; `tar` genera un archivio contenitore indipendente mantenendo intatti i file originali.

### Gestione delle Directory e Ricorsione

- `tar` include automaticamente le intere strutture gerarchiche e sottodirectory senza richiedere parametri opzionali dedicati.
- `zip` **non è ricorsivo di default**: indicando il nome di una cartella senza l'opzione `-r`, include unicamente la cartella vuota.

### Sicurezza e Percorsi Relativi in tar

Durante la creazione di un archivio a partire da percorsi assoluti, `tar` rimuove automaticamente lo slash iniziale (`/`), trasformando i puntamenti in percorsi relativi (`tar: Removing leading '/' from member names`). Questo impedisce che l'estrazione sovrascriva involontariamente file di sistema critici nelle loro locazioni assolute originali, estraendoli invece a partire dalla directory di lavoro corrente.

## 🔗 Comandi Correlati

- [[tar]]
- [[gzip]]
- [[gunzip]]
- [[bzip2]]
- [[bunzip2]]
- [[xz]]
- [[unxz]]
- [[zip]]
- [[unzip]]

