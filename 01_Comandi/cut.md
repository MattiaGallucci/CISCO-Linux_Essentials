---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-11-08
---

# 🐧 cut

## 📖 Descrizione

Estrae sezioni verticali o colonne specifiche da ogni riga di un file o dallo standard input, consentendo la selezione in base a un delimitatore di campo o alla posizione dei caratteri.

## 💻 Sintassi Base

```bash
cut [opzioni] [file]
```

## 🚩 Opzioni Principali

- `-d <delim>` → specifica il carattere delimitatore dei campi (di default il carattere Tab).
- `-f <campi>` → definisce quali campi/colonne estrarre (tramite lista separata da virgole es. `1,5,7` o intervallo con trattino es. `5-7`).
- `-c <posizioni>` → estrae caratteri in base alla posizione fisica assoluta nella riga (es. `1-11`, `50-`).

## 🚀 Utilizzi Pratici

- **Estrarre campi multipli specifici da un file delimitato dai due punti:**
  ```bash
  cut -d: -f1,5-7 mypasswd
  ```
- **Estrarre la prima colonna contenente i nomi utente da /etc/passwd:**
  ```bash
  cut -d: -f1 /etc/passwd
  ```
- **Concatenare l'estrazione delle colonne a ordinamento e paginazione:**
  ```bash
  cut -d: -f1 /etc/passwd | sort | more
  ```
- **Estrarre colonne posizionali da un comando con output a larghezza fissa (permessi e nomi da ls -l):**
  ```bash
  ls -l | cut -c1-11,50-
  ```

## ⚠️ Note e Particolarità

Lavora nativamente su campi separati da tabulazioni. Per file formattati con altri caratteri (come il `:` nei file di account Linux o la virgola nei CSV), l'opzione `-d` è obbligatoria. L'opzione `-c` è ideale per ritagliare colonne da comandi tabulati a spazio fisso senza delimitatori affidabili.

## 🔗 Argomenti Correlati

- [[sort]] · [[wc]] · [[reindirizzamento-e-pipeline]]

