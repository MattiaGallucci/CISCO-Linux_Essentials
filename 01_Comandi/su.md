---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 su

## 📖 Descrizione

Consente di cambiare utente nella sessione corrente, tipicamente utilizzato per elevare i privilegi passando all'utente amministratore (`root`).

## 💻 Sintassi Base

```bash
su [-] [utente]
```

## 🚩 Opzioni Principali

- `-` → avvia una shell di login completa per l'utente di destinazione.
- `-l`, `--login` → forme equivalenti a `-` per avviare una login shell caricando ambiente, variabili e profilo del nuovo utente.

## 🚀 Utilizzi Pratici

- **Passare all'utente amministratore root:**
  ```bash
  su
  ```
- **Passare all'utente root caricandone l'ambiente di login:**
  ```bash
  su -
  ```

## ⚠️ Note e Particolarità

Richiede l'inserimento della password dell'utente di destinazione (es. `root`).

## 🔗 Argomenti Correlati

- [[lastb]] · [[whoami]] · [[sudo]] · [[id]] · [[account-utenti-e-gruppi]]
