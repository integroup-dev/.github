<!--
Titolo della PR: [DEV-123] Descrizione breve all'imperativo
Es.: [DEV-12] Aggiunge l'esportazione dei report in PDF

Questo modello vale per tutti i progetti dell'organizzazione.
Le voci "se applicabile" vanno spuntate solo quando riguardano il progetto;
altrimenti lasciarle vuote.
-->

## Riepilogo
<!-- Cosa fa questa PR e perché, in 2-3 righe. -->

## Attività collegata
Closes DEV-<!-- numero dell'attività Linear -->

## Tipo di modifica
- [ ] Nuova funzionalità (feature)
- [ ] Correzione di un bug (fix)
- [ ] Correzione di sicurezza (security)
- [ ] Refactoring, senza cambi di comportamento
- [ ] Aggiornamento di dipendenze
- [ ] Documentazione o configurazione

## Livello di impatto
<!-- In caso di dubbio, la modifica è ad alto impatto. -->
- [ ] **Alto impatto**: la modifica riguarda almeno uno di questi ambiti (barrare quelli coinvolti)
  - [ ] Autenticazione, gestione delle sessioni o controllo degli accessi
  - [ ] Dati personali, schema del database o permessi sui dati
  - [ ] Segreti, configurazione degli ambienti, infrastruttura o processo di rilascio
  - [ ] Istruzioni predefinite inviate a un modello di IA o uso delle sue risposte (se applicabile)
  - [ ] Aggiornamento di una libreria a una nuova versione principale (major)
  - [ ] Correzione di una vulnerabilità di sicurezza
  - [ ] Rottura della compatibilità con API, integrazioni o installazioni presso i clienti
- [ ] Impatto ordinario: nessuno degli ambiti sopra

## Modifiche tecniche
<!-- Cambiamenti principali: file, componenti, API, tabelle. -->
-

## Impatti
- [ ] Migrazione del database (descrivere sotto)
- [ ] Nuove variabili d'ambiente (nome e ambienti, mai il valore)
- [ ] Nuove dipendenze o aggiornamenti di versione
- [ ] Modifica che rompe la compatibilità (breaking change)
- [ ] Nessuno di questi

## Come verificare
<!-- Passi numerati per provare la modifica nell'ambiente di prova (staging o locale). -->
1.
2.

Anteprima: <!-- link all'ambiente di prova, se disponibile -->

## Screenshot
<!-- Solo per modifiche all'interfaccia: prima e dopo. -->

## Checklist di sicurezza
<!-- Per EuroComplAI corrisponde all'Allegato A della Procedura di sviluppo sicuro. -->
- [ ] Ogni funzione server verifica utente, ruolo e, se applicabile, cliente di appartenenza (OWASP A01)
- [ ] Se applicabile: le nuove tabelle hanno Row Level Security o permessi equivalenti, attivi e testati (A01)
- [ ] Input validati lato server: formati, campi ammessi, dimensioni (A05)
- [ ] Nessuna query costruita concatenando input dell'utente (A05)
- [ ] Nessun segreto nel codice, nei log o nel frontend (A04)
- [ ] Gli errori non espongono dettagli tecnici all'utente (A10)
- [ ] Nuove librerie necessarie, mantenute e senza vulnerabilità note (A03)
- [ ] Eventi di sicurezza rilevanti registrati nei log (A09)
- [ ] Test su accesso negato e, se applicabile, su accesso ai dati di un altro cliente
- [ ] Se applicabile, per modifiche che coinvolgono un modello di IA: testo dell'utente separato dalle istruzioni, risposta validata, nessun dato non necessario inviato (OWASP LLM)
- [ ] Se la modifica è ad alto impatto: revisione congiunta con il revisore svolta

## Checklist di qualità
- [ ] Il branch parte da main aggiornato e ha un nome conforme (feature/, fix/, ...)
- [ ] Build e test passano in locale
- [ ] Nessun codice di debug lasciato (console.log, commenti temporanei)
- [ ] Criteri di accettazione dell'attività Linear verificati nell'ambiente di prova

## Note per il revisore
<!-- Punti su cui chiedi attenzione, dubbi, scelte da discutere. -->

---
La PR si unisce a main solo dopo l'Approve di uno sviluppatore diverso dall'autore. Le modifiche ad alto impatto richiedono anche la revisione congiunta di autore e revisore.
