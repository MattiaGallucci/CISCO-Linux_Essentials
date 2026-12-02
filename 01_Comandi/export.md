---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-10-28
---

# 🐧 export

## 📖 Descrizione

Converte una variabile locale in variabile d'ambiente globale, oppure assegna ed esporta direttamente un nuovo parametro rendendolo accessibile ai processi figli della shell.

## 💻 Sintassi Base

```bash
export [nome[=valore]]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Promuovere una variabile locale già esistente a variabile globale d'ambiente:**
  ```bash
  export variable1
  ```
- **Dichiarare contestualmente una nuova variabile ed esportarla nell'ambiente:**
  ```bash
  export variable2='Else'
  ```

## ⚠️ Note e Particolarità

Le variabili esportate tramite riga di comando hanno validità effimera e limitata alla sessione corrente della shell: alla chiusura del terminale non vengono preservate, a meno di non scriverle nei file di profilo della shell.

## 🔗 Argomenti Correlati

- [[env]] · [[unset]] · [[variabili-di-shell-e-ambiente]]

