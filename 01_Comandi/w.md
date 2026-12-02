---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-10-28
---

# 🐧 w

## 📖 Descrizione

Mostra l'elenco degli utenti correntemente autenticati sul sistema, insieme a informazioni sul tempo di attività della macchina (uptime), carico medio e processi in esecuzione.

## 💻 Sintassi Base

```bash
w [opzioni] [utente]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Visualizzare gli utenti attualmente autenticati e la loro attività:**
  ```bash
  w
  ```

## ⚠️ Note e Particolarità

L'output include l'orario corrente, il tempo di attività del sistema (uptime), il numero totale di utenti connessi e la media del carico di sistema (load average). Per ciascun utente espone dettagli quali nome account (`USER`), terminale associato (`TTY`), orario di login (`LOGIN@`), tempo di inattività (`IDLE`), utilizzo CPU (`JCPU`, `PCPU`) e processo attivo (`WHAT`).

## 🔗 Argomenti Correlati

- [[cli-vs-gui]]

