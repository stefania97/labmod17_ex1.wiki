## Modellazione del corpo principale
* creo un "box" con dimensioni 10x10x3
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_creo%20box.png)
* clicco su Edit poly (edit poly) in modo da poterlo modificare
* clicco su polygon e seleziono le due facce grandi del box
* cerco il comando inset (sotto edit polygon, nel pannello a destra) e ne applico prima uno da da 1.6 e poi uno da 0.36 
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_inset%20numero%201.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_inset%20numero%202.png)
* solo su una delle due facce (che sarà il retro della boccetta) applico altri due inset, uno da 1,0 e l'altro da 0.36
* selezionando "edge" dal pannello a destra, aggiungo un loop in  prossimità di ciascun inset appena creato
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_aggiungo%204%20loop.png)
* tornando su polygon nel pannello di destra, seleziono adesso le quattro facce piccole del box
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_seleziono%20le%204%20facce%20piccole.png)
* creo un inset da 1.25 e poi applico un'estruzione (by local normals) di 0.2
* torno su edge (pannelo di destra) e seleziono tutti gli edge verticali (IMPORTANTE: selezionare gli edge di entrambe le facce, ci si può aiutare con la visione "wireframe") e clicco su connect (pannello a destra)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_seleziono%20gli%20edge%20orizzontali.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_connect%20verticale.png)
* ripeto il procedimento con gli edge orizzontali
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_connect%20orizzontale.png)
* seleziono contemporaneamente (tenendo premuto ctrl) i vertici (da entrambe le facce) delle diagonali e li scalo fino ad ottenere un ottagono
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_seleziono%20i%20vertici.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_scalo%20i%20vertici.png)


## Modellazione della base
* seleziono gli edges evidenziati in figura e clicco su connect
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2%20seleziono%20edges%20per%20connect.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2.1%20conncect.png)
* seleziono i polygon al di sotto della linea appena tracciata e li elimino
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2.2%20seleziono%20polygons.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2.3%20elimino%20polyogns.png)
* appiattisco i vertici e li allineo
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2.4%20appiattisco%20vertex.png)
* clicco su border e poi su cap (pannello di destra)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2.5%20seleziono%20border.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2.6%20cap.png)
* seleziono gli edges laterali della base e clicco su connect
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/4_seleziono%20edges.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/4_1%20connect.png)
* ripeto l'operazione con gli edges orizzontali
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/4_2%20seleziono2.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/4_3%20connect2.png)
* seleziono la faccia appena creata e applico bevel
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/4_4%20polygon.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/4_5%20bevel.png)



## Modellazione del tappo
*creo una sfera con 8 segmenti ed elimino i polygon inferiori
*seleziono il border e lo estrudo con muovi+shift
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/5_creo%20tappo.png)
* scalo gli edges in modo da fargli assumere la giusta forma
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/5_scalo.png)
* applico il turbo momentaneamente per vedere l'effetto finale
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/6_turbo.png)

* unisco il tappo alla boccetta e clicco su "attach" per renderlo un unico oggetto
* applico il turbosmooth a tutto con iterazioni 3

