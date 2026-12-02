# Consignes pour Claude

## Carte du code (Graphify)
Avant de chercher dans le code, construire ou rafraîchir la carte (quelques secondes, sans IA ni clé) :

    pip install -q graphifyy 2>/dev/null; graphify update .

Puis s'en servir au lieu de relire tous les fichiers :
- `graphify query "question" --budget 1500` : les fichiers et fonctions liés à une question ;
- `graphify explain "Nom"` : ce qui est relié à un fichier ou une fonction ;
- `graphify affected "Nom"` : ce qui risque de casser si on le modifie (à vérifier avant chaque changement) ;
- `graphify god-nodes` : les pièces centrales du projet.

Le dossier `graphify-out/` reste local (il est dans `.gitignore`).
