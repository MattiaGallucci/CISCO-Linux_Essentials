---
tags: [command, linux, file-directory]
aliases: []
date: 2026-11-03
---

# 🐧 rm

## 📖 Descrizione

Elimina in modo definitivo e permanente file e directory dal file system.

## 💻 Sintassi Base

```bash
rm [opzioni] <file...>
```

## 🚩 Opzioni Principali

- `-i` → modalità interattiva (*interactive*); forza una richiesta di conferma (`y`/`n`) per ogni singolo file prima dell'eliminazione.
- `-r` → rimozione ricorsiva (*recursive*); consente di eliminare directory e l'intero albero gerarchico di file e sottocartelle in esse contenuto.

## 🚀 Utilizzi Pratici

- **Eliminare un singolo file in modo permanente senza conferma:**
  ```bash
  rm sample
  ```
- **Eliminare un file duplicato nella cartella di lavoro corrente:**
  ```bash
  rm hosts.copy
  ```
- **Eliminare selettivamente file corrispondenti a un pattern richiedendo conferma interattiva per ciascuno:**
  ```bash
  rm -i *.txt
  ```
- **Rimuovere una cartella e l'intero suo albero gerarchico in modalità ricorsiva:**
  ```bash
  rm -r Videos
  ```
- **Eliminare un file specifico di test:**
  ```bash
  rm hosts
  ```
- **Eliminare più file contemporaneamente in un unico comando:**
  ```bash
  rm hosts newname
  ```
- **Eliminare ricorsivamente una cartella creata per esercitazione e tutti i relativi contenuti:**
  ```bash
  rm -r Myetc
  ```

## ⚠️ Note e Particolarità

L'eliminazione con `rm` è definitiva e irreversibile: nei sistemi Linux non esiste un cestino né un comando nativo di ripristino. Di default, `rm` è inibito sull'eliminazione delle directory e si arresta con l'errore `Is a directory`, a meno che non venga specificata l'opzione ricorsiva `-r`. L'utilizzo combinato del comando `rm` con caratteri jolly (globbing) senza l'opzione interattiva `-i` è estremamente pericoloso e può causare perdite di dati disastrose.

## 🔗 Argomenti Correlati

- [[rmdir]] · [[cp]] · [[mv]] · [[mkdir]] · [[operazioni-su-file-e-directory]] · [[wildcard-e-globbing]]

