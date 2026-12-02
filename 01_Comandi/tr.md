---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-11-08
---

# 🐧 tr

## 📖 Descrizione

Traduce, sostituisce o converte insiemi di caratteri leggendo unicamente dallo standard input (STDIN) e inviando il risultato allo standard output (STDOUT).

## 💻 Sintassi Base

```bash
tr [opzioni] <set1> [set2]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Convertire interattivamente caratteri minuscoli in maiuscoli da tastiera:**
  ```bash
  tr 'a-z' 'A-Z'
  tr a-z A-Z
  ```
- **Convertire set di caratteri iniettando un file tramite reindirizzamento dello standard input (<):**
  ```bash
  tr 'a-z' 'A-Z' < example.txt
  tr a-z A-Z < myfile
  ```
- **Combinare reindirizzamento in ingresso e in uscita per convertire e salvare i risultati:**
  ```bash
  tr 'a-z' 'A-Z' < example.txt > newexample.txt
  ```
- **Convertire da maiuscolo a minuscolo l'input da tastiera salvandolo direttamente su file:**
  ```bash
  tr A-Z a-z > myfile
  ```

## ⚠️ Note e Particolarità

Non accetta nomi di file direttamente come argomenti sulla riga di comando (es. `tr 'a-z' 'A-Z' example.txt` produce l'errore `tr: extra operand`). Richiede tassativamente l'uso del reindirizzamento dello standard input (`<`) o di una pipeline (`|`). In modalità interattiva, l'immissione si interrompe con `Ctrl+D` o `Ctrl+C`.

## 🔗 Argomenti Correlati

- [[cat]] · [[reindirizzamento-e-pipeline]]

