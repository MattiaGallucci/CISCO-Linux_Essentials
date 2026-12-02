---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 passwd

## 📖 Descrizione

Imposta o modifica la password di un account utente nel file `/etc/shadow`.

## 💻 Sintassi Base

```bash
passwd [nome_utente]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Cambiare la propria password (utente standard):**
  ```bash
  passwd
  ```
- **Impostare o forzare il cambio password per un altro utente (come root):**
  ```bash
  passwd student
  ```

## ⚠️ Note e Particolarità

Un utente standard può cambiare solo la propria password rispettando tutte le regole di complessità (massimo 3 tentativi errati). L'utente `root` può impostare la password per qualsiasi utente ignorando le regole di complessità (viene mostrato solo un avviso `BAD PASSWORD`).

## 🔗 Argomenti Correlati

- [[chage]] · [[useradd]] · [[usermod]] · [[gestione-utenti-e-gruppi]]
