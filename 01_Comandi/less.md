---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-11-08
---

# 🐧 less

## 📖 Descrizione

Pager avanzato per la visualizzazione e la navigazione interattiva del testo una schermata alla volta. Consente di scorrere avanti e indietro senza dover caricare l'intero file in memoria e supporta ricerche mediante espressioni regolari.

## 💻 Sintassi Base

```bash
less [opzioni] <file>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Aprire e navigare interattivamente un file di testo:**
  ```bash
  less words
  ```
- **Aprire un file di configurazione ed eseguire ricerche interne di pattern:**
  ```bash
  less /etc/passwd
  ```

## ⚠️ Note e Particolarità

È il pager predefinito per la lettura delle pagine di manuale (`man`). A differenza di `more`, non si chiude automaticamente quando raggiunge la fine del documento ma richiede l'uscita esplicita tramite `Q`. 

Scorciatoie e controlli interattivi principali:
- `Barra Spaziatrice` → avanza di una schermata.
- `B` → indietreggia di una schermata.
- `Invio` → avanza di una riga.
- `H` (o `Shift+H`) → visualizza la schermata di aiuto con tutte le scorciatoie.
- `Q` → esce dal pager.
- `/pattern` → ricerca in avanti del pattern specificato.
- `?pattern` → ricerca all'indietro del pattern specificato.
- `n` → passa alla corrispondenza successiva.
- `Shift+N` (o `N`) → passa alla corrispondenza precedente.

## 🔗 Argomenti Correlati

- [[more]] · [[cat]] · [[head]] · [[tail]] · [[espressioni-regolari]] · [[reindirizzamento-e-pipeline]]

