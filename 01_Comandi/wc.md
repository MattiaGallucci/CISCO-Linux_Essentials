---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-11-08
---

# 🐧 wc

## 📖 Descrizione

Calcola e stampa statistiche sul numero di righe, parole e byte contenuti in uno o più file di testo, oppure nell'input ricevuto tramite standard input o pipeline.

## 💻 Sintassi Base

```bash
wc [opzioni] [file...]
```

## 🚩 Opzioni Principali

- `-l` → visualizza unicamente il conteggio delle righe (*lines*).
- `-w` → visualizza unicamente il conteggio delle parole (*words*).
- `-c` → visualizza unicamente il conteggio dei byte (*bytes*).

## 🚀 Utilizzi Pratici

- **Visualizzare il conteggio di righe, parole e byte per più file e la riga di totale combinato:**
  ```bash
  wc /etc/passwd /etc/passwd-
  ```
- **Contare il numero di elementi o righe generati da un comando tramite pipe:**
  ```bash
  ls /etc/ | wc -l
  ```

## ⚠️ Note e Particolarità

Di default, se invocato senza opzioni, stampa tre colonne nell'ordine: righe, parole e byte. L'opzione `-l` è particolarmente preziosa nelle pipeline per quantificare rapidamente elenchi di dati o risultati di filtri.

## 🔗 Argomenti Correlati

- [[sort]] · [[cut]] · [[reindirizzamento-e-pipeline]]

