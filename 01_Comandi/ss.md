---
tags: [command, linux, rete]
aliases: []
date: 2026-12-02
---

# 🐧 ss

## 📖 Descrizione

Mostra le statistiche dei socket e le connessioni attive tra la macchina locale e gli host remoti; è il sostituto moderno e più performante di `netstat`.

## 💻 Sintassi Base

```bash
ss [opzioni]
```

## 🚩 Opzioni Principali

- `-s` → mostra un riepilogo statistico dei tipi di socket e dei protocolli di trasporto (TCP, UDP, RAW, ecc.).

## 🚀 Utilizzi Pratici

- **Visualizzare le connessioni e lo stato dei socket:**
  ```bash
  ss
  ```
- **Visualizzare le statistiche riassuntive dei socket:**
  ```bash
  ss -s
  ```

## ⚠️ Note e Particolarità

Poiché produce spesso molte righe di output, è consigliabile inviarlo tramite pipe a `less`.

## 🔗 Argomenti Correlati

- [[netstat]] · [[ip]] · [[less]] · [[fondamenti-di-rete-e-ip]]
