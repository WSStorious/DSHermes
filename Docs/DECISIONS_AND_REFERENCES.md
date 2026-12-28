# DSHermes — Décisions, alternatives et références

Registre préparatoire. Voir la [roadmap](ROADMAP.md) pour les décisions de jalon.

## État des orientations

| Sujet | État |
|---|---|
| Création de DSHermes | Décidée après DIAG ; G0 validé |
| Modularité, API, observabilité, configuration, interopérabilité et extensibilité | [Six principes validés](VISION.md) |
| Séparation projet/profil/conversation | Retenu comme vision |
| Développement propre plutôt que reprise intégrale | Préférence, pas un choix d’architecture définitif |
| Rust en priorité, particulièrement pour le cœur | Préférence forte, répartition non définie |
| IPC pour les frontières externes justifiées | Retenu comme mécanisme possible |
| FFI / ABI C | Alternative non éliminée, non requise |
| Architecture concentrique / micro-noyau | Modèles explorés, synthèse à arbitrer |
| GUI indépendante | Orientation ; framework reporté |
| Cordis-RS, DSH-RS, Loop | Références, aucune adoption |

## Alternatives examinées

| Alternative | Apport | Réserve principale |
|---|---|---|
| Adapter Hermes | Fonctionnalités déjà opérationnelles | DIAG a conclu que Hermes en l’état ne répond pas aux besoins |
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

## Portée de la décision

La décision de créer DSHermes ne vaut ni adoption d’une architecture ni autorisation de développer. Les [contraintes externes](G1/EXTERNAL_CONSTRAINTS.md) distinguent les orientations retenues des vérifications techniques à mener.
