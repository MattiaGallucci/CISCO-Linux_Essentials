---
tags: [concept, linux, pacchetti-sistema]
date: 2026-12-02
---

# 📚 File di Log e Rotazione

## 📖 Spiegazione

I file di log registrano l'attività del kernel e dei processi di sistema, risultando fondamentali per il troubleshooting e la sicurezza (es. rilevamento di accessi non autorizzati). I log vengono quasi universalmente salvati in `/var/log`.

## 🧩 Dettagli

### Demoni di Logging
- **Metodo tradizionale:** `syslogd` e `klogd` (quest'ultimo dedicato ai messaggi del kernel).
- **Metodo moderno:** `rsyslogd`, che combina e potenzia le funzioni dei due demoni classici.
- **Sistemi basati su systemd:** `journald`, che gestisce log testuali e binari consultabili tramite `journalctl` (configurabile in `/etc/journald.conf`).

### Principali File in `/var/log`
| File | Contenuto |
| :--- | :--- |
| `boot.log` | Messaggi generati dai servizi durante l'avvio del sistema. |
| `cron` | Messaggi generati dal demone `crond` per operazioni pianificate. |
| `dmesg` | Messaggi generati dal kernel durante la fase di boot (consultabili anche dal ring buffer con `dmesg`). |
| `maillog` | Messaggi del demone di posta. |
| `messages` (o `syslog`) | Raccoglitore principale per messaggi del kernel e dei processi senza log dedicato. |
| `secure` (o `auth.log`) | Messaggi relativi ad autenticazione, autorizzazione e sicurezza (es. login, `sudo`, `ssh`). |
| `journal` | Messaggi gestiti da `systemd-journald`. |
| `Xorg.0.log` | Messaggi del server grafico X Windows. |

### Rotazione dei Log e Log Binari
- **Rotazione (Log Rotation):** Periodicamente il sistema chiude il file di log corrente, lo rinomina con un suffisso numerico o temporale (es. `secure.0` o `secure-20181103`) e crea un nuovo file vuoto per evitare che i log saturino lo spazio su disco.
- **File di Log Binari:** Alcuni log come `/var/log/wtmp` (accessi riusciti) e `/var/log/btmp` (tentativi di login falliti) contengono dati binari (verificabili con `file`) e vanno letti con `last` e `lastb`.

## 🔗 Comandi Correlati

- [[journalctl]] · [[dmesg]] · [[tail]] · [[less]] · [[cat]] · [[file]] · [[last]] · [[lastb]] · [[ssh]]
