---
tags: [command, linux, rete]
aliases: []
date: 2026-12-02
---

# 🐧 ssh

## 📖 Descrizione

Avvia una connessione remota sicura verso un host tramite protocollo SSH.

## 💻 Sintassi Base

```bash
ssh [utente@]<host>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Connettersi via SSH alla macchina locale:**
  ```bash
  ssh localhost
  ```
- **Connettersi a una macchina remota specificando un utente diverso:**
  ```bash
  ssh bob@test
  ```

## ⚠️ Note e Particolarità

I tentativi di autenticazione SSH (inclusi quelli falliti) vengono registrati nei file di log di sicurezza (`/var/log/auth.log` o `/var/log/secure`).
Al primo collegamento verso un host, l'impronta della chiave RSA viene salvata in `~/.ssh/known_hosts`. Se l'identità dell'host cambia (es. reinstallazione del server o attacco man-in-the-middle), `ssh` blocca la connessione con un avviso; in caso di cambio legittimo si può rimuovere la voce da `~/.ssh/known_hosts`. Per chiudere la sessione remota si usa `exit`.

## 🔗 Argomenti Correlati

- [[tail]] · [[file-di-log-e-rotazione]]
