---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-11-08
---

# 🐧 more

## 📖 Descrizione

Pager tradizionale di derivazione UNIX impiegato per visualizzare file di testo o flussi di dati una schermata alla volta, con indicatore percentuale di avanzamento.

## 💻 Sintassi Base

```bash
more [opzioni] <file>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Visualizzare un file di testo lungo pagina per pagina:**
  ```bash
  more /etc/passwd
  ```
- **Paginare l'output verboso di un comando ricevuto tramite pipeline:**
  ```bash
  ls -l /etc | more
  ```
- **Paginare l'output ordinato proveniente da una catena di comandi:**
  ```bash
  cut -d: -f1 /etc/passwd | sort | more
  ```

## ⚠️ Note e Particolarità

È preinstallato su qualsiasi distribuzione Linux standard. A differenza di `less`, `more` si chiude automaticamente non appena raggiunge la fine del documento (100%).

Controlli di navigazione principali:
- `Barra Spaziatrice` → avanza di una schermata.
- `Invio` → avanza di una singola riga.
- `h` → mostra la guida delle scorciatoie.
- `q` → esce dal visualizzatore.

## 🔗 Argomenti Correlati

- [[less]] · [[cat]] · [[head]] · [[tail]] · [[reindirizzamento-e-pipeline]]

