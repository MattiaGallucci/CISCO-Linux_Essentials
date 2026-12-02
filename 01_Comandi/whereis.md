---
tags: [command, linux, file-directory]
aliases: []
date: 2026-11-01
---

# 🐧 whereis

## 📖 Descrizione

Individua il percorso assoluto dei file binari eseguibili e delle relative pagine di manuale associate a un comando.

## 💻 Sintassi Base

```bash
whereis <comando>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Individuare i percorsi dell'eseguibile e delle pagine di manuale di un comando:**
  ```bash
  whereis ls
  ```
- **Localizzare percorsi binari e manuali compressi per la gestione password:**
  ```bash
  whereis passwd
  ```

## ⚠️ Note e Particolarità

A differenza di comandi di ricerca generici, `whereis` filtra selettivamente l'albero del file system restituendo solo i file eseguibili di sistema (es. collocati in percorsi standard come `/bin` o `/usr/bin`) e la documentazione compressa delle man pages (file `.gz` in `/usr/share/man`).

## 🔗 Argomenti Correlati

- [[which]] · [[locate]] · [[man]] · [[indicizzazione-e-ricerca-file]] · [[documentazione-di-sistema]]

