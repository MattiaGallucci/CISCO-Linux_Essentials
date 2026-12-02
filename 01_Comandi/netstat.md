---
tags: [command, linux, rete]
aliases: []
date: 2026-12-02
---

# 🐧 netstat

## 📖 Descrizione

Visualizza informazioni dettagliate sullo stato della rete, tra cui statistiche sul traffico delle interfacce, tabella di routing, connessioni attive e porte in ascolto (`LISTEN`).

## 💻 Sintassi Base

```bash
netstat [opzioni]
```

## 🚩 Opzioni Principali

- `-i` → mostra le statistiche sul traffico delle singole interfacce (`TX-OK`, `TX-ERR`, ecc.).
- `-r` → visualizza la tabella di routing.
- `-t` → filtra le sole connessioni TCP.
- `-l` → mostra solo le porte in stato `LISTEN` (in ascolto).
- `-n` → forza la visualizzazione puramente numerica di indirizzi IP e porte.

## 🚀 Utilizzi Pratici

- **Visualizzare le statistiche di traffico delle interfacce:**
  ```bash
  netstat -i
  ```
- **Visualizzare la tabella di instradamento IP:**
  ```bash
  netstat -r
  ```
- **Visualizzare le porte TCP in ascolto in formato numerico:**
  ```bash
  netstat -tln
  ```
- **Visualizzare le porte TCP in ascolto con nomi dei servizi:**
  ```bash
  netstat -tl
  ```

## ⚠️ Note e Particolarità

Sulle distribuzioni moderne `netstat` è segnalato come obsoleto e sostituito dai comandi `ss` e `ip` (`ip route`, `ip -s link`, `ip maddr`).

## 🔗 Argomenti Correlati

- [[ss]] · [[ip]] · [[route]] · [[fondamenti-di-rete-e-ip]]
