---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-11-08
---

# 🐧 nano

## 📖 Descrizione

Editor di testo da terminale semplice e intuitivo, ideale per la visualizzazione e la modifica rapida di file di testo e script di shell.

## 💻 Sintassi Base

```bash
nano [file]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Aprire o creare un file di script con l'editor GNU nano:**
  ```bash
  nano test.sh
  ```

## ⚠️ Note e Particolarità

Nell'interfaccia di `nano`, la digitazione inserisce direttamente il testo e la parte inferiore dello schermo mostra costantemente una guida con le scorciatoie disponibili, dove il carattere `^` rappresenta la combinazione con il tasto `Ctrl`. Tra i comandi principali:
- `Ctrl + X`: esce dall'editor (richiede conferma con `Y` o `N` per salvare le modifiche).
- `Ctrl + O`: funzione *WriteOut*, salva il file su disco senza uscire.
- `Ctrl + K` / `Ctrl + U`: taglia l'intera riga corrente (*Cut*) e la incolla nella posizione del cursore (*UnCut*).
- `Ctrl + W`: funzione *Where Is* per la ricerca di stringhe di testo.
- `Ctrl + W` seguito da `Ctrl + R`: attiva la funzionalità di cerca e sostituisci (*Search and Replace*).
- `Ctrl + G`: apre la schermata di aiuto (*Get Help*).
- `Ctrl + Y` / `Ctrl + V`: scorrimento rapido della pagina verso l'alto e verso il basso.
- `Ctrl + C`: visualizza la posizione corrente del cursore (riga e colonna) e la dimensione del file in byte.

## 🔗 Argomenti Correlati

- [[vi]] · [[ambienti-shell-ed-editor]] · [[scripting-di-shell]]

