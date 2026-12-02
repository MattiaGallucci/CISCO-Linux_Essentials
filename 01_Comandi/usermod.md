---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 usermod

## 📖 Descrizione

Modifica le proprietà di un account utente esistente (gruppi, home directory, shell, nome di login, UID, blocco/sblocco).

## 💻 Sintassi Base

```bash
usermod [opzioni] <nome_utente>
```

## 🚩 Opzioni Principali

- `-c <COMMENTO>` → aggiorna il campo GECOS (es. nome reale).
- `-d <DIRECTORY>`, `--home <DIRECTORY>` → imposta una nuova directory home.
- `-e <DATA>`, `--expiredate <DATA>` → imposta la data di scadenza dell'account.
- `-f <GIORNI>`, `--inactive <GIORNI>` → imposta i giorni di tolleranza dopo la scadenza.
- `-g <GRUPPO>`, `--gid <GRUPPO>` → imposta il nuovo gruppo primario.
- `-G <GRUPPI>`, `--groups <GRUPPI>` → imposta i gruppi secondari (sovrascrive la lista esistente se usato senza `-a`).
- `-a`, `--append` → accoda l'utente ai gruppi specificati in `-G` senza rimuoverlo dai precedenti.
- `-h`, `--help` → mostra la guida del comando.
- `-l <NUOVO_NOME>`, `--login <NUOVO_NOME>` → rinomina l'account di login.
- `-L`, `--lock` → blocca l'accesso all'account utente.
- `-s <SHELL>`, `--shell <SHELL>` → specifica la nuova shell di accesso.
- `-u <NUOVO_UID>`, `--uid <NUOVO_UID>` → specifica un nuovo numero UID.
- `-U`, `--unlock` → sblocca un account precedentemente bloccato.

## 🚀 Utilizzi Pratici

- **Aggiungere un utente a un gruppo secondario preservando i gruppi esistenti:**
  ```bash
  usermod -aG development jane
  ```
- **Bloccare temporaneamente un account utente:**
  ```bash
  usermod -L student
  ```

## ⚠️ Note e Particolarità

Usare sempre `-aG` insieme per aggiungere gruppi secondari ed evitare di rimuovere l'utente dai gruppi precedenti. Modificare l'UID (`-u`) rende orfani i file già creati dall'utente; rinominare il login (`-l`) non causa problemi ai file ma fallisce se l'utente è attualmente connesso. Le modifiche ai gruppi diventano attive al login successivo.

## 🔗 Argomenti Correlati

- [[useradd]] · [[userdel]] · [[passwd]] · [[chage]] · [[gestione-utenti-e-gruppi]]
