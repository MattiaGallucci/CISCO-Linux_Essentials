---
tags: [command, linux, pacchetti-sistema]
aliases: []
date: 2026-12-02
---

# 🐧 service

## 📖 Descrizione

Gestisce l'avvio, l'arresto e il riavvio dei servizi di sistema (es. il servizio di rete).

## 💻 Sintassi Base

```bash
service <servizio> <azione>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Riavviare l'intero servizio di rete (su sistemi CentOS):**
  ```bash
  service network restart
  ```

## ⚠️ Note e Particolarità

Per applicare modifiche a una singola interfaccia di rete è preferibile usare `ifdown` e `ifup` invece di `service network restart`, che causa la caduta simultanea di tutte le connessioni del server.

## 🔗 Argomenti Correlati

- [[ifdown]] · [[ifup]] · [[configurazione-interfacce-di-rete]]
