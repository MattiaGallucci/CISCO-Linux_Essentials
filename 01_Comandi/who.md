---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 who

## 📖 Descrizione

Mostra l'elenco degli utenti attualmente autenticati nel sistema, indicando il terminale utilizzato (`tty` o `pts`), la data/ora di accesso e l'eventuale origine della connessione.

## 💻 Sintassi Base

```bash
who [opzioni]
```

## 🚩 Opzioni Principali

- `-b` → visualizza la data e l'ora dell'ultimo avvio del sistema.
- `-r` → mostra il runlevel attuale.

## 🚀 Utilizzi Pratici

- **Visualizzare gli utenti attualmente connessi al sistema:**
  ```bash
  who
  ```

## ⚠️ Note e Particolarità

Legge i dati dal file volatile `/var/log/utmp` (a differenza di `last`, che legge lo storico da `/var/log/wtmp`).

## 🔗 Argomenti Correlati

- [[w]] · [[last]] · [[account-utenti-e-gruppi]]
