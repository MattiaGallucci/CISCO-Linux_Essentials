---
tags: [command, linux, rete]
aliases: []
date: 2026-12-02
---

# 🐧 host

## 📖 Descrizione

Strumento diagnostico che interroga il DNS per risolvere nomi a dominio in indirizzi IP, eseguire risoluzioni inverse o interrogare record DNS specifici.

## 💻 Sintassi Base

```bash
host [opzioni] <dominio | ip>
```

## 🚩 Opzioni Principali

- `-t <tipo_record>` → interroga un tipo specifico di record DNS (es. `CNAME`, `SOA`).
- `-a` → mostra una panoramica esaustiva di tutti i record DNS disponibili (`ANY`) per il dominio.

## 🚀 Utilizzi Pratici

- **Risolvere un nome a dominio nel corrispondente indirizzo IP:**
  ```bash
  host example.com
  ```
- **Eseguire una risoluzione inversa (da indirizzo IP a nome host):**
  ```bash
  host 192.168.1.2
  ```
- **Interrogare i record CNAME di un dominio:**
  ```bash
  host -t CNAME example.com
  ```
- **Interrogare i record SOA (Start of Authority) di un dominio:**
  ```bash
  host -t SOA example.com
  ```
- **Estrarre tutti i record DNS disponibili per un dominio:**
  ```bash
  host -a example.com
  ```

## ⚠️ Note e Particolarità

N/D

## 🔗 Argomenti Correlati

- [[dig]] · [[risoluzione-dei-nomi-e-dns]]
