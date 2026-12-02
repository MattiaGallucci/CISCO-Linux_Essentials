---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 groupdel

## 📖 Descrizione

Elimina definitivamente un gruppo esistente dal sistema.

## 💻 Sintassi Base

```bash
groupdel <nome_gruppo>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Eliminare il gruppo `clerks`:**
  ```bash
  groupdel clerks
  ```

## ⚠️ Note e Particolarità

Richiede privilegi di `root`. Il sistema impedisce l'eliminazione di un gruppo se risulta essere il gruppo primario di almeno un utente. I file posseduti dal gruppo eliminato non vengono cancellati ma diventano file orfani.

## 🔗 Argomenti Correlati

- [[groupadd]] · [[groupmod]] · [[find]] · [[gestione-utenti-e-gruppi]]
