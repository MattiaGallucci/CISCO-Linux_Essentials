---
tags: [concept, linux, pacchetti-sistema]
date: 2026-12-02
---

# 📚 Hardware e Architetture CPU

## 📖 Spiegazione

La comprensione dell'hardware fisico sottostante (scheda madre, processore, RAM, bus, driver e alimentazione) è fondamentale per configurare, amministrare e diagnosticare un sistema Linux, sia su macchine fisiche che virtuali.

## 🧩 Dettagli

- **Scheda Madre (Motherboard)**: Circuito stampato principale a cui sono collegati CPU, RAM e periferiche tramite bus e schede di espansione.
- **CPU e Architetture**: Un sistema può essere *multiprocessore* (più CPU fisiche) o *multi-core* (più unità di elaborazione in un chip). Le architetture principali in ambito desktop/server sono:
  - **x86 (32 bit)**: Gestisce fino a un massimo teorico di 4 GB di RAM.
  - **x86_64 (64 bit)**: Retrocompatibile con i 32 bit, indirizza quantità di RAM nettamente superiori con maggiore efficienza e sicurezza.
- **RAM e Spazio di Swap**: La RAM è la memoria di lavoro veloce. Quando scarseggia, Linux usa lo **spazio di swap** (una porzione del disco fisso dedicata alla memoria virtuale) per parcheggiare temporaneamente i dati non utilizzati di recente.
- **Bus e Periferiche**:
  - **PCI**: Bus interno per periferiche *cold-plug* (richiedono lo spegnimento per installazione/rimozione).
  - **USB**: Bus per dispositivi *hot-plug* (collegabili a caldo, ma i drive vanno smontati prima della rimozione).
- **Driver e Moduli del Kernel**: In Linux un driver può essere compilato nel kernel, caricato dinamicamente come **modulo** o gestito in spazio utente. È buona norma verificare le *Hardware Compatibility List (HCL)*.
- **Connessioni Video**: VGA (analogico 15 pin), DVI (digitale 29 pin), HDMI (19/29 pin, fino a 4K/Ultra HD), DisplayPort (20 pin, anche Mini DisplayPort).
- **Alimentatori**: Convertono corrente alternata (AC) in corrente continua (DC) a 3,3v, 5v e 12v; i laptop sono protetti dai brevi cali di tensione grazie alla batteria interna.

## 🔗 Comandi Correlati

- [[arch]] · [[lscpu]] · [[head]] · [[free]] · [[lspci]] · [[lsusb]] · [[lsmod]]
