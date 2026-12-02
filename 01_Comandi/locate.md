---
tags: [command, linux, file-directory]
aliases: []
date: 2026-11-01
---

# 🐧 locate

## 📖 Descrizione

Effettua una ricerca rapida di file e directory all'interno del file system interrogando un database statico precompilato.

## 💻 Sintassi Base

```bash
locate [opzioni] <stringa>
```

## 🚩 Opzioni Principali

- `-c` → restituisce esclusivamente il conteggio numerico delle corrispondenze trovate.
- `-b` → limita la ricerca al solo *basename* (il nome finale del file, escludendo il percorso delle directory).

## 🚀 Utilizzi Pratici

- **Ricercare percorsi contenenti una stringa generica:**
  ```bash
  locate gshadow
  ```
- **Localizzare tutti i file e directory associati a un termine:**
  ```bash
  locate crontab
  ```
- **Contare il numero totale di corrispondenze trovate:**
  ```bash
  locate -c passwd
  ```
- **Contare le corrispondenze limitandosi al solo nome file (basename):**
  ```bash
  locate -c -b passwd
  ```
- **Cercare corrispondenze esatte sul basename tramite escape con backslash:**
  ```bash
  locate -b "\passwd"
  ```
- **Limitare la ricerca al nome file per un percorso specifico:**
  ```bash
  locate -b /etc/crontab
  ```

## ⚠️ Note e Particolarità

Interroga un database indicizzato (aggiornato periodicamente tramite `updatedb`), motivo per cui i file creati o spostati di recente potrebbero non comparire nei risultati. L'output è filtrato in base ai permessi dell'utente corrente: le directory inaccessibili in lettura non mostrano il proprio contenuto nei risultati (salvo esecuzione come utente root).

## 🔗 Argomenti Correlati

- [[updatedb]] · [[whereis]] · [[which]] · [[indicizzazione-e-ricerca-file]]

