---
tags: [concept, linux, permessi-utenti]
date: 2026-10-28
---

# 📚 Sicurezza, Autenticazione e Privacy

## 📖 Spiegazione

La gestione della sicurezza in ambiente Linux comprende la protezione dei dati e del sistema tramite hardening degli accessi amministrativi, applicazione di patch, filtraggio dei pacchetti di rete e mitigazione dei rischi di tracciamento e intercettazione dei dati personali.

## 🧩 Dettagli

### Gestione degli Accessi e Hardening
- **Account root:** dispone dei privilegi amministrativi massimi sul sistema. Essendo il bersaglio primario degli attacchi di forza bruta (*brute-force*), una fondamentale procedura di irrobustimento (*hardening*) consiste nel disabilitare l'accesso diretto da remoto a `root`.
- **Granularità dei Permessi:** l'assegnazione dei permessi avviene tramite l'appartenenza a gruppi differenziati per:
  - Utenti e amministratori (diritti limitati al ruolo operativo).
  - Servizi di sistema (es. database dotati di account di servizio dedicati).
  - Accesso remoto (credenziali separate per protocolli quali SSH o FTP).
- **Politiche sulle Password:**
  - Lunghezza minima consigliata di almeno 10 caratteri con mix di maiuscole, minuscole, numeri e caratteri speciali.
  - Utilizzo di **Password Manager** (es. *KeePassX*) per la conservazione crittografata delle credenziali in locale.
  - Implementazione dell'autenticazione a due fattori (**2FA**), che richiede una prova aggiuntiva (es. token monouso su smartphone).

### Protezione del Sistema e Firewalling
- **Gestione degli Aggiornamenti:** applicazione tempestiva delle patch di sicurezza per eliminare vulnerabilità note nel software e nel kernel.
- **Firewalling del Kernel:** Linux integra nel kernel il sistema di filtraggio dei pacchetti di rete mediante i comandi `iptables`.
- **Front-end Semplificati:** per semplificare la complessa sintassi di `iptables` in ambito desktop, si utilizzano wrapper come **UFW** (*Uncomplicated Firewall*) e front-end grafici come **Gufw**.

### Strumenti per la Sicurezza di Rete e Privacy
- **Crittografia e HTTPS:** cifratura delle comunicazioni client-server per prevenire l'intercettazione dei dati scambiati su reti aperte o pubbliche.
- **VPN (Virtual Private Network):** creazione di un tunnel virtuale crittografato punto-punto per collegare host remoti proteggendo il traffico dati.
- **Reti di Anonimato (Tor):** strumenti come il *Tor Browser* instradano i flussi attraverso molteplici nodi di rimbalzo (*relay*), mascherando l'indirizzo IP di origine e proteggendo l'identità dell'utente dall'analisi del traffico.

### Tracciamento Web e Cookie
- **Cookie di prima parte:** salvati e consultati unicamente dal dominio web su cui si sta navigando.
- **Cookie di terze parti e Tracking Pixel:** script e immagini incorporati da domini esterni (inserzionisti, analytics, social network) che monitorano la navigazione su molteplici portali per profilare l'utente (*cross-site tracking*).
- **Contromisure:** blocco dei cookie di terze parti nelle impostazioni del browser, cancellazione periodica delle sessioni, abilitazione del flag *Do Not Track* e uso della modalità in incognito.

## 🔗 Comandi Correlati

- [[iptables]]

