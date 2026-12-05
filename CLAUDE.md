# Onestop temp check recorder

Food temperature log (real readings only; no random or auto-filled values).

## Every web app change

1. Edit `index.html`, then copy it to `docs/index.html`.
2. Copy it to the website repo **DeltaDan6969/onestop-website** as `temps.html`.
   The website serves it at `/temps` to signed-in staff and admins only
   (gate: `api/v2/staff-app.php?app=temps`). Commit and push both repos;
   the website push deploys to IONOS.
