Exemple de contenu d'un fichier `pytest.ini` avec les informations pour gérer le logging.

```INI
[pytest]
minversion = 7.2

log_cli=true
log_level=DEBUG
log_format = %(asctime)s %(levelname)s %(message)s
log_date_format = %Y-%m-%d %H:%M:%S
log_file = pytest-logs.txt
```