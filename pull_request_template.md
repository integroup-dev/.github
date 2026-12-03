<!--
Titolo della PR: [DEV-123] Descrizione breve all'imperativo
Es.: [DEV-12] Aggiunge l'esportazione dei report in PDF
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
<!-- Passi numerati per provare la modifica nell'anteprima di staging. -->
1.
2.

Anteprima: <!-- link all'anteprima di staging -->

## Screenshot
<!-- Solo per modifiche all'interfaccia: prima e dopo. -->

## Checklist di sicurezza (Allegato A, procedura di sviluppo sicuro)
- [ ] Ogni funzione server verifica utente, ruolo e cliente di appartenenza (OWASP A01)
- [ ] Le nuove tabelle hanno Row Level Security attiva e testata (A01)
- [ ] Input validati lato server: formati, campi ammessi, dimensioni (A05)
- [ ] Nessuna query costruita concatenando input dell'utente (A05)
- [ ] Nessun segreto nel codice, nei log o nel frontend (A04)
- [ ] Gli errori non espongono dettagli tecnici all'utente (A10)
- [ ] Nuove librerie necessarie, mantenute e senza vulnerabilità note (A03)
- [ ] Eventi di sicurezza rilevanti registrati nei log (A09)
- [ ] Test su accesso negato e su accesso ai dati di un altro cliente

## Checklist di qualità
- [ ] Il branch parte da main aggiornato e ha un nome conforme (feature/, fix/, ...)
- [ ] Build e test passano in locale
- [ ] Nessun codice di debug lasciato (console.log, commenti temporanei)
- [ ] Criteri di accettazione dell'attività Linear verificati in staging

## Note per il revisore
<!-- Punti su cui chiedi attenzione, dubbi, scelte da discutere. -->

---
La PR si unisce a main solo dopo l'Approve di uno sviluppatore diverso dall'autore.
