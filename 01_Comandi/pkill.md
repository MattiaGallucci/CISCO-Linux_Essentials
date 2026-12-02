---
tags: [command, linux, processi]
aliases: []
date: 2026-12-02
---

# 🐧 pkill

## 📖 Descrizione

Invia un segnale a tutti i processi attivi il cui nome corrisponde a quello specificato, permettendo di terminarli senza conoscerne il PID.

## 💻 Sintassi Base

```bash
pkill [-segnale] <nome_processo>
```

## 🚩 Opzioni Principali

- `-15` → invia il segnale 15 (`SIGTERM`, terminazione pulita) ai processi corrispondenti.

## 🚀 Utilizzi Pratici

- **Inviare il segnale 15 (SIGTERM) a tutti i processi `sleep` attivi:**
  ```bash
  pkill -15 sleep
  ```

## ⚠️ Note e Particolarità

N/D

## 🔗 Argomenti Correlati

- [[kill]] · [[killall]] · [[ps]] · [[processi-e-multitasking]]
