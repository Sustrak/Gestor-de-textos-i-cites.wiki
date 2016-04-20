# Consultar informació en textos

## Textos autor
    textos autor "<autor>" ?
Mostra tots els textos d’un determinat autor (només el tı́tol de cada text)
ordenats alfabèticament per tı́tol.

## Tots textos
    tots textos ?
Mostra tots els textos emmagatzemats en el sistema (només el tı́tol i l’autor
de cada text) ordenats per autor i després per tı́tol.

## Tots autors
    tots autors ?
Mostra tots els autors indicant per a cadascun el nombre de textos que hi
consten, el nombre total de frases i de paraules dels seus textos (els autors
apareixen ordenats alfabèticament).

## Info
    info ?
Mostra informació de l’últim text triat (autor, tı́tol, nombre de frases, nombre de paraules i cites associades).

## Autor
    autor ?
Mostra l’autor de l’últim text triat.

## Contingut
    contingut ?
Mostra el contingut de l’últim text triat amb les seves frases numerades a
partir de l’1. Per mostrar una frase, s’escriurà el número de frase seguit d’un
espai i de la frase, amb un únic salt de lı́nia al final d’aquesta. En el format
de sortida, els signes de puntuació aniran enganxats a la paraula prèvia i no
hi haurà ni tabuladors ni dos espais seguits.

## Frases x y 
    frases x y ?
Amb x <= y.  
Mostra les frases entre la x-èsima i la y-èsima de l’últim text triat, extrems
inclosos (si x = y, només es mostra una frase).

## Nombre de frases
    nombre de frases ?
Mostra el nombre de frases del contingut de l’últim text triat.

## Nombre de paraules
    nombre de paraules ?
Mostra el nombre de paraules

## Taula de freqüències
    taula de frequencies ?
mostra totes les paraules del contingut del text ordenades decreixentment
per freqüència (per a cada paraula la cadena que la representa i la seva
freqüència) de l’últim text triat. En cas d’empat de freqüència les paraules
s’ordenen creixement, primer per llargada i després alfabèticament.
També podrem consultar les frases que compleixen una expressió booleana de paraules. Formalment, una expressió booleana de paraules és:  
1. Un conjunt de paraules  
2. Una expressió de la forma (e1 & e2) o bé (e1 | e2) on e1 i e2 són expressions booleanes de paraules.

## Frases expressió
    frases <expressió> ?
Mostra les frases del contingut de l’últim text triat que compleixen l’expressió (per a cada frase se’n mostra el seu número i el seu contingut, ordenades creixentment pel seu número). Per exemple:  
`frases (({mel mato} | {fruita}) & {restaurant}) ?`
Mostra les frases que contenen restaurant i, a més, sia mel i mato, sia
fruita.  
D’altra banda,  
`frases ({casa taula} | {aigua}) ?`
o
`frases (({casa} & {taula}) | {aigua}) ?`  
són equivalents i mostren les frases que contenen sia casa i taula, sia aigua
en el contingut de l’últim text triat.

## Frases paraules
    frases "<paraula1> <paraula2> ... <paraulaN>" ?
Mostra les frases on hi apareix (consecutivament) la seqüència de paraules:
**paraula1, paraula2 ... paraulaN** en el contingut de l’últim text
triat.

