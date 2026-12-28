# DSHermes — Décisions, alternatives et références

28 décembre 2026 · Registre préparatoire, sans autorisation de lancement.

## État des orientations

| Sujet | État |
|---|---|
| Projet conditionné à DIAG | Retenu |
| Modularité, API, observabilité, configuration dès la conception | Retenu |
| Séparation projet/profil/conversation | Retenu comme vision |
| Développement propre plutôt que reprise intégrale | Préférence actuelle, pas décision de lancement |
| Rust pour les blocs à bénéfice réel | Orientation, répartition non définie |
| IPC pour les frontières externes justifiées | Retenu comme mécanisme possible |
| FFI / ABI C | Alternative non éliminée, non requise |
| Architecture concentrique / micro-noyau | Modèles explorés, synthèse à arbitrer |
| GUI indépendante | Orientation ; framework reporté |
| Cordis-RS, DSH-RS, Loop | Références, aucune adoption |

## Alternatives examinées

| Alternative | Apport | Réserve principale |
|---|---|---|
| Adapter Hermes | Fonctionnalités déjà opérationnelles | Pérennité des modifications et stabilité comportementale à établir par DIAG |
| Cordis-RS | Services, scopes, cycle de vie, configuration | Infrastructure métier et extensibilité externe à compléter |
| DSH-RS | Piste de plugins natifs via ABI C | Maturité, compatibilité, Windows et contrats à vérifier |
| Loop-Harness | Runtime Rust, séparation des crates et clients | Support Windows natif non établi ; coût de compréhension et de reprise |
| Développement propre | Maîtrise des responsabilités et des contrats | Charge de conception, implémentation et validation initiales |

Le classement chiffré exploratoire de la discussion n'est pas reconduit : ses notes n'étaient pas mesurées et la charge humaine de supervision était insuffisamment représentée. La préférence pour un développement propre repose sur le risque de portage, de reprise et de dérive architecturale, non sur une estimation démontrée de durée.

## Références de travail

- Hermes — https://github.com/NousResearch/hermes-agent : référence fonctionnelle, non modèle d'implémentation à reproduire.
- Codex — https://github.com/openai/codex : organisation des projets, instructions, sessions et séparation moteur/clients.
- DeepSeek Harness — https://github.com/deepseek-ai/deepseek-harness : services, modularité et cycle de vie.
- Cordis-RS — https://github.com/dshbox/cordis-rs : infrastructure de services ; documentation v3 précédemment examinée.
- DSH-RS — https://docs.rs/crate/dsh-rs/latest ; https://docs.rs/dsh-plugin-contract/latest/dsh_plugin_contract/ : chargement natif et contrats de plugins à étudier.
- Loop — https://github.com/soketlabs/loop ; https://soket.ai/reports/loop-technical-report.pdf : organisation du runtime et mesures publiées par ses développeurs.

Ces liens proviennent de l'exploration précédente ; ils n'ont pas été revérifiés pour ce dossier. Aucun audit de code, test de compilation ou validation runtime ne justifie une adoption. Les licences, dépendances et conditions des providers devront être vérifiées sur les versions effectivement retenues.

## Condition de lancement

DIAG doit d'abord cartographier et vérifier le prompt Hermes, comparer les variantes rédactionnelles et architecturales sur des tâches réelles, puis apprécier la stabilité et la pérennité des modifications. L'absence d'incident pendant un essai ne constitue pas une preuve de correction définitive.

Si Hermes reste satisfaisant et maintenable, DSHermes demeure une étude. Si l'adaptation devient insuffisante ou trop coûteuse, l'utilisateur arbitre explicitement le lancement, la réorientation de la roadmap et la charge soutenable. Aucun développement parallèle n'est présumé.

En cas de lancement, établir les trois référentiels (fonctionnel, architecture, validation), puis arbitrer un périmètre initial limité et des preuves de faisabilité ciblées. Ne pas engager une roadmap détaillée ni sélectionner des technologies simplement pour compléter le dossier.
