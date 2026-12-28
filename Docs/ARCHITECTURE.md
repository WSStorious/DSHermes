# DSHermes — Architecture de travail

Statut : proposition conceptuelle à arbitrer, indépendante de tout framework.

## Modèle de référence

Le modèle concentrique regroupe les responsabilités et les technologies compatibles ; le modèle à micro-noyau sépare l'infrastructure commune, le contrôle et l'exécution. Leur combinaison est une hypothèse de travail : monolithe modulaire pour les composants de confiance, frontières de processus sélectives, interfaces clientes indépendantes.

```mermaid
flowchart TD
    UI[GUI / CLI / clients] --> API[API applicative]
    API --> CTRL[Plan de contrôle : projets, profils, sessions, Kanban, autorisations]
    CTRL --> EXEC[Plan d'exécution : agent loop, contexte, prompts, outils]
    CTRL --> CORE[Infrastructure : registre, cycle de vie, annulation]
    EXEC --> CORE
    EXEC --> PROVIDER[Adaptateurs providers]
    EXEC --> WORKER[Workers et extensions isolés selon besoin]
    PROVIDER --> LLM[Inférence locale ou distante]
```

Ce diagramme représente les responsabilités et interactions possibles, pas un graphe définitif des dépendances de compilation. Le noyau ne doit pas devenir un relais obligatoire pour chaque échange.

## Frontières et invariants proposés

| Bloc | Responsabilité | À exclure |
|---|---|---|
| Infrastructure | Cycle de vie, registre, coordination technique | Règles métier Kanban, prompts spécifiques |
| Contrôle | Décider quoi exécuter, avec quel profil et quelles autorisations | Détails du transport fournisseur |
| Exécution | Agent loop, contexte, appels LLM et outils | Décisions de publication ou élargissement de périmètre |
| Adaptateurs | Traduire les contrats vers les systèmes externes | Politique métier globale |
| Clients | Présentation et interaction | Logique métier indispensable au runtime |

Les contrats appartiennent à la responsabilité qui les définit. Les implémentations externes dépendent de ces contrats, non l'inverse. Éviter les cycles de dépendances, l'état global mutable et les accès directs aux données privées d'un autre bloc. Les services de configuration, persistance, sécurité et observabilité restent transversaux mais à accès explicite ; ils ne constituent pas un bus global de contournement.

## Communication

- Appels directs typés pour les opérations déterministes dans un même runtime.
- Événements pour les notifications, le streaming et les transitions naturellement asynchrones ; pas d'architecture événementielle généralisée.
- Machines à états explicites pour les workflows critiques ; définir les transitions légales et les effets persistants avant implémentation.
- IPC pour les frontières de processus justifiées. JSON/JSON-RPC sont des candidats lisibles, non des choix imposés. Sérialiser uniquement les données nécessaires ; éviter les copies répétées de contextes volumineux.
- FFI/ABI C envisageable si un besoin réel de chargement natif ou de performance le justifie. ABI Rust native non stable ; ABI C ne garantit ni sûreté mémoire ni compatibilité sémantique. Aucun chargement dynamique universel requis.

## Langages et processus

Rust est le candidat privilégié pour les blocs critiques lorsque ses garanties réduisent effectivement la charge de validation. C#, Python ou autre peuvent être plus adaptés à certaines responsabilités. Regrouper les blocs fortement interdépendants pour réduire les frontières interlangages, sans faire du langage le seul critère de regroupement.

La frontière de processus se décide séparément : isolation, sécurité, redémarrage indépendant, runtime externe ou coût de communication. Un processus séparé limite la propagation directe d'une corruption mémoire, mais ne protège pas de l'épuisement global des ressources et n'est pas une sandbox à lui seul.

Windows natif doit être pris en compte dès les premiers contrats de processus, chemins, annulation, terminaux, permissions, transports et distribution. Le format d'installation et les mécanismes de sandbox restent ouverts. Strata conserve la responsabilité de l'inférence ; le harness expose sa propre consommation et les données fournisseur disponibles sans dupliquer sa gestion mémoire.

## Risques à traiter

| Risque | Garde-fou proposé |
|---|---|
| Noyau omniprésent | Périmètre minimal ; pas de logique métier ni de transit obligatoire |
| Couplage global | Interfaces explicites, propriété des états et contrôles de dépendances |
| Contrats trop rigides | Versionnement, compatibilité et évolution contrôlée |
| Abstractions prématurées | Justification par besoin réel ; pas de plugin systématique |
| Crash du processus principal | Persistance et reprise définies ; tests de défaillance |
| IPC trop granulaire | Contrats métier cohérents, mesures et budgets de transport |
| Complexité multilangage | Justifier chaque runtime et son coût de maintenance |
| Dérive architecturale | Décisions structurantes séparées des missions d'implémentation |

## Non décidé

Framework, structure de crates, stockage, formats persistants, transport, protocole public, nombre de processus, répartition des langages, stratégie de mise à jour, GUI, mécanisme d'extension. Aucun prototype ni audit runtime n'a validé cette architecture.
