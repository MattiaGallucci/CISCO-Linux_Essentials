---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 groupmod

## 📖 Descrizione

Modifica le proprietà di un gruppo esistente, consentendo di rinominarlo o di cambiarne il GID.

## 💻 Sintassi Base

```bash
groupmod [opzioni] <nome_gruppo>
```

## 🚩 Opzioni Principali

- `-n <nuovo_nome>` → rinomina il gruppo esistente.
- `-g <nuovo_gid>` → modifica il GID numerico associato al gruppo.

## 🚀 Utilizzi Pratici

- **Rinominare il gruppo `sales` in `clerks`:**
  ```bash
  groupmod -n clerks sales
  ```
- **Modificare il GID del gruppo `clerks` in 10003:**
  ```bash
  groupmod -g 10003 clerks
  ```

## ⚠️ Note e Particolarità

Rinominare un gruppo (`-n`) non causa problemi di accesso ai file. Modificare il GID (`-g`) è invece un'operazione pericolosa perché i file associati al vecchio GID diventano **file orfani** (individuabili con `find / -nogroup`).

## 🔗 Argomenti Correlati

- [[groupadd]] · [[groupdel]] · [[find]] · [[gestione-utenti-e-gruppi]]
