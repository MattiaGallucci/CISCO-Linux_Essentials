---
tags: [concept, linux, pacchetti-sistema]
date: 2026-12-02
---

# 📚 Gestione della Memoria e Swap

## 📖 Spiegazione

In Linux la memoria è governata interamente dal kernel tramite un sistema di **indirizzamento virtuale**: i processi non accedono mai direttamente alla RAM fisica, prevenendo conflitti e sovrascritture accidentali tra programmi.

## 🧩 Dettagli

### Spazio Kernel vs Spazio Utente
- **Spazio Kernel (Kernel space):** Area di memoria ultra-protetta in cui risiede il nucleo del sistema operativo, isolata dai processi normali.
- **Spazio Utente (User space):** Area in cui girano i programmi degli utenti. Per compiere azioni critiche, i programmi comunicano con il kernel tramite API dedicate chiamate *system call*.

### Metriche di Memoria (`free`)
- **Mem (Memoria Fisica):** Mostra il totale installato, la memoria effettivamente in uso, quella libera e lo spazio usato dal kernel per *buffer/cache* (dati tenuti in RAM per velocizzare l'accesso al disco).
- **Buffers/Cache:** Il kernel utilizza la RAM libera per la cache, ma la rilascia immediatamente se un'applicazione necessita di memoria fisica.
- **Swap:** Area/file di paginazione su disco. Un utilizzo pesante dello swap rallenta drasticamente il sistema. Se sia la memoria libera sia lo swap si esauriscono, il kernel attiva l'**OOM Killer** per terminare forzatamente i processi ed evitare il blocco totale.

## 🔗 Comandi Correlati

- [[free]] · [[top]] · [[ps]]
