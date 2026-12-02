---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-11-08
---

# 🐧 nl

## 📖 Descrizione

Applica una numerazione progressiva alle righe di testo ricevute da file o dallo standard input attraverso una pipeline.

## 💻 Sintassi Base

```bash
nl [opzioni] [file]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Numerare le righe di un file prima di filtrarlo con tail:**
  ```bash
  nl /etc/passwd | tail -n +25
  ```
- **Numerare progressivamente l'elenco dei file generato da ls:**
  ```bash
  ls /etc/ssh | nl
  ```
- **Numerare l'intero elenco di output prima di estrarre le ultime righe:**
  ```bash
  ls /etc/ssh | nl | tail -5
  ```
- **Numerare da 1 a 5 le sole ultime righe già precedentemente estratte:**
  ```bash
  ls /etc/ssh | tail -5 | nl
  ```

## ⚠️ Note e Particolarità

L'ordine di inserimento di `nl` all'interno di una pipeline è determinante: posto a monte di un filtro come `tail`, numera l'intero flusso originale preservando gli indici di riga; posto a valle, numera unicamente il sottoinsieme di righe già filtrate partendo da 1.

## 🔗 Argomenti Correlati

- [[tail]] · [[head]] · [[cat]] · [[reindirizzamento-e-pipeline]]

