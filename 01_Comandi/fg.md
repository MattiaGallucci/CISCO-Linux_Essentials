---
tags: [command, linux, processi]
aliases: []
date: 2026-12-02
---

# 🐧 fg

## 📖 Descrizione

Riporta un processo (job) dal background al primo piano (foreground), restituendogli il controllo del terminale.

## 💻 Sintassi Base

```bash
fg %<job_id>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Portare il job numero 1 in primo piano:**
  ```bash
  fg %1
  ```

## ⚠️ Note e Particolarità

Finché il processo è in foreground, il terminale rimane bloccato fino al completamento o alla sospensione (`Ctrl+Z`) / interruzione (`Ctrl+C`) del processo.

## 🔗 Argomenti Correlati

- [[bg]] · [[jobs]] · [[processi-e-multitasking]]
