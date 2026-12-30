# DSHermes — Vision

**G0 validé · G1 en cours · Développement de production non autorisé**

## Origine et raison d'être

DSHermes (DeepSeekHermes) serait un harness personnel de travail avec des agents IA, conçu pour des projets longs, des modèles locaux et distants et une orchestration multi-agents maîtrisable. Il répondrait à une difficulté plus fondamentale que le manque de fonctionnalités : pouvoir comprendre, contrôler et maintenir le système qui gouverne les agents.

DIAG a conclu que Hermes en l’état ne répond pas aux besoins. La création de DSHermes est décidée. La [roadmap](ROADMAP.md) distingue cette décision de l’autorisation de développer en G5. Les optimisations Qwen à court terme restent distinctes.

## Ambition

Réunir la continuité de travail appréciée dans Codex, les fonctionnalités de pilotage de Hermes et une architecture explicite inspirée des principes de DeepSeek Harness. Il ne s'agit pas de reproduire intégralement ces produits ni de promettre une meilleure qualité intrinsèque des modèles.

Le système doit rester compréhensible par une petite équipe composée d'un utilisateur et d'agents de développement. La ressource rare est le temps humain de conception, de supervision et de validation, non la seule production de code. Une architecture qui exige une relecture humaine exhaustive de chaque livraison échoue à cet objectif.

## Principes directeurs

**Règle transversale aux six principes : concevoir pour l’évolution, sans concevoir prématurément pour toutes les éventualités.**

Une implémentation spécifique n’est pas nécessairement une dette technique. Elle le devient notamment lorsqu’elle compromet une évolution nécessaire ou introduit un couplage injustifié.

La modularité doit faciliter le changement, pas obliger à l’anticiper. L’objectif est de développer un harness, pas un framework généraliste pour en construire.

Ces six principes validés servent à comparer les architectures candidates en G2. Ils ne prescrivent ni technologie ni infrastructure dédiée.

- **Modularity by design** : séparer les responsabilités et maîtriser les dépendances entre blocs testables, sans exiger que chaque bloc soit remplaçable.
- **API-first** : exposer les capacités applicatives par des interfaces explicites et indépendantes des clients. Aucune logique métier indispensable ne doit être réservée à la GUI.
- **Observability-first** : rendre accessibles à la source les états et configurations effectifs, les décisions, les métriques et les traces d’exécution.
- **Configuration-first** : rendre les paramètres de fonctionnement pris en charge explicites, accessibles, validés et traçables.
- **Interopérabilité** : permettre aux composants de collaborer sans imposer de langage, de transport ou de format d’échange.
- **Extensibilité** : permettre l’ajout ou le remplacement de certaines capacités, notamment par des plugins.

### Garde-fous

Provide an optimized reference setup without forcing users to abandon existing environments. Support user-configured alternatives without promising automatic integration or maintenance for every service. See [U07](G1/TOOLS_AND_SKILLS.md).

- **Observer ne signifie pas tout journaliser.** L’état effectif doit être accessible sans reconstruction systématique à partir des journaux. Les données sensibles doivent rester protégées.
- **Configurer ne signifie pas tout rendre paramétrable.** L’utilisateur doit pouvoir maîtriser les réglages pertinents sans que chaque détail d’implémentation devienne une option.

### Priorités et contraintes

- Robustesse, maintenabilité et transparence priment sur la vitesse de livraison et la sophistication technique.
- Windows natif dès la conception ; aucune dépendance obligatoire à WSL ou MSIX envisagée. Le packaging reste à décider.

## Expérience de travail

Un agent généraliste doit pouvoir travailler directement dans un projet, sans imposer une organisation multi-agents. Un profil spécialisé est un preset réutilisable, pas une conversation ni un projet. Un projet possède ses ressources et ses instructions. Plusieurs conversations indépendantes peuvent utiliser le même profil et le même projet.

Les rôles spécialisés, la délégation et le Kanban complètent cette base. Un pilote peut découper une mission en étapes, déléguer des cartes à des instances isolées et contrôler les résultats avant de libérer les dépendances. Les agents n'ont pas à partager indistinctement leur historique ou leurs mémoires.

Le système doit rendre visibles le modèle effectivement utilisé, les outils disponibles, les autorisations, les instructions injectées, le contexte retenu, les actions en cours et les résultats. Les sessions longues doivent pouvoir être reprises sans dépendre d'un historique conversationnel indéfiniment croissant.

## Orientation technique

La préférence actuelle est un développement propre, avec des bibliothèques spécialisées sélectionnées explicitement. Les harness existants servent d'abord de références ; importer des blocs métier ne constitue pas un raccourci par défaut.

Rust est privilégié pour les composants dont les garanties de compilation, la sûreté mémoire, la concurrence ou la maîtrise des ressources apportent un bénéfice réel. Il ne doit pas être imposé à chaque bloc. Les technologies complémentaires restent ouvertes, notamment C# et Python, sous réserve d'un avantage net à l'échelle du système.

L'organisation concentrique et le monolithe modulaire à micro-noyau sont deux modèles explorés, non deux architectures adoptées. Leur convergence est une séparation claire des responsabilités, des dépendances contrôlées et une isolation sélective. Les anneaux ne doivent pas devenir des frontières artificielles de langage ou des chemins obligatoires pour les requêtes.

## Conditions de réussite

- Le fonctionnement nominal est observable et reproductible.
- Les règles d'autorisation et de routage sont appliquées par le runtime lorsque cela est possible, et pas uniquement confiées au prompt.
- Les blocs peuvent être validés indépendamment, avec des preuves automatisées et des contrats stables.
- Les erreurs et reprises sont explicites ; les défaillances restent contenues autant que possible.
- La charge de supervision humaine reste soutenable sur plusieurs mois.
- Les fonctionnalités essentielles ne dépendent pas d'une interface graphique particulière.

## Hors périmètre actuel

Aucun développement, fork, migration, choix définitif de framework, langage par bloc, protocole, stockage ou GUI. Aucun calendrier ni objectif chiffré de performance n'est validé. La gestion de l'inférence locale demeure du ressort de Strata ; ne pas reconstruire son moteur ou sa gestion mémoire.

## Documents associés

- [Working principles](WORKING_PRINCIPLES.md): standing collaboration, critical review and checkpoint rules across all phases.

- [FUNCTIONAL_SCOPE.md](FUNCTIONAL_SCOPE.md) : périmètre fonctionnel et comportements attendus.
- [ARCHITECTURE.md](ARCHITECTURE.md) : modèle technique de travail et invariants proposés.
- [ENGINEERING_AND_VALIDATION.md](ENGINEERING_AND_VALIDATION.md) : méthode de conception, délégation et validation.
- [DECISIONS_AND_REFERENCES.md](DECISIONS_AND_REFERENCES.md) : orientations, alternatives et références.

Ces annexes préparent un futur cahier des charges ; elles ne le remplacent pas et ne constituent pas une autorisation de mise en œuvre.
