---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 umask

## 📖 Descrizione

Visualizza o imposta la maschera dei permessi predefiniti che viene sottratta dai permessi massimi di base (`666` per i file, `777` per le directory) alla creazione di nuovi elementi.

## 💻 Sintassi Base

```bash
umask [nuovo_valore]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Visualizzare il valore attuale della maschera:**
  ```bash
  umask
  ```
- **Impostare una nuova maschera per la sessione corrente:**
  ```bash
  umask 027
  ```

## ⚠️ Note e Particolarità

Eseguire `umask <valore>` altera la maschera solo per la sessione corrente del terminale; per renderla permanente occorre dichiararla nel file `.bashrc` dell'utente. Linux non assegna mai il permesso di esecuzione ai file appena creati.

## 🔗 Argomenti Correlati

- [[chmod]] · [[touch]] · [[mkdir]] · [[permessi-e-proprieta-file]]
