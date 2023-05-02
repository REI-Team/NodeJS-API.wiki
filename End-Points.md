# END POINTS IPOP Game
- [Càlcul de la puntuació](#puntuacio)
- [Informació del ranking](#ranking)

## Càlcul de la puntuació<a name="puntuacio"></a>

- La funció calcula les dades d'aquesta forma:

1. Primer agafa les ocupacions que té el cicle escollit, això per poder fer les operacions justes per a tots els cicles.
2. Els encerts es divideixen per nombre d'ocupacions, i el resultat es multiplica per 10.
3. Els errors es divideixen pel nombre d'ocupacions i multiplicat per 5.
4. Se suma el resultat dels encerts i es resta els errors.
5. Per acabar segons el temps se suma més o menys punts (sumen pocs punts per fer-ho més just) i s'arrodoneix el resultat i es guarda a la base de dades.

![](https://github.com/REI-Team/NodeJS-API/blob/main/images/endpoint1.png)


## Informació del ranking<a name="ranking"></a>

- La funció get_ranking ens torna per defecte tota la informació dels vint primers resultats ordenats per puntuació.
- Al front-end farem servir la informació que vulguem.
- En cas que l'anomenada POST ens enviï informació de strart i elements, modificarem la query per començar des del resultat número (start) i mostrar a partir d'aquest element (elements) resultats.

![](https://github.com/REI-Team/NodeJS-API/blob/main/images/endpoint2.png)

