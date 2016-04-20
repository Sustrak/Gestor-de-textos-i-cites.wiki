# Error
En el cas que una comanda no respecti els seus requeriments (és a dir, la
informació que necessita l’operació), el sistema escriurà:  
> error

Un exemple seria executar triar text amb un conjunt de paraules que no
es troba en el sistema (perquè no ha estat introduı̈t o perquè ha estat esborrat) o bé fer info ? sense haver triat cap text abans. Altres situacions, per exemple si falten paràmetres de l’operació en l’entrada (per exemple, en la comanda afegir text, ometre l’autor) o la comanda no s’escriu correctament (per exemple afegir test en lloc de afegir text), no les heu de controlar.  
Heu de suposar que aquestes altres situacions no es donaran mai.