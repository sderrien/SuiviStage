# SuiviStage

## Lancer le serveur

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```

## Vérifier l'application

```bash
python manage.py test core
```

## Accès

- Application: `http://127.0.0.1:8000/`
- Connexion avec email ou identifiant selon les comptes existants
# SuiviStage
