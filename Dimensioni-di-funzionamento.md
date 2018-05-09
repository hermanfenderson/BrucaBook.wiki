BrucaBook è progettato per funzionare con una dimensione minima del viewport di 960x540px e una massima di 1920x1080px (FHD).

In questo modo gira anche su Ipad.

Sotto le dimensioni minime non ci sono garanzie di funzionamento. Sopra le massime potrebbe non garantire una esperienza utente particolarmente felice...


Per far funzionare il software ho due set di proprietà persistite nello stato... Una "measures" che misura la dimensione reale di certe componenti a video, specifiche e comuni. Una "geometry" che fissa in modo parametrico o calcolato le dimensioni.

Brucabook è immaginato per stare sempre nella dimensione del viewport.

Generalità

Ha un sider di 80px collapsed che diventa di 200px. Non è possibile espandere il sider fino a una dimensione del viewport di 1080 px (960+200-80).  

Ha un header di 64px.

Schermata scontrino
E' fatta di 2 colonne. 
Quella di sinistra contiene l'elenco degli scontrini (span 6). Quindi misura in larghezza (vpWidth - siderWidth) * 6 / 24 (un quarto della dimensione del content). Quindi va da un minimo di (960 - 80) / 4 = 220 px a un massimo del doppio. (440px). [se non cambio il numero di span a disposizione]. 

Contiene una tabella con font di 12pt (contro i 14pt standard). Quindi i titoli occupano i 6/7 dello spazio della tabella principale.

Mi servono 110px per numero scontrino e prezzo. Quindi per titoli ho uno spazio che va da 110px.
Formula  ((vpWidth - siderWidth) * 6 / 24) - 110px.


La seconda colonna è a sua volta divisa in due colonne.

Una dovrebbe essere larga 180px.  La parte restante per differenza. 

Quindi la parte restante ha una dimensione che va da: 660px - 180px = 480px a 1320px - 180px = 1140px.



 

