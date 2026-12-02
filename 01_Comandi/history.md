---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-10-28
---

# 🐧 history

## 📖 Descrizione

Stampa a video l'elenco cronologico e numerato dei comandi eseguiti all'interno della shell Bash, supportando operatori speciali per il richiamo rapido e la ri-esecuzione.

## 💻 Sintassi Base

```bash
history [n]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Visualizzare la cronologia completa dei comandi:**
  ```bash
  history
  ```
- **Limitare l'output alle ultime 3 istruzioni eseguite:**
  ```bash
  history 3
  ```
- **Limitare l'output alle ultime 5 istruzioni eseguite:**
  ```bash
  history 5
  ```
- **Eseguire direttamente il comando identificato dal numero di riga specificato:**
  ```bash
  !3
  ```
- **Ricaricare ed eseguire il nono comando della lista:**
  ```bash
  !9
  ```
- **Eseguire il terzo comando a ritroso dal fondo della cronologia:**
  ```bash
  !-3
  ```
- **Ripetere immediatamente l'ultimo comando eseguito:**
  ```bash
  !!
  ```
- **Eseguire l'occorrenza più recente di un comando specificato per nome:**
  ```bash
  !ls
  ```

## ⚠️ Note e Particolarità

La capienza complessiva della cronologia in memoria è controllata dalla variabile d'ambiente `HISTSIZE`. Oltre al comando `history`, la cronologia può essere navigata interattivamente sul prompt utilizzando le frecce direzionali *Su* e *Giù*, con supporto all'inline editing (*Sinistra*, *Destra*, *Home*, *End*, *Backspace*, *Canc*).

## 🔗 Argomenti Correlati

- [[variabili-di-shell-e-ambiente]] · [[ambienti-shell-ed-editor]]

