---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 groupadd

## 📖 Descrizione

Crea un nuovo gruppo locale nel sistema aggiornando `/etc/group` (e `/etc/gshadow`).

## 💻 Sintassi Base

```bash
groupadd [opzioni] <nome_gruppo>
```

## 🚩 Opzioni Principali

- `-g <gid>` → forza l'assegnazione di uno specifico GID numerico al nuovo gruppo.
- `-r` → crea un gruppo di sistema, assegnando un GID riservato inferiore alla soglia degli utenti standard (es. < 500 o < 1000).

## 🚀 Utilizzi Pratici

- **Creare un nuovo gruppo con GID sequenziale automatico:**
  ```bash
  groupadd development
  ```
- **Creare un gruppo imponendo manualmente il GID 1005:**
  ```bash
  groupadd -g 1005 research
  ```
- **Creare un gruppo di sistema:**
  ```bash
  groupadd -r sales
  ```

## ⚠️ Note e Particolarità

Richiede privilegi di `root`. Per compatibilità, i nomi dei gruppi dovrebbero iniziare con `a-z` o `_`, non superare i 16 caratteri e non terminare con `-`.

## 🔗 Argomenti Correlati

- [[groupmod]] · [[groupdel]] · [[getent]] · [[gestione-utenti-e-gruppi]]
