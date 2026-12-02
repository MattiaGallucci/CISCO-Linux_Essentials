---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 getent

## 📖 Descrizione

Interroga i database di sistema (come `passwd` o `group`) estraendo informazioni sia dai file locali (`/etc/passwd`, `/etc/group`) sia da eventuali directory server di rete centralizzati (es. LDAP o Active Directory).

## 💻 Sintassi Base

```bash
getent <database> <chiave>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Cercare le informazioni di un utente nel database `passwd`:**
  ```bash
  getent passwd sysadmin
  ```
- **Cercare le informazioni di un gruppo nel database `group`:**
  ```bash
  getent group mail
  ```

## ⚠️ Note e Particolarità

Preferibile rispetto a `grep` su `/etc/passwd` o `/etc/group` in ambienti aziendali con autenticazione centralizzata.

## 🔗 Argomenti Correlati

- [[grep]] · [[id]] · [[account-utenti-e-gruppi]]
