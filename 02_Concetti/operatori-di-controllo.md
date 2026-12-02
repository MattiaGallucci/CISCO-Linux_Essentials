---
tags: [concept, linux, shell-scripting]
date: 2026-10-28
---

# 📚 Operatori di Controllo

## 📖 Spiegazione

In Bash, le dichiarazioni e gli operatori di controllo consentono di concatenare più istruzioni sulla medesima riga di comando o all'interno di script, regolando il flusso e l'avvio delle azioni in base all'esito (successo o errore) dei comandi precedenti.

## 🧩 Dettagli

### Panoramica degli Operatori

| Operatore | Nome | Logica di Esecuzione | Comportamento Operativo |
| :--- | :--- | :--- | :--- |
| `;` | **Punto e virgola** | Sequenziale incondizionata | Esegue i comandi uno dopo l'altro da sinistra a destra. L'avvio dell'istruzione successiva prescinde totalmente dall'esito (successo o fallimento) di quella precedente. |
| `&&` | **Doppio ampersand (AND)** | Condizionale su successo | Esegue il comando successivo **solo se** il comando precedente si è concluso con successo (codice di uscita `0`). In presenza di errore, l'intera catena si blocca. |
| `\|\|` | **Doppia barra (OR)** | Condizionale su fallimento | Esegue il comando successivo **solo se** il comando precedente ha fallito (codice d'uscita diverso da `0`). Se il primo ha successo, il secondo viene ignorato (fallback). |

### Schemi di Flusso

- **Sequenza con Punto e Virgola (`;`):**
  ```bash
  false; echo Not; echo Conditional
  ```
  *Anche se `false` fallisce, i comandi successivi vengono elaborati regolarmente.*

- **Catena AND (`&&`):**
  ```bash
  echo Success && false && echo Bye
  ```
  *Il fallimento di `false` tronca la catena, impedendo l'esecuzione di `echo Bye`.*

- **Ramo di Fallback OR (`||`):**
  ```bash
  false || echo Fail Or
  true || echo Nothing to see here
  ```
  *Nel primo caso, il fallimento attiva l'istruzione di recupero. Nel secondo caso, il successo del primo comando sopprime l'istruzione alternativa.*

## 🔗 Comandi Correlati

- [[true]]
- [[false]]
- [[ls]]
- [[echo]]
- [[cal]]

