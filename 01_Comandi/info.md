---
tags: [command, linux, altro]
aliases: []
date: 2026-11-01
---

# 🐧 info

## 📖 Descrizione

Fornisce accesso alla documentazione gerarchica di sistema in formato GNU Texinfo, organizzata ad albero in nodi interconnessi tramite collegamenti ipertestuali.

## 💻 Sintassi Base

```bash
info [comando]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Accedere al nodo principale (Directory Node) e all'indice generale della documentazione:**
  ```bash
  info
  ```
- **Consultare la documentazione strutturata di un comando:**
  ```bash
  info ls
  ```
- **Esplorare la guida approfondita per il comando date:**
  ```bash
  info date
  ```

## ⚠️ Note e Particolarità

A differenza delle pagine di manuale man che fungono da documenti isolati, le info pages sono strutturate come un manuale interattivo. Comandi principali di navigazione:
- `Tab`: passa al collegamento ipertestuale successivo.
- `Enter` / `RET`: segue il collegamento ipertestuale o accede al nodo selezionato.
- `u` (Up): risale al nodo di livello superiore.
- `l` (Last): ritorna all'ultimo nodo visualizzato.
- `n` / `p`: passa al nodo successivo o precedente dello stesso livello.
- `[` / `]`: passa al nodo precedente o successivo nell'intero documento.
- `q`: esce dall'interfaccia.
- `H` (o `Shift+h`): visualizza l'elenco delle scorciatoie da tastiera e comandi di aiuto (si chiude premendo `l`).
- `h`: avvia il tutorial di addestramento.

## 🔗 Argomenti Correlati

- [[man]] · [[documentazione-di-sistema]]

