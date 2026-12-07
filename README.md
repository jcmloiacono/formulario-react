# Multi-step Registration Form in React

[English](#english) | [Italiano](#italiano)

## English

A React prototype exploring a multi-step registration form, shared state and client-side validation feedback. The interface uses the AluraFood name and presents account, personal and delivery information in separate steps.

### Features in the prototype

- Step indicator and a completion screen.
- Controlled inputs and validation messages for fields such as email, password, name, telephone and address.
- Shared counter state using React Context, plus an example authentication hook.
- Interface components from Material UI and styled-components.

### Limitations

This is a frontend demonstration. It does not create accounts or send the form to a backend. The current submit handler advances even if fields are invalid, and logs submitted form data, including passwords, to the browser console. The authentication hook is illustrative, not real authentication. Use only dummy information when trying it.

### Run locally

Install dependencies with `npm install`, then run `npm start` and open [http://localhost:3005](http://localhost:3005). Use `npm run build` to build and `npm test` to launch the test runner. The project uses React 17 and Create React App 4; modern Node.js versions may require compatibility adjustments. These commands have not been verified as part of this documentation update.

## Italiano

Un prototipo React dedicato a un modulo di registrazione a più passaggi, allo stato condiviso e ai messaggi di validazione lato client. L'interfaccia utilizza il nome AluraFood e presenta dati dell'account, personali e di consegna in passaggi separati.

### Funzionalità del prototipo

- Indicatore dei passaggi e schermata di completamento.
- Campi controllati e messaggi di validazione per email, password, nome, telefono e indirizzo.
- Contatore condiviso con React Context e un esempio di hook di autenticazione.
- Componenti di interfaccia di Material UI e styled-components.

### Limitazioni

Si tratta di una dimostrazione frontend. Non crea account né invia il modulo a un backend. Il gestore attuale passa allo step successivo anche se i campi non sono validi e scrive i dati inviati, comprese le password, nella console del browser. L'hook di autenticazione è illustrativo e non autentica realmente gli utenti. Per le prove, utilizzare solo dati fittizi.

### Avvio locale

Installa le dipendenze con `npm install`, poi esegui `npm start` e apri [http://localhost:3005](http://localhost:3005). Usa `npm run build` per creare la build e `npm test` per avviare i test. Il progetto usa React 17 e Create React App 4; le versioni recenti di Node.js potrebbero richiedere modifiche di compatibilità. Questi comandi non sono stati verificati durante l'aggiornamento della documentazione.
