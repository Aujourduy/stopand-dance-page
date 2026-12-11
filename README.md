# stopand.dance — page d'au revoir

Page statique servie par **GitHub Pages** sur https://stopand.dance
(l'agenda Rails est arrêté depuis décembre 2026, code dans le repo privé `agenda`).

## Modifier le texte

**Depuis le navigateur (ordinateur ou téléphone) :**
1. Ouvrir https://github.com/Aujourduy/stopand-dance-page/edit/main/index.html
2. Modifier le texte entre les deux repères ✏️ (un paragraphe = `<p>…</p>`)
3. « Commit changes » → en ligne en 1 à 2 minutes

**En local :** éditer `index.html`, puis `git commit -am "…" && git push`.

## Fichiers

- `index.html` — la page (CSS intégré, aucune dépendance à compiler)
- `404.html` — renvoie les anciennes URLs de l'agenda vers l'accueil
- `CNAME` — domaine personnalisé (ne pas supprimer)
- DNS chez Cloudflare : 4 enregistrements A vers GitHub Pages (non proxifiés) + `www` en CNAME vers `aujourduy.github.io`
