# TP7 – Réponses

Branche : `feature/tp-actions` – workflow : `.github/workflows/tp-actions.yml`
Actions locales : `.github/actions/build-info` (composite) et `.github/actions/docker-hello` (Docker)

**Q1.** Tous les inputs de `actions/checkout` ont une valeur par défaut (dépôt courant, ref du workflow, token automatique) : il peut s'utiliser sans `with`. `actions/setup-node` doit savoir quelle version de Node.js installer, donc `node-version` est fourni via `with`.

**Q2.** Chaque job s'exécute sur un runner neuf, avec son propre système de fichiers. `report.txt` est généré pendant le job `build` et n'est pas commité : il n'existe donc pas dans le dépôt que `verify` récupère. Les deux jobs partagent le même dépôt, mais pas les fichiers créés à l'exécution. L'artefact (`upload-artifact` puis `download-artifact`) sert à transférer le fichier d'un job à l'autre.

**Q6.** Le runner démarre avec un espace de travail vide. L'action locale `./.github/actions/build-info` est un fichier du dépôt : `actions/checkout` doit d'abord récupérer le code pour que l'action existe, sinon GitHub ne trouve pas son `action.yml`.

**Q7.** Dans une action composite, les steps `run` n'héritent d'aucun shell par défaut (contrairement à un job classique) : il faut déclarer explicitement `shell: bash`.

## Partie 4 – Action Docker : comparaison

| Élément | Durée |
|---|---|
| Step `Run build info action` (composite) | 0 s |
| Job `docker-hello` complet | 6 s |
| Step `Run docker hello action` (Docker) | 3 s |

L'action composite exécute de simples steps shell directement sur le runner : elle s'exécute en 0 s. L'action Docker doit construire l'image à partir du `Dockerfile` (image alpine:3.20, copie de `entrypoint.sh`) puis lancer le conteneur à chaque exécution : elle prend 3 s, soit nettement plus. Docker apporte en contrepartie un environnement isolé et reproductible, utile quand l'action a besoin d'un langage ou d'outils précis. La sortie `Hello, World` confirme que le conteneur s'est bien exécuté.
