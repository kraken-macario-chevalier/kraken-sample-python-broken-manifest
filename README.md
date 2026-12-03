# kraken-sample-python-broken-manifest

Variante cassée de `kraken-sample-python` : le manifeste `kraken.yml` n'est pas valide. Type détecté : `python`.

Attendu dans la CI : la validation du manifeste échoue, pas d'image publiée, pas de déploiement.

## Limites

Ce dépôt n'a pas de `Dockerfile` : il ne passe pas tel quel le workflow du Lab 3b. Il sert à la détection des types, aux tests du projet et à la soutenance.

## Branché sur Kraken

Ce dépôt appelle le workflow réutilisable de `kraken-macario-chevalier/kraken` (voir `.github/workflows/ci.yml`).
