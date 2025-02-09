Toujours dans la gestion de nos médias, la donnée a évoluée.Les fonctionnels se sont rendus compte qu'un simple booléen ne renseigne pas sur la popularité de l'épisode. La nouvelle valeur associée à `"viewed"` est donc un entier représentant le nombre de fois où l'épisode a été vu.

Mais, les données précédentes peuvent toujours être rencontrées. Il faut donc faire évoluer en toute sérénité la fonction précédente pour qu'elle ai le bon comportement quel que soit la donnée.

Voici un exemple de nouvelles données :

```python
media = {'title': 'Star Wars',
		 'duration': 121,
		 'viewed': 16}
		 
media = {'title': 'Star Wars: Episode I - The Phantom Menace',
		 'duration': 136,
		 'viewed': 0}		 
```

La première est un média vu, la seconde un média non-vu.