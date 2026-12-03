## Cosa cambia
<!-- Una o due frasi. -->

## Attività collegata
<!-- Codice Linear, es. DEV-12 -->

## Come verificarlo
<!-- Passi per provarlo nell'anteprima di staging. -->

## Checklist di sicurezza
- [ ] Ogni nuova funzione server verifica utente, ruolo e cliente di appartenenza
- [ ] Le nuove tabelle hanno Row Level Security attiva
- [ ] Gli input sono validati lato server
- [ ] Nessuna query è costruita concatenando input dell'utente
- [ ] Nessun segreto nel codice, nei log o nel frontend
- [ ] Gli errori non espongono dettagli tecnici all'utente
- [ ] Le nuove librerie sono necessarie, mantenute e senza vulnerabilità note
- [ ] Gli eventi di sicurezza rilevanti sono registrati
- [ ] I test coprono accesso negato e accesso ai dati di un altro cliente

## Revisione
- [ ] Rivista da una persona diversa dall'autore
