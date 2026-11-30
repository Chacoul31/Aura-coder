# Aura-coder

Application web statique et PWA destinée à présenter des données indexées.

## Aperçu

Le dépôt contient une interface HTML accompagnée de jeux de données JSON, d'un index découpé en plusieurs fichiers et d'un service worker.

## Contenu

- `index.html` : interface principale
- `dataset*.json` : jeux de données
- `index_chunk_*.json` : index segmenté
- `index_meta.json` : métadonnées de l'index
- `manifest.json` : configuration PWA
- `sw.js` : service worker

## Utilisation

Démarrez un serveur local :

```bash
python -m http.server 8000
```

Puis ouvrez `http://localhost:8000`.

## Licence

Distribué sous licence MIT.
