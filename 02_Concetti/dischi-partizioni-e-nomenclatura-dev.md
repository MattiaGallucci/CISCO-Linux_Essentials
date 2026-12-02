---
tags: [concept, linux, disco-storage]
date: 2026-12-02
---

# 📚 Dischi, Partizioni e Nomenclatura /dev

## 📖 Spiegazione

I dischi rigidi (elettromeccanici o SSD) e le unità ottiche conservano i dati in modo permanente. In Linux i dispositivi di archiviazione sono rappresentati come file speciali nella directory `/dev` e suddivisi logicamente in partizioni.

## 🧩 Dettagli

- **HDD vs SSD**: Gli hard disk tradizionali usano piatti magnetici rotanti e testine fisiche; gli SSD sono basati su chip di memoria a stato solido gestiti da un controller, offrendo accessi molto più rapidi, consumi ridotti e assenza di parti mobili, a fronte di un costo maggiore per GB.
- **Unità Ottiche e Punti di Mount**: I supporti rimovibili vengono montati tipicamente in `/media` nelle distribuzioni moderne (o `/mnt` in quelle più vecchie) e vanno smontati prima della rimozione.
- **Tabelle delle Partizioni**:
  - **MBR (Master Boot Record)**: Standard storico, limite massimo di 2 TB e 4 partizioni primarie (strumenti associati: `fdisk`, `cfdisk`, `sfdisk`).
  - **GPT (GUID Partition Table)**: Standard moderno, supera il limite dei 2 TB e supporta centinaia di partizioni (strumenti associati: `gdisk`, `cgdisk`, `sgdisk`, oltre a `parted` e `gparted` che supportano entrambi).
- **Nomenclatura dei Device File in `/dev`**:
  1. **Prefisso**: `hd` per vecchi dischi IDE; `sd` per dischi SATA, SCSI e memorie USB.
  2. **Lettera (ordine del dispositivo)**: `a` per il primo disco rilevato, `b` per il secondo, `c` per il terzo (es. `/dev/sda`, `/dev/sdb`).
  3. **Numero (partizione)**: Numero progressivo della partizione sul disco (es. `/dev/sda1`, `/dev/sda2`).

## 🔗 Comandi Correlati

- [[fdisk]] · [[ls]] · [[umount]]
