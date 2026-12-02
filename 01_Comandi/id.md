---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 id

## 📖 Descrizione

Stampa le informazioni dettagliate sull'identità di un utente: UID, GID del gruppo primario ed elenco di tutti i gruppi secondari a cui appartiene.

## 💻 Sintassi Base

```bash
id [opzioni] [nomeutente]
```

## 🚩 Opzioni Principali

- `-g` → stampa esclusivamente il numero del GID (gruppo primario).
- `-G` → stampa l'elenco numerico di tutti i gruppi a cui l'utente appartiene (primario e secondari).

## 🚀 Utilizzi Pratici

- **Visualizzare UID, GID e gruppi dell'utente corrente:**
  ```bash
  id
  ```
- **Visualizzare le informazioni di un account specifico:**
  ```bash
  id root
  ```
- **Estrarre solo il GID primario in formato numerico:**
  ```bash
  id -g
  ```
- **Estrarre tutti i GID (primario e secondari) in formato numerico:**
  ```bash
  id -G
  ```

## ⚠️ Note e Particolarità

Utile come verifica rapida dopo aver cambiato identità tramite `su` o `sudo`.

## 🔗 Argomenti Correlati

- [[su]] · [[sudo]] · [[whoami]] · [[account-utenti-e-gruppi]]
