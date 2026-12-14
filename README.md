# SOMLAN Marius — Portfolio

Site personnel statique de SOMLAN Marius, statisticien et Data Analyst. Ce site est destiné au dépôt personnel [`somlanmarius/somlan-marius.github.io`](https://github.com/somlanmarius/somlan-marius.github.io), et non au dépôt de l’équipe Samedis de l’IA.

## Personnaliser

- Modifier les textes et sections dans `index.html`.
- Ajuster les couleurs et la mise en page dans `styles.css`.
- Le profil GitHub utilisé est `somlanmarius`.
- `CV_SOMLAN_Marius.pdf` est proposé en téléchargement depuis la page. Vérifier ses coordonnées et autres informations personnelles avant la publication.
- Les informations de contact privées et les éléments de parcours non confirmés ne sont pas inventés.

## Lancer localement

```bash
python -m http.server 8000
```

Ouvrir ensuite `http://localhost:8000`.

## Publication sur GitHub Pages

Le workflow `.github/workflows/deploy.yml` publie le site après un push sur `main`. Dans le dépôt personnel, choisir **Settings → Pages → Build and deployment → Source: GitHub Actions**. Le dépôt existant porte un nom de projet, donc GitHub Pages utilisera l’adresse `https://somlanmarius.github.io/somlan-marius.github.io/`.
