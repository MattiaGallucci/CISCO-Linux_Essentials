---
tags: [command, linux, shell-scripting]
aliases: ["["]
date: 2026-11-08
---

# 🐧 test

## 📖 Descrizione

Valuta condizioni logiche, confronta valori numerici o stringhe di testo e verifica lo stato e il tipo di file nel file system, restituendo codice di uscita 0 (vero) o diverso da 0 (falso).

## 💻 Sintassi Base

```bash
test <espressione>
# oppure tramite l'alias con parentesi quadre:
[ <espressione> ]
```

## 🚩 Opzioni Principali

- `-f <file>` → verifica se il percorso specificato esiste ed è un file regolare.
- `-d <dir>` → verifica se il percorso specificato esiste ed è una directory.
- `!` → operatore logico di negazione (NOT), inverte l'esito del test (es. `! -f`).
- `-eq` → confronto numerico di uguaglianza (*equal*).
- `-ne` → confronto numerico di disuguaglianza (*not equal*).
- `-lt` → confronto numerico di minoranza stretta (*less than*).
- `-le` → confronto numerico di minoranza o uguaglianza (*less or equal*).
- `=` → confronto di uguaglianza tra stringhe di testo.
- `!=` → confronto di disuguaglianza tra stringhe di testo.

## 🚀 Utilizzi Pratici

- **Verificare l'esistenza di un file regolare:**
  ```bash
  [ -f /path/file ]
  ```
- **Verificare l'esistenza di una directory:**
  ```bash
  [ -d /path/dir ]
  ```
- **Verificare che un file non esista tramite operatore NOT:**
  ```bash
  [ ! -f /path/file ]
  ```
- **Confrontare due valori numerici per verificare se sono uguali:**
  ```bash
  [ 1 -eq 1 ]
  ```
- **Confrontare due valori numerici per verificare se sono diversi:**
  ```bash
  [ 1 -ne 2 ]
  ```
- **Verificare se una variabile numerica è inferiore a una soglia:**
  ```bash
  test $age -lt 16
  ```
- **Verificare una condizione numerica con la sintassi a parentesi quadre:**
  ```bash
  [ $age -lt 16 ]
  ```
- **Valutare una condizione minore o uguale all'interno di un ciclo while:**
  ```bash
  while [ $num -le 100 ]; do ... done
  ```
- **Confrontare due stringhe di testo:**
  ```bash
  [ "$1" = "hello" ]
  ```
- **Verificare la disuguaglianza tra due stringhe di testo:**
  ```bash
  [ "a" != "b" ]
  ```

## ⚠️ Note e Particolarità

Il comando `[` è un alias/link diretto a `test`. Quando si usano le parentesi quadre `[ ]`, è **obbligatorio** lasciare uno spazio vuoto dopo la parentesi aperta `[` e prima della parentesi chiusa `]`, altrimenti la shell segnala un errore di sintassi poiché interpreta la parentesi attaccata all'argomento come un comando inesistente. Gli operatori aritmetici (`-eq`, `-ne`, `-lt`, `-le`) e quelli per le stringhe (`=`, `!=`) sono distinti per prevenire ambiguità di tipo.

## 🔗 Argomenti Correlati

- [[costrutti-condizionali-e-cicli]] · [[scripting-di-shell]] · [[operatori-di-controllo]]

