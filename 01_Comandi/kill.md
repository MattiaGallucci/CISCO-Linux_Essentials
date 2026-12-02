---
tags: [command, linux, processi]
aliases: []
date: 2026-12-02
---

# 🐧 kill

## 📖 Descrizione

Invia un segnale a un processo specifico (identificato tramite PID o Job ID) per terminarlo o gestirne l'esecuzione.

## 💻 Sintassi Base

```bash
kill <pid | %job_id>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Terminare un processo in background tramite il suo Job ID:**
  ```bash
  kill %3
  ```
- **Terminare un processo tramite il suo PID:**
  ```bash
  kill 134
  ```

## ⚠️ Note e Particolarità

Richiede obbligatoriamente un PID numerico o un Job ID preceduto da `%`. Per consultare l'elenco completo dei segnali numerici predefiniti in Linux, è possibile usare `man kill`.

## 🔗 Argomenti Correlati

- [[killall]] · [[pkill]] · [[ps]] · [[jobs]] · [[top]] · [[processi-e-multitasking]]
