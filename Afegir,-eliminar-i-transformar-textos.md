# Afegir, eliminar i transformar textos

## Afegir text 
    afegir text "<titol>" 
    autor "<autor>" 
    <contingut>
    ****
Afegeix un text al sistema amb un titol, un autor i un contigut. Concretament, el titol esta format per una o mes frases amb la particularitat que l’u ́ltima frase no t ́e per que acabar amb punt, signe d’exclamacio o interrogant. L’autor  ́es una sequencia de paraules sense signes de puntuacio; aquesta sequencia cont ́e nom i cognoms d’una sola persona.

    afegir text "La ciencia. Su metodo y su filosofia"
    autor "Mario Bunge"
    Por medio de la investigacion cientifica, el hombre ha
    alcanzado una reconstruccion conceptual del mundo que
    es cada vez mas amplia, profunda y exacta.
    ****

## Triar text
    triar text {<paraula1> <paraula2>... <paraulaN>}
Permet seleccionar l’únic text que conté les paraules **{paraula1, paraula2**
**,... paraulaN}** per a determinades operacions. Les paraules poden aparèixer
tant en el tı́tol, com en l’autor, com en el contingut. Si hi ha més d’un text
que les contingui o no n’hi ha cap, es considera que no es compleixen els
requeriments de la comanda i, en en aquest cas, s’ha de produir un missatge
d’error tal com s’indica en la secció [error](https://github.com/Sustrak/Gestor-de-textos-i-cites/wiki/Errors).  
En general, ens referirem a l’últim text seleccionat amb la comanda triar text amb l’expressió _últim text triat_.

## Eliminar text
    eliminar text
Elimina del sistema l'últim text triat.

## Substitueix
    substitueix "<paraula1>" per "<paraula2>"
Canvia totes les aparicions de <paraula1> per <paraula2> en l’últim text
triat.

