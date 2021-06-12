The Cameron è una web app di condivisione e pubblicazione articoli. L'utente ha la possibilità di accedere come guest, registrato o abbonato e, in base al grado posseduto, può accedere a funzionalità ed articoli differenti, è possibile definire delle preferenze di lettura (scientifico, informatico, fantascienza....) e salvare o seguire i testi e gli autori preferiti.

### Componenti gruppo

- Leonardo Javier Malcotti, 203097, leonardo.malcotti@studenti.unitn.it
- Francesca Elipanni, 201983, francesca.elipanni@studenti.unitn.it
- Andrea Lovo, 202587, andrea.lovo@studenti.unitn.it
- Filippo Fanton, 200581, filippo.fanton@studenti.unitn.it

### Brainstorming

* [Document](https://github.com/LeonardoMalcotti/TheCameron/wiki/Brainstorming)

* [Product Backlog](https://docs.google.com/spreadsheets/d/1nT33xRQweB162Ilxq3Zt4q_0o57-XM8jJG8rS4yGwcM/edit#gid=0)

## Introduzione

Il progetto ha avuto un andamento regolare per quando riguardo lo sviluppo, ha seguito in maniera coerente il product backlog e le user stories sono state concluse con poche variazioni. Segnaliamo, tuttavia, i tempi previsti per lo sviluppo che non sono stati congrui con i tempi effettivi, i giorni di lavoro sono stati dilazionati nel tempo posticipando la consegna, mentre le unità di ore previste per le user stories sono state in molti casi sovrastimate.

### Link 

* [Apiary](https://app.apiary.io/thecameron/editor)

* [Heroku](https://thecameron.herokuapp.com)

### Architettura

![Image](https://github.com/LeonardoMalcotti/TheCameron/blob/0e81e4d67d3b7b978304dc9511e33a7eab91a83e/image/Blank%20diagram.png)

### Organizzazione repository

La repository è stata suddivisa tra front-end e back-end che a sua volta contengono le cartelle delle specifiche dei lavori:
> Back-end -> Models / HTTPCalls -> Test

> Front-end -> Pages / Scripts / Styles

### Strategia di Branch

Per mantenere ordine all'interno della repository come strategia abbiamo preferito usare Git Feature Branch Workflow, poichè abbiamo potuto sviluppare parallelamente più user stories, mentre il branch main è sempre rimasto stabile.

### Definition of Done

Una feature, user story o item è concluso se:
* il codice implementa le funzionalità richieste
* i test sono adeguati e non riscontrano errori
* avviene una revisione da altre due persone (diverse dal sviluppatore)
* i commenti sono completi e ben esplicativi


## Sprint

### Introduzione e Prescrizioni scrum 

Durante la progettazione Leonardo Malcotti ha rivestito il ruolo di Scrum Master monitorando i progressi e dividendo e organizzando il lavoro. Nei daily scrum sono state definite l'API, la documentazione e la suddivisione delle user stories in base alla mole di lavoro che presentavano, il team ha lavorato a coppie per potersi coordinare meglio nella fase di testing.

### Backlog grooming e sviluppo

Come accennato in precedenza il product backlog non ha avuto particolari variazioni, è rimasto coerente alla stesura iniziale.
Come modifiche possiamo segnalare la user story 10 la quale richiedeva una homepage personalizzata per utenti abbonati che, tuttavia, abbiamo deciso di togliere poiché superflua. Possiamo aggiungere che graficamente non abbiamo tenuto la stesura del mockup iniziale modificandola nel corso del lavoro.
Nel secondo sprint oltre alle user stories predefinite sono stati aggiungi due Item riguardanti correzioni front-end e back-end (causa merge), grafica, controllo API e test, organizzazione del codice con commenti e documentazione finale. A livello di svilluppo molte tecniche e strategie le abbiamo sviluppate durante il percorso, per esempio non presentiamo un Committing strategy, in fase di testing abbiamo preferito sviluppare dei test atomici per ogni chiamata focalizzandoci in particolare nelle possibili risposte di errore.

### Dinamiche di gruppo

Il team ha lavorato bene, con una partecipazione generale da parte di tutti i membri e una continua esposizione dei dubbi sorti durante il lavoro. All'inizio le conoscenze non erano omogenee tra i vari membri ma nello sviluppo si sono sufficientemente allineate. Per svolgere le user stories ci siamo divisi in coppie per avvantaggiare la fase di testing e prendere decisioni comuni, il team in questo modo ha sempre avuto un controllo generale durante tutto lo sviluppo.

## Sprint 1

Lo sprint 1 raggruppa tutte le funzionalità base, per un totale di 11 User Stories. Al termine dello sprint ogni feature ha una implementazione front-end funzionale ai test delle chiamate e delle funzionalità implementate del sito, ovvero la possibilità di registrarsi, loggarsi e abbonarsi, scrivere e leggere articoli e avere un homepage e poter effettuare ricerche tra autori e articoli. Essendo maggiormente complesso rispetto al secondo è stato preferito creare un'interfaccia base senza particolarità grafiche.

![](https://github.com/LeonardoMalcotti/TheCameron/blob/cea67b0709cd69c4345726c10bd9e7f84b94ff1d/image/chart1.png)

Come possiamo notare dal burndown chart lo sviluppo ha avuto un andamento piuttosto regolare, le ore di lavoro previste erano 84 mentre le ore effettive di lavoro sono state 74,5 in 17 giorni lavorativi, alcuni task hanno richiesto meno ore del previsto.

Linea Blu definisce l'andamento previsto a 84 ore lavorative.

Linea Verde definisce l'andamento ipotetico delle ore effettive, 74,5

Linea Rosso definisce l'andamento effettivo del lavoro

* [Sprint backlog](https://docs.google.com/spreadsheets/d/1iq2Y3-EQVXpjwhRFGDwBuISH93vBWXl9fhQhq9eQkT4/edit#gid=0)

* [Set up project](https://github.com/LeonardoMalcotti/TheCameron/projects/1)

* [Test cases 1](https://docs.google.com/spreadsheets/d/18GbVDOhSuMv0U7PHTkqs1sLvwep1R6Rc/edit#gid=440424020)

### Commento

Durante questo primo sprint il team ha lavorato in maniera coesa, ci è piaciuto molto il clima di aiuto e collaborazione creato, la suddivisione del lavoro è stata equa e il lavoro tra coppie, per lo sviluppo e il testing, è stato molto produttivo. Il tempo di lavoro tuttavia è stato dilazionato, molti giorni non sono stati produttivi e i 17 giorni previsti per il primo sprint sono stati suddivisi in poco più di un mese.


## Sprint 2

Nel secondo sprint sono state terminate le ultime 5 user stories riguardanti la gestione delle preferenze, la restrizioni degli articoli a utenti non abbonati, la possibilità di seguire gli autori e la lettura sulla base delle preferenze dell'utente. Inoltre la fine dello sprint è stata incentrata sulla sistemazione dello sviluppo UI, quindi l'inserimento di interfacce grafiche, e le correzioni generali causate dai merge.

![](https://github.com/LeonardoMalcotti/TheCameron/blob/65c6154a85f1ad8818a3646f2b38450b06404632/image/chart2.png)

Dal burndown chart, come nel primo sprint, si può notare che le ore stimate di lavoro sono state superiori alle ore effettive di lavoro, in particolare sono state stimate 72 ore e il lavoro ha richiesto 68,5 ore. Il lavoro e le ore sono state dilazionate nel tempo come il primo sprint ma siamo comunque riusciti a concludere il lavoro in 14 giorni lavorativi. Verso la metà dei giorni disponibili si può notare che il ritmo lavorativo ha leggermente rallentato portando più lavoro nei giorni finali per sviluppare gli item richiesti.

Linea Blu definisce l'andamento previsto a 72 ore lavorative.

Linea Verde definisce l'andamento ipotetico delle ore effettive, 68,5

Linea Rosso definisce l'andamento effettivo del lavoro

* [Sprint backlog](https://docs.google.com/spreadsheets/d/1oWE7JZeryTlE7SwRYtroFvpykME0LyC3REStamVWYvY/edit)

* [Set up project](https://github.com/LeonardoMalcotti/TheCameron/projects/2)

* [Test cases 2](https://docs.google.com/spreadsheets/d/11oGFdyBGam-vRw1_jLeWh1wH0qBhMb8B/edit#gid=1384429255)
> Alcuni test sono stati riportati nel primo documento di test poiché sono stati un ampliamento di user precedenti, per esempio l'aggiunta di tag.

### Commento

Nel secondo sprint abbiamo riscontrato i medesimi problemi di tempo del primo sprint, ovvero i 14 giorni lavorativi sono stati dilazionati in quasi un mese. Anche qui il team è stato coeso, molte user stories sono state iniziate dal membro volontario ma sono state sistemate, corrette o concluse con gli altri membri. Ogni user stories è stata sviluppata da un 'volontario' ma a differenza del primo sprint ogni membro ha contribuito allo sviluppo, poiché le user stories avevo molte parti comuni e doveva dunque mantenere le stesse logiche.


## Heroku - How to demo offline 

* [Heroku](https://thecameron.herokuapp.com)

Per l'utilizzo in locale della web app è necessario aver installato :

- node.js

- Heroku CLI

Per avviare in locale la web app è necessario clonare in locale la repository e navigare nella root directory del progetto, successivamente eseguire i seguenti comandi:

- `npm install`

- `heroku local web`

Se non si dispone di un file .env locale si possono utilizzare le variabili usate da heroku con il comando:

- `heroku config -s >> .env`

Avviato il server, per accedere alla pagina andare all'url `http://localhost:8080/`