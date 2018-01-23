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
* adesso seleziono tutti gli edge verticali (IMPORTANTE: selezionare gli edge di entrambe le facce, ci si può aiutare con la visione "wireframe") e clicco su connect (pannello a destra)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_seleziono%20gli%20edge%20orizzontali.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_connect%20verticale.png)
* ripeto il procedimento con gli edge orizzontali
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_connect%20orizzontale.png)
*creo un foro sulla parte superiore per il collo della boccetta. Per farlo utilizzo un metodo alternativo alle booleane: faccio incrociare due edges e allargo con il vertice al centro con il comando Chamfer. 
* seleziono contemporaneamente (tenendo premuto ctrl) i vertici (da entrambe le facce) delle diagonali e li scalo fino ad ottenere un ottagono
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_seleziono%20i%20vertici.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_scalo%20i%20vertici.png)
*estrudo il collo della boccetta con shift+muovi verso l'alto 


## Modellazione del tappo
*creo una sfera con 8 segmenti ed elimino i polygon inferiori
*seleziono il bordo e lo estrudo con muovi+shift
* scalo gli edges in modo da fargli assumere la giusta forma


* unisco il tappo alla boccetta e clicco su "attach" per renderlo un unico oggetto
* applico il turbosmooth a tutto con iterazioni 2

