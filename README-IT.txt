SAIANO GARAGE — sito vetrina con gestione autonoma delle auto

FILE
- index.html: sito pubblico in italiano
- assets/logo.jpg: logo fornito
- content/cars.json: archivio annunci iniziale (vuoto)
- .pages.yml: configurazione per Pages CMS

OBIETTIVO
Sito statico gratuito da pubblicare su Netlify (piano gratuito) e gestire attraverso Pages CMS collegato a un repository GitHub. Non serve modificare il codice per gestire le auto una volta collegato il CMS.

PASSAGGI DI PUBBLICAZIONE E GESTIONE
1. Crea un account GitHub gratuito: https://github.com/signup
2. Crea un nuovo repository pubblico chiamato saiano-garage (puoi chiamarlo diversamente, ma annota il nome).
3. Carica TUTTI i file e le cartelle di questo pacchetto nella radice del repository, mantenendo la struttura.
4. Crea un account Netlify gratuito: https://app.netlify.com/signup
5. In Netlify scegli Add new project / Import an existing project, collega GitHub, seleziona il repository saiano-garage e avvia il deploy. Publish directory: . (root). Non serve build command.
6. Il sito riceverà un indirizzo .netlify.app gratuito.
7. Per gestire le auto, vai su https://pagescms.org/ e accedi con GitHub. Autorizza Pages CMS sul repository saiano-garage. Pages CMS legge .pages.yml e permette di aggiungere/modificare le auto e caricare le foto senza codice.
8. Per ogni auto inserisci marca, modello, prezzo, anno, km, alimentazione, cambio, descrizione e foto. Imposta status su disponibile. Per rimuovere un'auto dal sito, imposta status su venduta o elimina la voce. Salva: GitHub registra la modifica e Netlify ripubblica il sito automaticamente.

FOTO
Pages CMS deve caricare le immagini nella cartella assets/cars. Nel campo image inserisci il percorso relativo generato, per esempio assets/cars/fiat-panda.jpg.

IMPORTANTE
- Le credenziali GitHub/Netlify restano tue; non inviarle in chat.
- Prima della pubblicazione aggiungi le informazioni legali dell'attività, partita IVA/identità aziendale dove richiesto, privacy e cookie policy adeguate. Non abbiamo inventato dati legali.
- Il sito è gratuito da ospitare entro i limiti dei servizi scelti. Il dominio personalizzato .it, se desiderato, normalmente costa a parte.
- Verifica sempre che i prezzi, chilometri, descrizioni e condizioni delle auto siano corretti prima della pubblicazione.
