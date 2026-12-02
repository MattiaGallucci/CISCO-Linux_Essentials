---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 chage

## 📖 Descrizione

Visualizza o modifica le impostazioni di invecchiamento e scadenza della password di un utente agendo sui campi del file `/etc/shadow`.

## 💻 Sintassi Base

```bash
chage [opzioni] <nome_utente>
```

## 🚩 Opzioni Principali

- `-l`, `--list` → mostra il riepilogo leggibile di tutte le scadenze impostate per l'account.
- `-d <DATA>`, `--lastday <DATA>` → imposta la data dell'ultimo cambio password (`0` obbliga al cambio al prossimo login).
- `-E <DATA>`, `--expiredate <DATA>` → imposta la data assoluta di scadenza dell'account.
- `-h`, `--help` → mostra la guida del comando.
- `-I <GIORNI>`, `--inactive <GIORNI>` → imposta i giorni di grazia dopo la scadenza prima del blocco.
- `-m <GIORNI>`, `--mindays <GIORNI>` → imposta i giorni minimi tra un cambio password e il successivo.
- `-M <GIORNI>`, `--maxdays <GIORNI>` → imposta la durata massima della password in giorni.
- `-W <GIORNI>`, `--warndays <GIORNI>` → imposta i giorni di preavviso prima della scadenza.

## 🚀 Utilizzi Pratici

- **Impostare la durata massima della password a 60 giorni per `jane`:**
  ```bash
  chage -M 60 jane
  ```

## ⚠️ Note e Particolarità

Richiede privilegi di `root` per modificare le impostazioni.

## 🔗 Argomenti Correlati

- [[passwd]] · [[usermod]] · [[gestione-utenti-e-gruppi]]
