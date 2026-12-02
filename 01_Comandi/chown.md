---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 chown

## 📖 Descrizione

Modifica l'utente proprietario e/o il gruppo proprietario di un file o di una directory.

## 💻 Sintassi Base

```bash
chown <utente>[:gruppo] <file_o_directory>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Cambiare solo l'utente proprietario di un file:**
  ```bash
  chown jane /tmp/filetest1
  ```
- **Cambiare simultaneamente utente e gruppo proprietario:**
  ```bash
  chown jane:users /tmp/filetest2
  ```
- **Cambiare solo il gruppo proprietario (usando `.` o `:`):**
  ```bash
  chown .users /tmp/filetest1
  ```

## ⚠️ Note e Particolarità

Utilizzabile esclusivamente dall'amministratore (`root`), ad eccezione della modifica del solo gruppo (`chown :gruppo` o `chown .gruppo`), consentita anche all'utente proprietario verso un gruppo di cui è membro.

## 🔗 Argomenti Correlati

- [[chgrp]] · [[chmod]] · [[stat]] · [[permessi-e-proprieta-file]]
