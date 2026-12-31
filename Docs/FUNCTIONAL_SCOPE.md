# DSHermes — Périmètre fonctionnel préparatoire

Statut : exigences de vision et propositions à préciser ; pas de spécification contractuelle validée.

Pour les arbitrages G1, consulter la [roadmap](ROADMAP.md), [U01 — Conversations](G1/CONVERSATIONS.md), [U02 — Projects](G1/PROJECTS.md), [U03 — Profiles](G1/PROFILES.md), [U04 — Providers and models](G1/PROVIDERS.md), [U05 — Instructions](G1/INSTRUCTIONS.md) et l’[étude partielle des profils et workspaces](G1/PROFILES_AND_WORKSPACES.md). Les décisions validées priment sur les propositions ci-dessous.

## Entités et séparation des responsabilités

| Entité | Responsabilité | Invariant proposé |
|---|---|---|
| Projet | Ressources, workspace, instructions, suivi | Indépendant du profil et de la conversation |
| Profil | Preset de modèle, outils, instructions, permissions | Réutilisable dans plusieurs conversations |
| Conversation | Historique, contexte, état d'une interaction | Identité distincte du profil |
| Instance d'exécution | Travail effectif d'un agent | Configuration effective et périmètre identifiables |
| Carte Kanban | Mission, dépendances, livrables, validation | La fin du worker ne vaut pas validation du pilote |

Le modèle généraliste reste utilisable sans Kanban ni profil spécialisé. Les profils de type PILOT/CODE sont des spécialisations facultatives de la même architecture.

## Instructions, contexte et mémoire

- Base système concise, principalement statique lorsque cela est compatible avec les besoins fonctionnels ; données dynamiques limitées à ce qui varie réellement.
- See [U05](G1/INSTRUCTIONS.md) for global `DSHERMES.md`, profile `SOUL.md`, project `AGENTS.md` and behavioral precedence. API roles remain open.
- Séparer historique persistant, contexte envoyé au fournisseur, mémoire durable et ressources projet.
- Rendre inspectables les injections, leur provenance, leur version et les transformations du contexte, avec protection des secrets.
- Prévoir une politique explicite de compaction et de reprise. Les décisions et autorisations ne doivent pas être inventées par un résumé.
- Apply [U06](G1/CONTEXT_AND_MEMORY.md) to notes: only scoped individual additions permit agent initiative without prior approval. Skills and instructions retain separate authorization rules.

## Pilotage et délégation

Le pilote définit le périmètre, les livrables et les critères de validation. Les missions simples peuvent rester unitaires ; les missions multi-étapes sont découpées en cartes avec dépendances. Les étapes suivantes restent bloquées jusqu'à validation de la précédente. Le routage modèle/profil est vérifiable avant exécution. Les instances worker ont un contexte et des permissions propres. Les résultats, erreurs, notifications et preuves sont rattachés à la mission.

Les workflows doivent distinguer progression, fin d'exécution, validation technique, acceptation utilisateur et autorisation de publication. À la clôture, la conservation ou suppression des cartes et conversations associées relève d'une décision explicite ; les preuves nécessaires sont préservées avant suppression.

## Modèles et outils

- Providers locaux et distants via adaptateurs ; Strata est une intégration prioritaire envisagée, non une dépendance du noyau.
- Exposer les capacités réellement supportées : modèle, reasoning, sampling, streaming, annulation, outils et métriques disponibles. Ne pas simuler une capacité absente ni changer silencieusement le routage.
- [U07](G1/TOOLS_AND_SKILLS.md) covers operations, guarantees and individual TODO, Plan and Goal interactions. [U08](G1/PERMISSIONS.md) covers permissions, [U09](G1/DELEGATION.md) covers delegation with and without Kanban. [U10](G1/AUTOMATION.md) is independent of projects. [U11–U15](G1/INVENTORY_U11_U15.md) cover extensions, supervision, settings, interface and data management, including the final inventory review.
- Séparer l'exécution des outils potentiellement risqués du processus principal lorsque le risque le justifie. Isolation de processus et sandbox ne sont pas synonymes.
- Les opérations en lecture seule sont distinguées des mutations. Les autorisations sont bornées ; silence, timeout et clarification ne valent pas consentement. Une restauration est une mutation.

## Interfaces et visibilité

Le harness doit pouvoir fonctionner sans GUI. Une CLI ou un client de test peut exercer les capacités applicatives. La future GUI doit notamment rendre accessibles projets, profils, conversations, Kanban, modèles, paramètres effectifs et états d'exécution. Aucun framework graphique retenu.

Les données observables comprennent au minimum l'identité de l'exécution, son état, ses erreurs, ses transitions, son routage et les métriques effectivement disponibles. Les détails, rétention, niveaux de trace et accès sont à spécifier. Une métrique indisponible ne doit pas être présentée comme zéro.

## Questions à arbitrer avant spécification finale

- Périmètre minimal utile et fonctionnalités différables.
- Technical enforcement of U05 instruction and U06 context and memory boundaries.
- Modèles d'autorisation, authentification des providers et protection des secrets.
- Sémantique de reprise, annulation, retry, concurrence et persistance.
- Cycle de vie des extensions, compatibilité des versions, import/export et migration éventuelle.
- Besoins précis de sandbox Windows et contraintes de distribution.

Aucune migration Hermes ni compatibilité avec ses formats internes n'est présumée nécessaire.
