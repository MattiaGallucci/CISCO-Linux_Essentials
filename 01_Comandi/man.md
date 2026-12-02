---
tags: [command, linux, altro]
aliases: []
date: 2026-11-01
---

# 🐧 man

## 📖 Descrizione

Visualizza le pagine di manuale (Man Pages) ufficiali del sistema, descrivendo la sintassi formale, le opzioni operative e le caratteristiche di comandi, file e componenti di sistema.

## 💻 Sintassi Base

```bash
man [sezione] <nome_comando|termine>
```

## 🚩 Opzioni Principali

- `-f` → ricerca le corrispondenze esatte del termine specificato restituendo le sezioni disponibili e la descrizione sintetica (equivalente al comando `whatis`).
- `-k` → ricerca la parola chiave specificata all'interno dei nomi e delle descrizioni di tutte le pagine di manuale (equivalente al comando `apropos`).

## 🚀 Utilizzi Pratici

- **Visualizzare il manuale di un comando (sezione predefinita):**
  ```bash
  man ls
  ```
- **Consultare la pagina di manuale per la gestione di data e ora:**
  ```bash
  man date
  ```
- **Forzare l'apertura del manuale in una specifica sezione numerata:**
  ```bash
  man 5 passwd
  ```
- **Verificare le sezioni disponibili e la descrizione sintetica per un termine:**
  ```bash
  man -f passwd
  ```
- **Ricercare per parola chiave tra tutti i manuali di sistema:**
  ```bash
  man -k copy
  ```
- **Cercare manuali correlati alla gestione delle password:**
  ```bash
  man -k password
  ```

## ⚠️ Note e Particolarità

L'output viene aperto tramite un programma visualizzatore (pager), tipicamente `less`. All'interno del visualizzatore è possibile scorrere il testo con le frecce o la barra spaziatrice, effettuare ricerche con `/termine`, navigare tra le corrispondenze con `n` (successivo) e `Shift+N` (precedente), visualizzare la guida dei comandi con `h` e uscire premendo `q`. Se un termine è presente in più sezioni, `man` visualizza la prima corrispondenza numerica trovata, a meno di specificare esplicitamente il numero di sezione desiderato prima del nome.

## 🔗 Argomenti Correlati

- [[whatis]] · [[apropos]] · [[whereis]] · [[info]] · [[documentazione-di-sistema]]

