# Modellazione di una boccetta di profumo

## 1. Creo i 3 piani ortogonali con le immagini di riferimento
* applico loro la texture con il metodo insegnatoci in aula (https://www.youtube.com/watch?v=-fNFHjatWds) 
![1](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1.%20immagini%20riferimento.png)

## 2. Creo un "box" 
con dimensioni casuali e lo dispongo parallelamente alle immagini di riferimento
* lo rendo trasparente cliccandoci sopra con il tasto destro -> object properties -> flaggo la casella see through 
* infine modifico le dimensioni del box, adattandole alle misure reali delle foto
* premo f4 per la visualizzazione "edged faces"
![2](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2.%20box%20trasparente%20allineato%20con%20le%20immagini.png)

## 3.  Creo gli altri elementi che completano la geometria dell'oggetto
* creo un cilindro pe il collo della bottiglia e un box per il tappo 
* adatto le loro dimensioni a quelle delle foto 
* rendo anche questi trasparenti 
![3](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/3.%20elementi%20per%20il%20tappo.png)

## 4.  Inizio la modellazione del box principale
* tasto destro -> convert to -> editable Poly
* nel pannello modify a destra -> edit Poly -> edge 
* Aggiungo 4 "swift loop" dal pannello in alto nei punti in cui la boccetta si allarga/restringe
* con il comando scala seleziono i loop e faccio assumere la forma rotondeggiante (guardando principalmente la viewport frontale e laterale)
![4](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/4%20aggiungo%20i%20loop.png)
![4.1](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/4.1%20do%20la%20forma%20rotondeggiante.png)

## 5.  Creo il collo della boccetta
* clicco su polygon nel pannello edit poly a destra e seleziono il primo poligono nella parte superiore 
* applico il comando bevel che insieme estrude e ramifica, fino a raggiungere il cilindro del tappo
* rimanendo in edit poly -> edge, aggiungo due loop dove la boccetta si restringe ulteriormente e li scalo
![5](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/5%20seleziono%20il%20poligono%20superiore.png)
![5.1](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/5.1%20bevel%20fino%20a%20raggiungere%20il%20cilindro.png)
![5.2](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/5.2%20aggiungo%20due%20loop%20dove%20si%20restringe.png)
![5.3](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/5.3%20scalo%20i%20due%20loop.png)

## 6. Applico il turbosmooth 
* vedendo la forma finale aggiungo qualche altro loop e li scalo per definire meglio la sagoma
![6](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/6.%20applico%20il%20turbosmooth.png)

## 7. Modifico il tappo
* clicco con il tasto destro sul box del tappo -> convert to -> editable poly
* nel pannello modify a destra -> edit Poly -> edge 
* aggiungo 10 swift loop e li scalo sia nella viewport frontale che laterale, poi applico il turbosmooth
![7](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/7.%20aggiungo%20loop%20del%20tappo%20e%20turbosmooth.png)

## 8. Modifico la base
* clicco sul box principale della boccetta e tolgo (momentaneamente) il turbosmooth
* cliccosu polygon nel pannello edit poly a destra e seleziono l'ultimo poligono nella parte inferiore
* con l'operazione "scala" ramifico la base 
![8](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/8.%20seleziono%20il%20poligono%20inferiore.png)

* la base del profumo presenta un incavo di pochi millimetri che realizzo con l'operazione "extrude" verso l'interno e poi con "scala" lo ramifico verso l'alto
* aggiungo un loop all'esterno della base in corrispondenza dell'incavo in modo da creare lo spessore
![8.1](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/8.1%20creo%20incavo%20e%20aggiungo%20loop.png)

* riattivo il turbosmooth e tra le opzioni inserisco iterations: 2 in modo da aumentare l'effetto smusso
![8.2](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/8.2%20attivo%20turbosmooth.png)

* tolgo il turbosmooth e aggiungo altri due loop, uno sopra e uno sotto il precedente, poco prima della fine della sagoma. Quest'ultimo lo scalo, allargandolo verso l'esterno. 
* riattivo il turbosmooth
![8.3](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/8.3%20aggiungo%20altri%20due%20loop.png)
![8.4](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/8.4%20riattivo%20turbosmooth.png)

## 9. Creo giunti di fabbrica laterali
* disattivo il turbosmooth e clicco su un nuovo edit poly nel pannello a destra -> edge
* creo due loop che corrono lungo il profilo
![9](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/9.%20aggiungo%20loop%20giunti%20laterali.png)

* clicco su edit poly -> polygon e seleziono dalla vista laterale, tenendo premuto crtl, i poligoni che andrò poi ad estrudere di 0,5. Lascio invariati gli ultimi due poligoni in prossimità della base
![9.1](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/9.1%20seleziono%20i%20poligoni.png)
![9.2](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/9.2%20estrudo%20i%20poligoni.png)
* ripeto l'operazione con l'altro lato e attivo il turbosmooth
![9.3](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/9.3%20attivo%20turbosmooth.png)

## 10. Creo le sporgenze sulle due facce
* clicco su edit poly -> polygon e seleziono dalla vista frontale, tenendo premuto crtl, i poligoni centrali
* con il comando "bevel" creo un restringimento della faccia 
* con il comando "estrudi" creo il rientro di 2.0
![10](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/9.4%20faccia%20anteriore.png)

* aggiungo un loop esterno al cerchio appena creato 
![10.1](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/9.5%20aggiungo%20due%20loop.png)

* clicco su edit poly -> vertex aggiungo e muovo i vertici in modo da formare un cerchio
![10.2](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/9.6%20do%20la%20forma%20di%20un%20cerchio.png)
* seleziono i poligoni che si sono creati tra i due loop e li estrudo verso l'esterno, poi attivo il turbosmooth
* ripeto le operazioni nell'altra faccia 
![10.3](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/9.7%20seleziono%20i%20poligoni%20in%20mezzo.png)
![10.4](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/9.8%20turbosmooth.png)

## 11. Creo il liquido all'interno
seguendo questo tutorial, passo dopo passo https://www.youtube.com/watch?v=P1lKAnFTYcc
![11](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/9.9%20liquido.png)