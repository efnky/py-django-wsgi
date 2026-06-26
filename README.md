# py-django-wsgi

Django served over **WSGI** (`proj/wsgi.py` + `gunicorn`), via the committed
`Procfile`.

## Expected on deploy
**Classic happy-path.** `gunicorn proj.wsgi` boots the Django WSGI app. Should
build and serve on the inferred port.

## Run
```bash
pip install -r requirements.txt
gunicorn proj.wsgi --bind 0.0.0.0:8000
```
