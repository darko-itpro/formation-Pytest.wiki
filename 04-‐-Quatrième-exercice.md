Nous allons revenir sur notre première fonction, `heat_status(temperature:float) -> str`.


## Première partie
En premier lieu, toujours en vous aidant des tests, faites évoluer cette fonction pour qu'elle accepte également des températures sous forme de chaines de caractères. Cette chaine représentant évidemment un décimal ou un entier. La signature devient :
`heat_status(temperature:float|str) -> str`

## Seconde partie
La fonction ne peut donner une valeur cohérente que si elle est dans la plage de fiabilité du capteur. Pour simuler ceci, toute valeur inférieur à 5 ou supérieur à 45 ne peut être traitée. La fonction doit donc lever une `ValueError`.

Assurez-vous du bon comportement de la fonction.