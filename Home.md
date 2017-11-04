## Modellazione del corpo principale
* creo un "box" con dimensioni 10x10x3
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_creo%20box.png)
* lo rendo una "editable poly" (tasto destro -> convert to -> editable poly)
* clicco su polygon e seleziono le due facce grandi del box
* cerco il comando inset (sotto edit polygon, nel pannello a destra) e ne applico prima uno da da 1.6 e poi uno da 0.36 
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_inset%20numero%201.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_inset%20numero%202.png)
* solo su una delle due facce (che sarà il retro della boccetta) applico altri due inset, uno da 1,0 e l'altro da 0.36
* selezionando "edge" dal pannello a destra, clicco su Swift loop in alto e aggiungo 4 loop in prossimità degli inset appena creati, da entrambe le facce
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_aggiungo%204%20loop.png)
* tornando su polygon nel pannello di destra, seleziono adesso le quattro facce piccole del box
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_seleziono%20le%204%20facce%20piccole.png)
* creo un inset da 1.25 e poi applico un'estruzione (by local normals) di 0.2
* estrudo anche i polygon creati precedentemente sulle facce grandi
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_estrudo%20gli%20inset.png)
* torno su edge (pannelo di destra) e seleziono tutti gli edge verticali (IMPORTANTE: selezionare gli edge di entrambe le facce, ci si può aiutare con la visione "wireframe") e clicco prima su Ring e poi su connect (pannello a destra)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_seleziono%20gli%20edge%20orizzontali.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_connect%20verticale.png)
* ripeto il procedimento con gli edge orizzontali
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_connect%20orizzontale.png)
* seleziono contemporaneamente (tenendo premuto ctrl) i vertici (da entrambe le facce) delle diagonali e li scalo fino ad ottenere un ottagono
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_seleziono%20i%20vertici.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_scalo%20i%20vertici.png)
* seleziono i vertici centrali e li scalo lungo l'asse y verso l'esterno
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_scalo%20vertici%20centro.png)
* attivo il turbosmooth e imposto "iterations" a 3
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/1_attivo%20turbo.png)


## Modellazione della base
* applico il modificatore "slice" alla base del corpo principale (lo si trova nel menù a tendina dei modificatori sulla destra)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2_slice.png)
* creo una nuova edit poly, clicco su border e seleziono il bordo vuoto appena tagliato
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2_border.png)
* aggiungo un "cap", ovvero una copertura piatta (il comando lo si trova nel pannello di destra sotto "edi borders")
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2_cap.png)
* clicco su polygon e poi su "cut" (nel pannello di destra sotto "edit geometry") creando due tagli per escludere la parte che non serve per la base
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2_cut.png)
* seleziono solo la polygon centrale e applico un inset da 0.45 e poi estrudo di 0.34
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/2_inset%20e%20extrude.png)


## Modellazione del collo della boccetta
* creo una nuove edit poly, clicco su edge, seleziono gli edge in corrispondenza del collo della boccetta e cancello (canc da tastiera)
* clicco su border e tenendo premuto shift + muovi verso l'alto creo il collo della boccetta
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/3_seleziono%20gli%20edge.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/3_cancello.png)
* clicco su vertex e seleziono i vertici in prossimità del collo e li scalo in modo da diminuire il loro spessore man mano che ci si avvicina al collo
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/3_seleziono%20vertici%20prossimi%20al%20collo.png)
* seleziono i vertici in cima al collo e li scalo completamente secondo l'asse y, in modo da renderli piatti. Poi li scalo in modo da fargli assumere la giusta conformazione
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/3_appiattisco%20i%20vertici%20in%20cima.png)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/3_scalo%20i%20vertici%20in%20cima.png)
* aggiungo un loop a metà del collo e applico il turbosmooth con iterations 1
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/3_turbosmooth.png)


## Modellazione del tappo
* creo il profilo del tappo usando i punti minimi necessari (strumento linea nel pannello a destra) per una forma ancora approssimativa
* seleziono i vertici che voglio modellare-> tasto destro -> Bezier corner -> strumento muovi e faccio assumere loro la forma più corretta (https://www.youtube.com/watch?v=Qjnz8JEfOlU)
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/4_linea%20e%20tappo.png)
* quando sono soddisfatta della sagoma esco da vertex e clicco su line, poi applicho il modificatore "lathe" che fa ruotare la linea di 360° e aumento i segmenti in modo da rendere il tappo più curvo
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/4_tappo%20finito.png)
* unisco il tappo alla boccetta e clicco su "attach" per renderlo un unico oggetto

ed ecco il risultato
![](https://github.com/stefania97/labmod17_ex1/blob/master/img/tutorial/finale.png)
