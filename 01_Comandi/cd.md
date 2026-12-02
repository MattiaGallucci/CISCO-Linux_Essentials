---
tags: [command, linux, file-directory]
aliases: []
date: 2026-10-28
---

# 🐧 cd

## 📖 Descrizione

Consente di navigare e modificare la directory di lavoro corrente all'interno del file system.

## 💻 Sintassi Base

```bash
cd [directory]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Navigare verso un percorso specifico nel file system:**
  ```bash
  cd /bin
  ```
- **Tornare alla propria Home directory senza specificare argomenti:**
  ```bash
  cd
  ```
- **Spostarsi nella directory radice (root) del sistema con percorso assoluto:**
  ```bash
  cd /
  ```
- **Tornare alla propria Home directory tramite l'espansione della tilde:**
  ```bash
  cd ~
  ```
- **Spostarsi nella directory Home di uno specifico utente:**
  ```bash
  cd ~root
  ```
- **Navigare verso una cartella di sistema tramite percorso assoluto:**
  ```bash
  cd /home
  ```
- **Navigare verso una gerarchia profonda tramite percorso assoluto:**
  ```bash
  cd /home/sysadmin/Documents/School/Art
  ```
- **Navigare in una sottodirectory tramite percorso relativo elementare:**
  ```bash
  cd School
  ```
- **Risalire di un livello nella gerarchia (directory genitrice/padre):**
  ```bash
  cd ..
  ```
- **Eseguire uno spostamento relativo combinato per cambiare ramo:**
  ```bash
  cd ../dict
  ```
- **Risalire di due livelli gerarchici e discendere simultaneamente in una cartella parallela:**
  ```bash
  cd ../../Downloads
  ```

## ⚠️ Note e Particolarità

Rappresenta un tipico comando integrato (*shell builtin*): viene interpretato ed eseguito direttamente dal codice interno della shell, senza dover ricercare o avviare file binari esterni nel disco.

## 🔗 Argomenti Correlati

- [[pwd]] · [[ls]] · [[tipologie-di-comandi]] · [[gerarchia-del-filesystem]] · [[percorsi-assoluti-e-relativi]] · [[mkdir]] · [[operazioni-su-file-e-directory]]

