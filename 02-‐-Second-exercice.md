Nous sommes en charge d'une application de streaming video et devons gérer la partie *media-center*.

Les données sont sous sous la forme d'un dictionnaire avec la structure suivante :

```python
media = {'title': 'Star Wars',
	 'duration': 121,
	 'viewed': True}
```

La clef `viewed` est celle qui va nous intéresser. Elle indique si un utilisateur a vu ou non ce média.

Dans le module `project.pyflix`, créez un module `media_utils`. Écrivez une fonction `is_viewed(media:dict) -> bool` qui retourne `True` si l'épisode est vu sinon `False`. Écrivez également les tests qui assurent que cela fonctionne.