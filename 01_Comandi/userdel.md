---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 userdel

## 📖 Descrizione

Elimina un account utente dai database di sistema.

## 💻 Sintassi Base

```bash
userdel [opzioni] <nome_utente>
```

## 🚩 Opzioni Principali

- `-r` → eliminazione completa: rimuove anche la directory home dell'utente, il suo contenuto e la coda di posta locale.

## 🚀 Utilizzi Pratici

- **Eliminare l'account preservando la directory home e i file:**
  ```bash
  userdel jane
  ```
- **Eliminare l'account insieme alla sua directory home e ai file personali:**
  ```bash
  userdel -r student
  ```

## ⚠️ Note e Particolarità

Richiede privilegi di `root`. Senza `-r`, i file nella home restano sul disco come file orfani. Anche con `-r`, eventuali file creati dall'utente al di fuori della propria home non vengono eliminati.

## 🔗 Argomenti Correlati

- [[useradd]] · [[usermod]] · [[find]] · [[gestione-utenti-e-gruppi]]
