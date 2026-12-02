---
tags: [command, linux, processi]
aliases: []
date: 2026-12-02
---

# 🐧 top

## 📖 Descrizione

Offre un'interfaccia interattiva a tutto schermo che monitora e aggiorna dinamicamente in tempo reale l'elenco dei processi in esecuzione e le statistiche globali di sistema (load average, CPU, RAM e Swap).

## 💻 Sintassi Base

```bash
top
```

## 🚩 Opzioni Principali

Comandi interattivi utilizzabili durante l'esecuzione:
- `k` (o `K`) → interrompe un processo chiedendo il PID e il numero del segnale da inviare (default `15` SIGTERM; `9` SIGKILL per terminazione forzata).
- `r` (o `R`) → modifica la priorità di esecuzione del processo (niceness, da `-20` massima a `19` minima).
- `q` → chiude l'interfaccia interattiva di `top` e torna al prompt.

## 🚀 Utilizzi Pratici

- **Avviare il monitoraggio interattivo dei processi in tempo reale:**
  ```bash
  top
  ```

## ⚠️ Note e Particolarità

Di default ordina i processi in base al consumo decrescente di CPU. Per la modifica della priorità (renice), gli utenti standard possono solo abbassarla (valori più alti), mentre solo `root` può aumentarla (valori negativi).

## 🔗 Argomenti Correlati

- [[ps]] · [[free]] · [[kill]] · [[processi-e-multitasking]]
