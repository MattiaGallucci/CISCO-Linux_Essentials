---
tags: [concept, linux, shell-scripting]
date: 2026-10-28
---

# 📚 Quoting ed Escape

## 📖 Spiegazione

In Bash, i meccanismi di quoting (virgolette) e il carattere di escape permettono di controllare il modo in cui la shell interpreta ed espande i metacaratteri speciali (come caratteri jolly/glob, simboli di variabile, spazi e istruzioni annidate).

## 🧩 Dettagli

### Meccanismi di Quoting

| Strumento | Sintassi | Comportamento della Shell |
| :--- | :--- | :--- |
| **Doppi Apici** (*Double Quotes*) | `"testo"` | **Protezione parziale:** inibisce l'espansione dei caratteri jolly o globbing (`*`, `?`, `[]`), ma **mantiene attiva** la risoluzione delle variabili (`$`) e la sostituzione dei comandi. |
| **Singoli Apici** (*Single Quotes*) | `'testo'` | **Protezione totale:** disabilita l'interpretazione di *qualsiasi* carattere o simbolo speciale. L'intero contenuto viene trattato come puro testo letterale invariato. |
| **Backslash (Escape)** | `\x` | **Protezione puntuale:** applica la regola del singolo apice esclusivamente al singolo carattere immediatamente adiacente, neutralizzandone la valenza speciale. |

### Sostituzione di Comando (Command Substitution)
Permette di eseguire un programma o comando all'interno della riga di un altro comando, catturandone l'output testuale standard e iniettandolo come argomento dell'istruzione chiamante:
- **Sintassi classica (Backtick):** `` `comando` ``
- **Sintassi moderna:** `$(comando)` (garantisce maggiore chiarezza visiva e supporta agevolmente l'annidamento).

### Comportamento Combinato ed Esempi Pratici
- **Inibizione Glob:**
  - `echo D*` espande tutti i file e cartelle che iniziano con D.
  - `echo "D*"` stampa letteralmente la stringa `D*`.
- **Risoluzione Variabili:**
  - `echo "Il path è $PATH"` espande e stampa il percorso effettivo del sistema.
  - `echo 'Il costo è $100'` stampa letteralmente `$100` senza tentare di espandere la variabile `$1`.
- **Escape Selettivo in Scenari Misti:**
  - `echo The service costs \$1 and the path is $PATH` inibisce l'espansione di `$1` preservando la normale risoluzione di `$PATH`.

## 🔗 Comandi Correlati

- [[echo]]
- [[date]]

