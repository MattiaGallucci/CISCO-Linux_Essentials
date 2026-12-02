---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 sudo

## 📖 Descrizione

Permette a un utente autorizzato (appartenente al gruppo `sudo` o `wheel`) di eseguire un singolo comando assumendo i privilegi di un altro utente, di default `root`.

## 💻 Sintassi Base

```bash
sudo <comando> [argomenti]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Leggere un file protetto di sistema con privilegi di root:**
  ```bash
  sudo head /etc/shadow
  ```
- **Leggere le prime 3 righe di `/etc/shadow` tramite sudo:**
  ```bash
  sudo head -3 /etc/shadow
  ```

## ⚠️ Note e Particolarità

A differenza di `su`, richiede la password dell'utente corrente che lo esegue (non quella di `root`) e la memorizza per un periodo di grazia (circa 5-15 minuti). Ogni esecuzione viene registrata nei log di sistema per tracciabilità.

## 🔗 Argomenti Correlati

- [[su]] · [[id]] · [[head]] · [[account-utenti-e-gruppi]]
