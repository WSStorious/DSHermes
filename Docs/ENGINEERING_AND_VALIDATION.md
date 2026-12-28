# DSHermes — Conception et validation assistées par IA

Statut : méthode proposée pour un éventuel développement ; aucun mandat d'exécution.

## Objectif

Réduire le temps humain de supervision sans réduire les exigences de qualité. Le compilateur, les tests et les contrats doivent absorber autant que possible la vérification répétitive. Ils ne remplacent pas les arbitrages humains sur les besoins, les responsabilités et les risques.

## Référentiels à établir avant développement

1. Cahier des charges fonctionnel : comportements attendus, exclusions, priorités et scénarios d'usage.
2. Spécification architecturale : responsabilités, dépendances autorisées, contrats, propriété des données, états, frontières de confiance et invariants.
3. Référentiel de validation : critères d'acceptation, preuves attendues, tests automatisés, scénarios d'échec et contrôles architecturaux.

Ces documents doivent être suffisamment précis pour déléguer un bloc sans réinterprétation du projet. Ne pas figer chaque détail d'implémentation avant d'en avoir besoin. Les ambiguïtés structurantes remontent à l'utilisateur ; l'agent conserve son autonomie dans le périmètre validé.

## Cycle de livraison proposé

| Étape | Résultat attendu |
|---|---|
| Cadrage | Responsabilité, interfaces, contraintes et critères acceptés |
| Implémentation | Bloc limité au périmètre, tests et documentation nécessaires |
| Contrôles automatisés | Compilation, formatage, lint, tests, dépendances et contrats |
| Revue indépendante | Vérification des preuves, écarts, régressions et risques |
| Arbitrage | Validation technique distincte de l'acceptation utilisateur |
| Intégration | Tests interblocs et conservation des preuves |

Un worker ne doit pas modifier les contrats d'autres blocs pour faire passer ses tests. Toute découverte imposant une modification structurante suspend la partie concernée et fait l'objet d'un arbitrage séparé. Les corrections internes dans le périmètre autorisé ne nécessitent pas une validation humaine ligne par ligne.

## Politique de réutilisation proposée

Les projets existants servent de références pour comprendre des mécanismes, identifier les cas limites et éviter les erreurs déjà connues. Une bibliothèque spécialisée peut être retenue si sa responsabilité est claire, son contrat compatible, sa licence acceptable et sa maintenance soutenable.

L'importation de blocs métier, l'adoption d'un framework structurant et l'introduction d'un runtime supplémentaire nécessitent une décision explicite. Évaluer les dépendances transitives, la compatibilité Windows, le coût d'intégration, les tests, les mises à jour et la possibilité de remplacement. Ne pas importer un composant uniquement parce qu'il résout un problème local.

## Validation à concevoir

- Tests unitaires et tests de contrats pour les blocs ; tests d'intégration pour les frontières.
- Contrôles automatisés du graphe de dépendances, des interfaces et des règles de compilation.
- Tests de reprise, annulation, crash, timeout, concurrence, erreurs de transport et incompatibilités de version.
- Tests d'autorisation, de routage, d'isolation et de non-divulgation des secrets.
- Snapshots ou fixtures des prompts et contextes effectifs, à entrées contrôlées ; distinguer conformité structurelle et comportement du modèle.
- Tests natifs Windows, y compris les opérations de processus et de fichiers ; ne pas assimiler succès WSL et succès Windows.
- Mesures de ressources et de latence sur scénarios représentatifs ; pas de seuil arbitraire avant baseline.

Les résultats doivent être rattachés à une version et une configuration effectives. Un test passant ne prouve que les propriétés couvertes ; une auto-déclaration de conformité n'est pas une preuve indépendante. Rust réduit certaines classes d'erreurs, pas les erreurs métier, les deadlocks, les défauts de conception ni les risques de code unsafe.

## Gouvernance et traçabilité

Les décisions structurantes sont consignées avec leur justification, leurs alternatives et leurs conséquences. Les changements de périmètre, dépendances majeures et modifications de contrats sont soumis à arbitrage. Les preuves et sources nécessaires sont conservées avant toute suppression autorisée. Les livraisons distinguent faits vérifiés, hypothèses, limites et décisions non sollicitées.

Le processus doit rester proportionné : pas de documentation redondante, de revue exhaustive systématique ni de contrôle humain transformé en goulot d'étranglement. L'architecture doit rendre les écarts détectables, pas simplement demander aux agents de ne pas en produire.
