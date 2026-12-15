# CampusConnect

CampusConnect est un projet d'application web pour découvrir les événements d'un campus et s'y inscrire.

Aujourd'hui, ces événements sont annoncés par des affiches, des réseaux sociaux et des messages de groupe. Le projet vise à :

- réunir les événements du campus au même endroit ;
- permettre aux étudiants de s'inscrire facilement ;
- aider les organisateurs à prévoir le nombre de participants.

## État du projet

**Phase : conception.** Ce dépôt contient de la documentation et des diagrammes. L'application n'est pas développée : il n'y a donc rien à installer ni à lancer.

## Fonctionnalités envisagées

| Fonctionnalité | Utilisateur | Tickets Jira |
|---|---|---|
| Consulter les événements à venir | Étudiant | CAM-54 |
| Rechercher et filtrer les événements | Étudiant | CAM-59, CAM-60, CAM-61 |
| S'inscrire et annuler son inscription | Étudiant | CAM-57, CAM-62 |
| Créer et modifier un événement | Organisateur | CAM-58, CAM-63 |
| Consulter les inscrits | Organisateur | CAM-65 |

## Outils

- **Jira** : Product Backlog et Sprints ([projet CAM](https://snowden1337.atlassian.net/jira/software/projects/CAM/boards/35/backlog))
- **Confluence** : documentation du projet
- **GitHub** : README, notes de Sprint et sources des diagrammes

L'accès à Jira et à Confluence est réservé aux personnes autorisées.

## Documentation

- [Espace Confluence CampusConnect](https://snowden1337.atlassian.net/wiki/spaces/CampusConn/overview)
- Diagrammes UML (source PlantUML et image) :
  - Cas d'utilisation : [source](docs/uml/cas_utilisation.puml), [image](docs/uml/cas_utilisation.png)
  - Classes : [source](docs/uml/classes.puml), [image](docs/uml/classes.png)
  - Séquence : s'inscrire à un événement : [source](docs/uml/sequence_inscription.puml), [image](docs/uml/sequence_inscription.png)
- Notes du Sprint 1 : [SPRINT_NOTES.md](https://github.com/tibo1337/campusconnect-td3/blob/docs/CAM-55-sprint-notes/SPRINT_NOTES.md) (branche `docs/CAM-55-sprint-notes`)

## Diagrammes UML

Conception envisagée, à valider avec le Product Owner.

### Cas d'utilisation

![Diagramme de cas d'utilisation](docs/uml/cas_utilisation.png)

### Classes

![Diagramme de classes](docs/uml/classes.png)

### Séquence : s'inscrire à un événement

![Diagramme de séquence de l'inscription](docs/uml/sequence_inscription.png)

## Contribuer

1. Partir d'un ticket Jira existant.
2. Créer une branche avec la clé du ticket, par exemple `docs/CAM-57-specification`.
3. Commencer le message de commit par cette clé, par exemple `CAM-57 : précise le cas de l'événement complet`.
4. Ouvrir une Pull Request et la faire relire par un autre membre de l'équipe.
5. Si une règle change, mettre à jour Jira, Confluence et les diagrammes concernés.

Ne pas présenter une fonctionnalité prévue comme terminée. Ne pas publier de mot de passe ni de données personnelles.
