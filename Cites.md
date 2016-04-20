# Cites

El sistema permet definir cites a partir del contingut d’un text.  

## Afegir cita
    afegir cita x y
Afegeix una cita al sistema basada en les frases que van de la x-èsima a la
y-èsima (x ≤ y) de l’últim text triat. No es pot afegir una cita que afecti al
mateix text i frases que una cita existent, és a dir, no es permeten dues cites
idèntiques (amb les mateixes frases) del mateix text. No obstant, es permet
que dues cites comparteixin frases parcialment.  
El sistema assigna a cada cita una referència que consisteix en les inicials
de l’autor en majúscula seguides d’un identificador numèric comú a totes les
referències amb les mateixes inicials.  
L’identificador numèric serà sempre el següent al nombre més alt associat mai (des de l’inici de l’execució del sistema) a les mateixes inicials, excepte quan el sistema encara no té cap cita amb les mateixes inicials, en el qual cas serà 1. Per tant, eliminar una cita no afecta al número que s’assignarà en un futur a una cita amb les mateixes inicials.  
A banda, si dos autors comparteixen inicials, compartiran identificador.  
Per exemple, si la primera cita que s’afegeix al sistema és del’autor Enric Fossas, la referència serà EF1. Si la següent cita que afegim és de l’autor Eudald Florit, la seva referència serà EF2.

## Info cita
    info cita "<referència>" ?
Mostra informació d’una cita (autor, tı́tol, número de la frase inicial i número
de la frase final, contingut de la frase o frases que la componen).

## Cites autor
    cites autor "<autor>" ?
Mostra totes les cites d’un determinat autor (per a cada cita se’n mostra la
seva referència, el contingut de les frases, autor i tı́tol del text d’on provenen)
ordenades per refèrencia.

## Cites
  cites ?
Mostra totes les cites de l’últim text triat amb la comanda triar text (per
a cada cita se’n mostra la seva referència, el contingut de les frases, autor i
tı́tol del text d’on provenen) ordenades per referència.

## Totes cites
    totes cites ?
Mostra totes les cites emmagatzemades en el sistema (per a cada cita se’n
mostra la seva referència, el contingut de les frases, autor i tı́tol del text
d’on provenen) ordenades per referència.

## Eliminar cita
    eliminar cita "<referència>"
Elimina la cita amb codi **referència** del sistema. Aquesta és l’única
manera d’eliminar una cita; en particular, eliminar el text que conté la cita
no té repercussions sobre les cites que se n’hagin pogut extreure.
De la mateixa manera, l’operació substitueix no afecta les cites del
text on s’ha aplicat.