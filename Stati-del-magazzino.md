In generale devo gestire un log di magazzino... e generare il magazzino per calcolo del log... a un dato timestamp.
Potrei ragionare così...
Criterio 1... solo FIFO. Non mi serve gestire l'associazione tra singolo oggetto e gli eventi ad esso associati. Quindi non mi serve associare l'esito di un cambio di stato a un registro ingresso/uscita (così consento di aggiornare il magazzino esclusivamente server-side).
A questo punto è solo un tema di comodità espressiva. Probabilmente mi conviene unire i vari concetti... come righe statiche legate agli oggetti (oggettiMagazzino)... righe che determinano il modo in cui si modificano nel tempo (logOggettiMagazzino).... e il riepilogo del magazzino (che potrebbe essere semplicemente la testata di oggetti).

Vediamo un po'...

1. logOggettiMagazzino (responsabile solo di creare un oggetto e lavora per differenze)
Ogni modifica su un oggetto viene tracciata... 
2. oggettiMagazzino (contiene oggetti piatti con un massimo di 2 stati... ordiniCliente e ordiniFornitore li metto su tabelle diverse eventualmente metterò un trigger che a ingresso di oggetto in magazzino verifica se c'e' un ordineFornitore e segna che il libro è arrivato o un ordine cliente e segna che deve essere consegnato. Credo questa soluzione sia migliore. A questo punto oggettiMagazzino dovrebbe tracciare...per ogni oggetto...
- idOggetto
- inMagazzino
- orfano
- docIngresso
- docUscita
- timestampIngresso
- timestampUscita
- prezzoIngresso
- prezzoUscita

Vediamo i casi...
1. Entra bolla 
Verifico se ho orfani per quell'EAN.
No:
LogOggettiMagazzino
- crea oggetto, timestamp = docBolla
- aggiungi a oggetto creato idOggetto, inMagazzino, docIngresso, timeStampIngresso, prezzoIngresso.
OggettiMagazzino
crea oggetto: timeStamp = docBolla, inMagazzino, docIngresso, timeStampIngresso, prezzoIngresso...
OK mi sto incasinando.

 


STALE! 
Da aggiornare dopo aver fatto riflessioni...sulla gestione degli orfani. 

A magazzino ho tante righe per quanti sono gli EAN.
Dentro EAN genero una riga per ogni oggetto fisico che entra o esce in libreria. 
Il libro che esce dalla libreria... si smaterializza. Questo vuol dire che un libro può entrare una sola volta e uscire una sola volta in libreria. 
Una resa cliente è gestita logicamente a tutti gli effetti come un nuovo libro che viene acquistato al prezzo che viene rimborsato al cliente.
Stando cosi' le cose... un libro passa un numero finito di stati.
- Viene ordinato da un cliente  
- Viene ordinato al fornitore  
- Entra materialmente in magazzino (segno +) come esito:  
    A. di una bolla di consegna (ha un prezzo di acquisto)  
    B. di un reso cliente (ha come prezzo di acquisto il valore rimborsato al cliente)  
    C. di una rettifica inventariale (e' comparso magicamente.. è acquistato a zero o al prezzo di listino [da definire])  

- Esce materialmente dal magazzino (segno -) come esito:    
    A. di una vendita (al prezzo di vendita)   
    B. di una resa (al prezzo rimborsato con la resa)  
    C. di una rettifica inventariale (è perso... va considerato venduto a zero). 

Ordine cliente e ordine fornitore sono step facoltativi. L'ingresso è obbligatorio e l'uscita avviene quando avviene.
Pertanto una riga "oggetto" attraverserà un massimo di 4 stati.  Al massimo due senza segno, poi uno con segno + e infine uno con segno -. Devo salvare questi stati come storicizzazione in modo da consentire analisi del magazzino a una determinata data. Le date che mi interessa salvare sono la data di sistema e la data di riferimento del documento (bolla, scontrino, rettifica, bolla) che genera l'evento. Per semplificare le ricerche le salverò come timestampEvento e dataRiferimentoEvento (oltre ad avere un timestamp e una dataRiferimentoEvento specifiche per ogni tipo di stato.. p.es. timestampVendita e dataRiferimentoVendita).  

In generale avrò quindi una struttura del tipo EAN -> Oggetto -> DatiOggetto, stati (che contiene un array con tutti gli stati in cui è passato l'oggetto compresa per ultima una copia dello stato attuale). In DatiOggetto ho tutte le info che mi interessano. Nota come parlo di ingressi e uscite per maggiore flessibilità nei report

Info interessanti:  
Stati con segno +   
Stato BOLLA: DataIngresso, TimestampAcquisto, PrezzoIngresso, RiferimentoDocIngresso, TipoIngresso 'BOLLA'  
Stato: RESO_CLIENTE: DataIngresso, TimestampAcquisto, PrezzoIngresso, RiferimentoDocIngresso, TipoIngresso 'RESO_CLIENTE'  
Stato: RETTIFICA_IN: DataIngresso, TimestampAcquisto, PrezzoIngresso, RiferimentoDocIngresso, TipoIngresso 'RETTIFICA_IN'  

Stati con segno -   
Stato VENDITA: DataIngresso, TimestampAcquisto, PrezzoIngresso, RiferimentoDocIngresso, TipoIngresso 'TBD', DataUscita, TimestampUscita, PrezzoUscita, RiferimentoDocUscita     
Stato RESA: DataIngresso, TimestampAcquisto, PrezzoIngresso, RiferimentoDocIngresso, TipoIngresso 'TBD', DataUscita, TimestampUscita, PrezzoUscita, RiferimentoDocUscita  
Stato RETTIFICA_OUT: DataIngresso, TimestampAcquisto, PrezzoIngresso, RiferimentoDocIngresso, TipoIngresso 'TBD', DataUscita, TimestampUscita, PrezzoUscita, RiferimentoDocUscita     

Ci sono stati senza segno. Sono l'ordine cliente e l'ordine fornitore. In questo caso traccerò alcune informazioni e il solito puntatore al documento. In ogni stato inoltre per semplicità di ricerca inserirò anche un riferimento al time stamp e alla data riferimento del documento... generico.


In situazioni "normali" vendo un libro solo se lo ho a magazzino. Questa cosa però può avere eccezioni...   
In particolare... se vendo un libro prima di caricare la sua bolla e se vendo un libro che sia in magazzino senza che il software abbia registrato la sua presenza (errore materiale). Per gestire questi casi ho introdotto il concetto di "orfano".  
Un oggetto "orfano" ha uno stato di ingresso in libreria "fantasma". Questa situazione verrà sanata alla prima bolla o per rettifica inventariale. 
Quando la situazione si sana andrò a correggere la riga in stato 'ORFANO' senza cambiare la sequenza (mentre cambio il timestamp e la sua data di riferimento). La correzione è puramente tecnica e la situazione a magazzino deve essere quella dello stato successivo. Inserirò un tag "eraOrfano" per rircordarmi che lo era. 

In generale nel riepilogo di tutti gli oggetti corrispondenti a un EAN inserisco array che indicano: 
1. L'elenco degli oggetti e dello stato per gli orfani da sanare.  
2. L'elenco degli oggetti per i libri a magazzino.  
3. L'elenco degli ordini cliente pendenti. Fino alla vendita   
4. L'elenco degli ordini fornitore pendenti.  Fino all'entrata a magazzino.   

Ogni stato va memorizzato in modo "autoportante" con tutte le informazioni anche degli stati pregressi. In questo modo ho la possibilità di una funzionalità "time machine" con questa regola:  
Prendo l'ultimo stato come sequenza tra tutti gli stati che esistevano a sistema a un determinato tempo (come timestamp o come data documento). In questo modo gestisco correttamente anche gli orfani sanati.   

Dovrò gestire nei report di magazzino e altrove l'avviso che ci sono libri "orfani".  
Inoltre quando entra un libro in corrispondenza a un ordine cliente devo triggerare qualcosa.   

In generale quindi...
Inserimenti. In generale faccio update dello stato e copio nello storico stati...  
1. Ordine cliente... lo carico creando un oggetto nuovo... vuoto (se lo avessi in magazzino...lo darei direttamente al cliente senza ordinarlo). Se ho un ordine fornitore pendente lo appendo li'... devo gestire il caso che l'ordine fornitore non sia legato già a un ordine cliente.  
2. Ordine fornitore...idem. Oggetto nuovo o appeso a ordine cliente se pendente.   
3. Azione con segno + cerco un orfano e lo sano. Se non lo trovo cerco un ordine cliente pendente. Se non lo trovo cerco un ordine pendente. Se non lo trovo carico come riga nuova. In tutti i casi meno orfano incremento il magazzino.   
4. Azione con segno - Cerco un oggetto a magazzino. Se lo trovo, appendo e decremento il magazzino. Se non lo trovo creo un orfano e poi carico la riga.   

Cancellazioni. Per tutte devo ripristinare lo stato precedente o cancellare l'oggetto se non ce ne sono altri.  
1. Ordine cliente e fornitore... cancello e basta.  
2. Azione con segno + se ci sono righe con segno - genero un orfano. Se ci sono ordini cliente o fornitore... gestisco eventuali notifiche...  
3. Azioni con segno - . Elimino e ripristino lo stato precedente. Se lo stato precedente era "orfano" cancello anche questo.    




 




