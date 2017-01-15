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


In situazioni "normali" vendo un libro solo se lo ho a magazzino. Questa cosa però può avere eccezioni...   
In particolare... se vendo un libro prima di caricare la sua bolla e se vendo un libro che sia in magazzino senza che il software abbia registrato la sua presenza (errore materiale). Per gestire questi casi ho introdotto il concetto di "orfano".  
Un oggetto "orfano" ha uno stato di ingresso in libreria "fantasma". Questa situazione verrà sanata alla prima bolla o per rettifica inventariale. 
Quando la situazione si sana andrò a correggere la riga in stato 'ORFANO' senza cambiare la sequenza dell'evento e neanche il suo timestamp e la sua data di riferimento. La correzione è puramente tecnica e la situazione a magazzino deve essere quella dello stato successivo. _Su questa cosa devo riflettere ancora un po'. _

Dovrò gestire nei report di magazzino e altrove l'avviso che ci sono libri "orfani".  



 





