🍕 PIZZERIA WEBAPP APPLICATION
Piattaforma Full-Stack SaaS per la gestione completa e integrata di pizzerie e ristoranti. L'applicazione digitalizza l'intero flusso operativo dell'attività, dalla gestione dei clienti e degli ordini alla produzione in cucina, dal servizio ai tavoli alle consegne a domicilio, fino al controllo del magazzino, alla fidelizzazione dei clienti e all'analisi economico-finanziaria.

Il sistema è strutturato attraverso sei profili operativi (Cliente, Pizzaiolo, Cameriere, Corriere, Gestore e Admin), con dashboard e funzionalità dedicate a ciascun ruolo.

⚙️ TECNOLOGIE UTILIZZATE
Frontend & Backend: Next.js, TypeScript
ORM: Prisma
Database: SQLite
Styling: CSS Modules
🌐 DEMO ONLINE
Applicazione: https://trattorialupescatore.vercel.app/

La piattaforma dispone di profili dimostrativi per esplorare le funzionalità dei diversi ruoli operativi.

🔐 PROFILI DIMOSTRATIVI
IMPORTANTE: NON MODIFICARE O ELIMINARE I DATI DEI PROFILI DIMOSTRATIVI.

👤 1. PROFILO CLIENTE
Accesso Google

Continua con Google → Giulia Verdi
Accesso Email

Email: romeo@test.com
Password: Cliente1
Accesso Telefono

Telefono: +393408998888
🍕 2. PROFILO PIZZAIOLO
Pizzaiolo Emanuele

Accesso Email:

Email: emanuele@test.com
Password: Pizzaiolo1
Accesso Telefono:

Telefono: +393408992222
Autenticazione tramite codice OTP.
Pizzaiolo Mario

Accesso Email:

Email: mario@test.com
Password: Pizzaiolo1
Accesso Telefono:

Telefono: +393408993333
Autenticazione tramite codice OTP.
👨‍💼 3. PROFILO GESTORE
Gestore Luigi

Accesso Email:

Email: luigi@test.com
Password: Gestore1
Accesso Telefono:

Telefono: +393408994444
Autenticazione tramite codice OTP.
🛵 4. PROFILO CORRIERE
Corriere Antonio

Accesso Email:

Email: antonio@test.com
Password: Corriere1
Accesso Telefono:

Telefono: +3934089955555
Autenticazione tramite codice OTP.
🍽️ 5. PROFILO CAMERIERE
Cameriere Giuseppe

Accesso Email:

Email: giuseppe@test.com
Password: Cameriere1
Accesso Telefono:

Telefono: +393408996666
Autenticazione tramite codice OTP.
⚙️ 6. PROFILO AMMINISTRATORE
Admin Pizzeria

Accesso Email:

Email: bitontiale@gmail.com
Password: Alessandro1
Accesso Telefono:

Telefono: +393330000000
Autenticazione tramite codice OTP.
🛠️ REQUISITI DI SISTEMA
Per eseguire il progetto in locale è necessario disporre di:

Node.js (versione LTS consigliata).
npm o un package manager compatibile.
Accesso al database configurato per il progetto.
⚙️ GUIDA ALL'INSTALLAZIONE E AVVIO
Aprire il progetto con un editor di codice, ad esempio Visual Studio Code.
Aprire il terminale integrato nella cartella principale del progetto.
Installare le dipendenze ed eseguire l'applicazione:

bash
cd webapp-pizzeria
npm install
npm run dev
Aprire il browser all'indirizzo:

text
http://localhost:3000
✨ FUNZIONALITÀ PRINCIPALI
La piattaforma è un ecosistema gestionale modulare, progettato per coordinare i diversi reparti di un'attività di ristorazione attraverso un'unica applicazione.

👥 1. SISTEMA MULTI-RUOLO E AUTENTICAZIONE
Profili dedicati: accesso differenziato per Cliente, Pizzaiolo, Cameriere, Corriere, Gestore e Amministratore.
Autenticazione multipla: possibilità di accedere tramite email e password, numero di telefono con codice OTP e autenticazione Google per il profilo abilitato.
Dashboard personalizzate: interfacce operative e permessi specifici in base al ruolo dell'utente.
Dev Bar integrata: barra di controllo rapido per il cambio dei ruoli e dei contesti di navigazione durante le attività di test e sviluppo.
Validazione globale: controlli automatici di convalida applicati agli ordini provenienti dai diversi canali operativi.
🛒 2. AREA CLIENTI, CARRELLO E GESTIONE ORDINI
Vetrina digitale: visualizzazione delle categorie, dei prodotti, dei prezzi e degli ingredienti disponibili.
Carrello intelligente: calcolo dinamico degli orari di ritiro in base al carico di lavoro e alla capacità produttiva dei reparti.
I miei ordini: sezione personale per consultare e monitorare lo stato degli ordini effettuati.
Gestione dei servizi: supporto per ritiro alla cassa, asporto, servizio al tavolo e consegna a domicilio, secondo le configurazioni dell'attività.
Disponibilità prodotti: aggiornamento della disponibilità dei prodotti in base allo stato degli ingredienti.
🎁 3. CRM, FIDELIZZAZIONE E GESTIONE COUPON
Sistema di fidelizzazione integrato per incentivare il ritorno dei clienti e gestire campagne promozionali.

Raccolta punti: assegnazione di punti ai clienti in seguito alle prenotazioni effettuate.
Coupon Shop: negozio virtuale nel quale i clienti possono utilizzare i punti accumulati per acquistare buoni e premi.
Coupon di Re-engagement: campagne rivolte ai clienti inattivi da diversi mesi, con l'obiettivo di incentivarne il ritorno.
Coupon promozionali ed eventi: creazione di buoni dedicati a festività, ricorrenze ed eventi speciali, come promozioni natalizie.
Coupon regalo: possibilità di distribuire ai clienti buoni promozionali come omaggio.
Gestione amministrativa: creazione e configurazione delle diverse tipologie di coupon direttamente dal pannello di amministrazione.
🍳 4. KITCHEN DISPLAY SYSTEM (KDS) E REPARTI DI PRODUZIONE
Sistema dedicato alla gestione digitale delle comande e all'organizzazione del lavoro in cucina.

Reparti configurabili: creazione di reparti di produzione indipendenti, con parametri personalizzati di capacità e tempi di lavorazione.
Capacità produttiva: configurazione della quantità di prodotti realizzabili in un determinato intervallo di tempo (es. 10 pizze ogni 15 minuti).
Scheduling dinamico: calcolo automatico degli orari di ritiro in funzione del carico di lavoro dei singoli reparti.
Flusso ordini: gestione visiva delle comande attraverso gli stati: In Attesa → In Preparazione → Nel Forno → Pronto.
Smistamento automatico: assegnazione delle singole lavorazioni agli schermi KDS dei reparti competenti.
Monitoraggio operativo: aggiornamento dello stato delle lavorazioni per coordinare la produzione.
📍 5. GESTIONE SALA, CASSA E CONSEGNE
Dashboard Cameriere
Gestione dei tavoli e inserimento di nuove ordinazioni.
Registrazione degli ordini effettuati direttamente in sala.
Gestione degli ordini non ancora pagati.
Consultazione delle ordinazioni e del relativo stato di preparazione.
Dashboard Gestore e POS
Gestione degli ordini direttamente dal punto cassa.
Apertura e gestione dei conti al tavolo (Open Tab).
Registrazione dei pagamenti.
Pagamenti parziali: possibilità di suddividere il conto tra più persone, registrando pagamenti separati e mantenendo aggiornato il saldo residuo del conto aperto.
Gestione dei diversi canali di vendita.
Dashboard Corriere (Rider)
Visualizzazione degli ordini pronti per la consegna.
Selezione multipla degli ordini da consegnare.
Organizzazione delle consegne in sequenza.
Calcolo del percorso ottimale per effettuare più consegne e rientrare successivamente in pizzeria.
Attivazione della navigazione automatica.
📦 6. GESTIONE MAGAZZINO, INGREDIENTI E FOOD COST
Sistema integrato per monitorare il consumo delle materie prime e la disponibilità dei prodotti.

Anagrafica ingredienti: gestione degli ingredienti utilizzati nella preparazione dei prodotti.
Gestione grammature: configurazione delle quantità di ingredienti utilizzate per ciascuna categoria di prodotto.
Ingredienti extra: monitoraggio dei consumi aggiuntivi derivanti dalle modifiche richieste dai clienti.
Prezzi e costi: assegnazione dei prezzi agli ingredienti e calcolo automatico dei costi stimati di produzione.
Allergeni: associazione delle informazioni relative agli allergeni agli ingredienti.
Controllo disponibilità: possibilità di segnalare un ingrediente come esaurito.
Blocco automatico dei prodotti: quando un ingrediente viene contrassegnato come esaurito, tutti i prodotti del menu che lo utilizzano vengono automaticamente resi non disponibili.
Ripristino disponibilità: gestione della disponibilità degli ingredienti e dei prodotti collegati.
📊 7. DASHBOARD FINANZIARIA E ANALISI ECONOMICA
Pannello di controllo dedicato al monitoraggio delle prestazioni economiche dell'attività.

Ricavi e incassi: visualizzazione degli importi generati dall'attività.
Monitoraggio spese: analisi dei costi registrati e delle spese.
Consumo ingredienti: monitoraggio delle materie prime utilizzate nella produzione.
Food Cost: calcolo dei costi stimati degli ingredienti impiegati nei prodotti venduti.
Utile netto: riepilogo economico con confronto tra ricavi e costi considerati dal sistema.
Margini: monitoraggio della redditività dei prodotti.
Top prodotti: classifiche dei prodotti più venduti.
⚙️ 8. PANNELLO AMMINISTRATIVO E CONFIGURAZIONE DEL SISTEMA
Pannello centralizzato per la configurazione e la gestione dell'intera piattaforma.

Menu e prodotti
Creazione, modifica ed eliminazione di categorie e prodotti.
Gestione degli ingredienti associati ai prodotti.
Configurazione di prezzi, allergeni e grammature.
Ordinamento dinamico delle categorie e dei prodotti.
Configurazione dei reparti di produzione.
Calendario e orari di apertura
Gestione degli orari settimanali ordinari.
Calendario dedicato alla pianificazione delle aperture straordinarie.
Registrazione delle chiusure straordinarie e delle giornate di ferie.
Gestione delle variazioni rispetto al normale calendario settimanale.
Configurazione dei servizi
Abilitazione e disabilitazione dei diversi canali di vendita.
Configurazione di ritiro alla cassa, asporto, servizio al tavolo e consegna a domicilio.
Gestione coupon
Creazione e configurazione dei coupon.
Gestione delle campagne di fidelizzazione.
Creazione dei buoni destinati al Coupon Shop.
Gestione delle iniziative promozionali e dei buoni regalo.
🖥️ 9. CMS E PAGINA INFORMATIVA
Pagina Chi Siamo: sezione pubblica personalizzabile per presentare brevemente l'attività.
Gestione contenuti: modifica dei testi informativi direttamente dal pannello amministrativo.
Gestione immagini: possibilità di aggiungere e modificare le immagini presenti nella pagina.
Vetrina pubblica: aggiornamento dei contenuti senza dover intervenire direttamente sul codice sorgente.
🎯 OBIETTIVO DEL PROGETTO
Realizzare una piattaforma gestionale completa e modulare, capace di centralizzare i processi operativi, amministrativi e commerciali di una pizzeria o di un ristorante.

Il progetto integra in un unico ecosistema:

Gestione clienti e fidelizzazione.
Ricezione e smistamento degli ordini.
Pianificazione della produzione.
Coordinamento tra cucina e sala.
Gestione della cassa e dei pagamenti.
Organizzazione delle consegne.
Monitoraggio del magazzino e dei consumi.
Analisi finanziaria e controllo dei margini.
L'obiettivo è ridurre la frammentazione degli strumenti gestionali, automatizzare le operazioni ricorrenti e migliorare il coordinamento tra i diversi reparti dell'attività.
