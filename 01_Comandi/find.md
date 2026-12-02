---
tags: [command, linux, file-directory]
aliases: []
date: 2026-11-08
---

# 🐧 find

## 📖 Descrizione

Esegue ricerche avanzate di file e directory nel filesystem in tempo reale, scansionando la gerarchia a partire dal percorso specificato in base a criteri di corrispondenza come il nome.

## 💻 Sintassi Base

```bash
find <percorso> [criteri/opzioni]
```

## 🚩 Opzioni Principali

- `-name <pattern>` → cerca elementi il cui nome corrisponde al pattern o alla stringa specificata.

## 🚀 Utilizzi Pratici

- **Cercare file nella home directory che contengono una determinata parola nel nome:**
  ```bash
  find ~ -name "*bash*"
  ```
- **Cercare un file specifico all'interno di una directory di sistema:**
  ```bash
  find /etc -name hosts
  ```
- **Isolare e reindirizzare i messaggi di errore di permessi su un file dedicato:**
  ```bash
  find /etc -name hosts 2> err.txt
  ```
- **Separare simultaneamente l'output corretto e gli errori in due file distinti:**
  ```bash
  find /etc -name hosts > std.out 2> std.err
  ```
- **Reindirizzare sia l'output standard che gli errori nello stesso file tramite 2>&1:**
  ```bash
  find /etc -name hosts > find.out 2>&1
  ```

## ⚠️ Note e Particolarità

A differenza di strumenti indicizzati come `locate`, `find` effettua una scansione dinamica in tempo reale delle cartelle. Quando viene eseguito da un utente non privilegiato su directory di sistema protette (come `/etc/ssl/private`), genera errori di "Permission denied" che viaggiano sullo standard error (descrittore 2).

## 🔗 Argomenti Correlati

- [[locate]] · [[whereis]] · [[indicizzazione-e-ricerca-file]] · [[reindirizzamento-e-pipeline]]

