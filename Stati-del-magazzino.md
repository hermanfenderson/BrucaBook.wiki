A magazzino ho tante righe per quanti sono gli EAN.
Dentro EAN genero una riga per ogni oggetto fisico che entra o esce in libreria. 
Il libro che esce dalla libreria... si smaterializza. Questo vuol dire che un libro può entrare una sola volta e uscire una sola volta in libreria. 
Una resa cliente è gestita logicamente a tutti gli effetti come un nuovo libro che viene acquistato al prezzo che viene rimborsato al cliente.
Stando cosi' le cose... un libro passa un numero finito di stati.
- Viene ordinato da un cliente
- Viene ordinato al fornitore
- Entra materialmente in magazzino come esito:  
 
A. di una bolla di consegna (ha un prezzo di acquisto)  

B. di un reso cliente (ha come prezzo di acquisto il valore rimborsato al cliente)  

C. di una rettifica inventariale (e' comparso magicamente.. è acquistato a zero o al prezzo di listino [da definire])  

- Esce materialmente dal magazzino come esito
A. di una vendita (al prezzo di vendita)
B. di una resa (al prezzo rimborsato con la resa)
C. di una rettifica inventariale (è perso... va considerato venduto a zero).

