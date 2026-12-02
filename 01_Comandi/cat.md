---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-11-03
---

# 🐧 cat

## 📖 Descrizione

Visualizza il contenuto di file di testo stampandolo direttamente sullo standard output a terminale.

## 💻 Sintassi Base

```bash
cat [opzioni] [file]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Leggere e stampare a video il contenuto di un file di testo:**
  ```bash
  cat example.txt
  ```
- **Mettersi in ascolto sullo standard input (STDIN) da tastiera e ristamparlo a video:**
  ```bash
  cat
  ```
- **Creare e scrivere in un nuovo file catturando l'input digitato da tastiera:**
  ```bash
  cat > new.txt
  ```
- **Visualizzare il contenuto di un file di account di sistema:**
  ```bash
  cat /etc/passwd
  ```

## ⚠️ Note e Particolarità

Permette l'ispezione immediata del contenuto di file di testo a terminale; nel capitolo viene impiegato per verificare rapidamente le modifiche e l'avvenuta sovrascrittura di file.

## 🔗 Argomenti Correlati

- [[echo]] · [[ls]] · [[cp]] · [[less]] · [[more]] · [[head]] · [[tail]] · [[tr]] · [[reindirizzamento-e-pipeline]]

