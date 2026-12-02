---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 useradd

## 📖 Descrizione

Crea un nuovo account utente aggiornando i database di sistema (`/etc/passwd`, `/etc/shadow`, `/etc/group`) e configurando la relativa home directory, oppure visualizza/modifica i valori predefiniti.

## 💻 Sintassi Base

```bash
useradd [opzioni] <nome_utente>
```

## 🚩 Opzioni Principali

- `-D` → visualizza (o modifica, se abbinata ad altri parametri come `-f 30`) le impostazioni predefinite in `/etc/default/useradd`.
- `-u <uid>` → forza l'assegnazione di uno specifico UID numerico.
- `-g <gruppo>` → specifica il gruppo primario (nome o GID).
- `-G <gruppi>` → assegna l'utente a uno o più gruppi secondari preesistenti (separati da virgole senza spazi).
- `-m` → obbliga la creazione della home directory.
- `-d <directory>` → specifica un percorso personalizzato per la home directory (usato con `-m`).
- `-b <base_dir>` → specifica una directory base diversa da `/home` (usato con `-m`).
- `-k <skel_dir>` → specifica una skeleton directory diversa da `/etc/skel` (va sempre usata con `-m`).
- `-s <shell>` → imposta la shell di accesso (es. `/bin/bash` o `/sbin/nologin`).
- `-c <commento>` → popola il campo GECOS (es. nome reale dell'utente).

## 🚀 Utilizzi Pratici

- **Visualizzare le impostazioni predefinite di `useradd`:**
  ```bash
  useradd -D
  ```
- **Modificare il parametro predefinito `INACTIVE` a 30 giorni:**
  ```bash
  useradd -D -f 30
  ```
- **Creare un utente con UID, gruppo primario, gruppi secondari, home e commento:**
  ```bash
  useradd -u 1009 -g users -G sales,research -m -c 'Jane Doe' jane
  ```
- **Creare un utente specificando una skeleton directory personalizzata:**
  ```bash
  useradd -mk /home/sysadmin jane
  ```

## ⚠️ Note e Particolarità

Richiede privilegi di `root`. L'account appena creato rimane temporaneamente bloccato (`!` in `/etc/shadow`) finché non gli viene assegnata una password con `passwd`.

## 🔗 Argomenti Correlati

- [[usermod]] · [[userdel]] · [[passwd]] · [[gestione-utenti-e-gruppi]]
