---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-11-08
---

# 🐧 bash

## 📖 Descrizione

Interprete di comandi standard (Bourne Again Shell) dei sistemi GNU/Linux, utilizzato sia per sessioni interattive da terminale sia per l'esecuzione di script.

## 💻 Sintassi Base

```bash
bash [opzioni] [script]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Eseguire uno script invocando direttamente l'interprete:**
  ```bash
  bash sample.sh
  ```
- **Eseguire uno script passando il file come argomento a bash:**
  ```bash
  bash script.sh
  ```

## ⚠️ Note e Particolarità

Quando uno script viene avviato passando il file come argomento a `bash`, non è richiesto che il file possieda i permessi di esecuzione (`chmod +x`) e il sistema ignorerà totalmente l'eventuale direttiva presente nella riga di shebang (`#!`), eseguendo lo script direttamente con la shell invocata.

## 🔗 Argomenti Correlati

- [[sh]] · [[chmod]] · [[scripting-di-shell]] · [[ambienti-shell-ed-editor]]

