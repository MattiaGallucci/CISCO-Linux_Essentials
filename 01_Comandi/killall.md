---
tags: [command, linux, processi]
aliases: []
date: 2026-12-02
---

# 🐧 killall

## 📖 Descrizione

Termina simultaneamente tutti i processi attivi generati da un determinato eseguibile, specificandone il nome.

## 💻 Sintassi Base

```bash
killall <nome_programma>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Terminare tutti i processi `ping` attivi sul sistema:**
  ```bash
  killall ping
  ```

## ⚠️ Note e Particolarità

Utile quando si hanno numerosi processi identici aperti e si desidera chiuderli tutti in un solo colpo senza specificare ogni singolo PID o Job ID.

## 🔗 Argomenti Correlati

- [[kill]] · [[pkill]] · [[jobs]] · [[processi-e-multitasking]]
