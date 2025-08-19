# Heroku Deploy — paketa gati (pa ndryshime në kod)

**Skedarët që duhet të ngarkosh në root të projektit:**
- `Procfile`
- `runtime.txt`
- `requirements.txt`  (ky është marrë nga projekti yt origjinal, ose minimal nëse mungonte)

> *Nuk ke pse të ndryshosh `app.py` asgjë.* Procfile starton: `uvicorn app:app --port $PORT`.

## Deploy me CLI (më e shpejtë)
```bash
heroku login
heroku create qenani-fastapi --region eu
git add Procfile runtime.txt requirements.txt
git commit -m "Heroku files"
# nëse repo s'ka remote heroku:
# heroku git:remote -a qenani-fastapi
git push heroku HEAD:main
heroku ps:scale web=1
heroku open
heroku logs --tail
```

## (Opsionale) Databaza për prodhim
Heroku ka filesystem **ephemeral**. Për të mos humbur të dhëna:
```bash
heroku addons:create heroku-postgresql:mini
# ose vendos një DB të jashtme
# heroku config:set DATABASE_URL="postgres://..."
```

## Deploy nga GitHub (pa CLI)
- Heroku Dashboard → Create app → **Connect to GitHub** → zgjidh repo-n.
- Commit këta 3 skedarë në root → **Deploy Branch**.
- Open app → provo `/health` ose `/`.
```
