---
tags: [concept, linux, altro]
date: 2026-10-28
---

# 📚 Cloud, Virtualizzazione e Container

## 📖 Spiegazione

L'infrastruttura IT moderna si fonda sul passaggio dai server fisici dedicati alla condivisione elastica delle risorse computazionali. Attraverso la virtualizzazione e la successiva containerizzazione, Linux si è affermato come sistema operativo cardine per il Cloud Computing e le architetture a microservizi.

## 🧩 Dettagli

### Cloud Computing e Modelli di Deployment
Il cloud computing delocalizza l'elaborazione e l'archiviazione dati verso data center remoti accessibili via rete, garantendo scalabilità immediata e riduzione dei costi fissi di hardware inattivo.

| Modello di Deployment | Descrizione Architetturale | Caratteristiche di Sicurezza e Controllo |
| :--- | :--- | :--- |
| **Public Cloud** | Infrastruttura gestita da un provider (es. Amazon, Google) accessibile pubblicamente via Internet. | Risorse condivise tra più tenant (utenti); privacy e controllo personalizzato limitati. |
| **Private Cloud** | Piattaforma dedicata in esclusiva a una singola organizzazione (on-premise o presso provider). | Massimo livello di controllo, isolamento dei dati e conformità di sicurezza. |
| **Community Cloud** | Infrastruttura condivisa da un gruppo ristretto di organizzazioni con requisiti comuni. | Ripartizione dei costi operativi e protezione superiore rispetto al public cloud. |
| **Hybrid Cloud** | Integrazione orchestrata di due o più architetture cloud (pubbliche, private o di comunità). | Consente la portabilità dei workload, mantenendo i dati sensibili in locale ed esternalizzando il resto. |

### Ruolo Primario di Linux nel Cloud
Linux alimenta oltre il 90% dei carichi di lavoro nel cloud pubblico grazie a:
- **Modularità e leggerezza:** scalabilità da piccoli nodi periferici a grandi server farm.
- **Convenienza economica:** licenza open source priva di canoni per istanza.
- **Automazione integrata:** controllo completo tramite script da riga di comando per creare e gestire istanze senza intervento manuale.
- **Sicurezza collaborativa:** rapida individuazione e risoluzione delle vulnerabilità grazie al codice aperto.

### Virtualizzazione (Host vs Guest)
Risolve i limiti dell'ambiente multi-utente (in cui un singolo utente poteva saturare le risorse di sistema) permettendo l'esecuzione simultanea di molteplici sistemi operativi indipendenti sulla medesima macchina fisica:
- **Host:** la macchina hardware fisica ospitante.
- **Guest (Macchine Virtuali - VM):** i singoli sistemi operativi isolati che comunicano in rete come host fisici autonomi.
- **Hypervisor:** strato software per la ripartizione dinamica di CPU, RAM e dischi tra le VM.
- **Bare Metal Hypervisor:** hypervisor installato a contatto diretto con l'hardware senza sistema operativo intermedio, ottimizzando prestazioni ed efficienza energetica.

### Containerizzazione e Orchestrazione
Evoluzione della virtualizzazione guidata da piattaforme quali Docker e Kubernetes:
- **Differenza tra VM e Container:** una macchina virtuale emula l'intero hardware e richiede un sistema operativo Guest completo; un **Container** isola unicamente il processo applicativo e le relative dipendenze minime, azzerando l'overhead dell'OS.
- **Architettura di Orchestrazione:**
  1. **Container:** il microservizio applicativo isolato.
  2. **Pod:** raggruppamento logico di uno o più container che condividono risorse di storage e rete.
  3. **Node:** ambiente hardware o virtuale in cui operano i Pod.
  4. **Master Node:** controller centrale responsabile della pianificazione, del bilanciamento e della scalabilità automatica dei container sui nodi.
- **Fondamenti nel Kernel:** l'isolamento e la segregazione delle risorse dei container si basano su tecnologie native del kernel Linux quali i *namespace* e i *cgroups*.

## 🔗 Comandi Correlati

N/D

