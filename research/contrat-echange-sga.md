# Interopérabilité : un contrat commun, pas un système unique

**Note de décision du 31 octobre 2026 — version publique adaptée le 17 décembre 2026.**

Source : note interne SGA « Interopérabilité et contrat commun ». Les principes sont actés dans le cadrage SGA ; la spécification proposée n'est pas validée par intégration. Ce document n'est ni une norme publiée ni une preuve de fédération opérationnelle.

## Décision centrale

Les projets restent distincts et autonomes. Chacun conserve ses règles métier, ses données, son stockage et son cycle de vie. Aucun backend, transport, bibliothèque ou base commune n'est imposé. Les services mutualisés sont facultatifs, et ne doivent pas devenir un passage obligé.

**Autonomie des projets, interopérabilité par contrat, mutualisation facultative.**

## Frontière commune

À partager : conventions d'identification, enveloppe de message, versionnement, provenance, références et erreurs d'import. À préserver localement : modèles internes, workflows, statuts métier, permissions, règles pédagogiques et critères de validation.

Une preuve documentaire et une preuve de maîtrise pédagogique ne sont pas de même nature.

## Proposition technique : sga.exchange 0.1.0

Enveloppe envisagée :

| Champ | Rôle |
|---|---|
| contract | Identifiant du contrat |
| version | Version |
| message_id | Identifiant stable à la retransmission |
| message_type | Nature de l'échange, qualifiée par domaine |
| producer | Identifiant du projet émetteur |
| created_at | Horodatage ISO 8601 avec fuseau |
| payload | Données propres au type de message |

Une référence composite `system`, `kind`, `id` identifie une ressource sans registre central. Des vocabulaires spécialisés peuvent être ajoutés par besoin.

## Vocabulaire documentaire proposé

- Source : origine de l'information.
- Document : ressource logique.
- Snapshot : version conservée, vérifiable par empreinte SHA-256.
- Claim : affirmation, éventuellement non vérifiée.
- Evidence : passage localisable qui soutient, nuance ou contredit une affirmation.

## Garanties à éprouver

Validation des versions et formats, idempotence des réimports (couple producteur/message), erreur explicite en cas de collision ou empreinte incorrecte, préservation des références et contradictions, pas de fusion automatique ni d'écriture chez l'émetteur lors d'un import. Les droits d'accès et la confidentialité restent du ressort des systèmes concernés. Transport libre.

## Premier pilote proposé, non exécuté

Échanger un document de veille vers un outil d'apprentissage via des fichiers, sans service intermédiaire obligatoire. Vérifier la provenance, la version, l'empreinte, l'absence de doublon lors du réimport, le rejet d'un contenu incorrect et l'indépendance de la progression pédagogique.

## Limites et suite

Le nom, les champs et vocabulaires restent à entériner. Les adaptateurs, tests d'intégration et déploiements ne sont pas attestés. Un test bilatéral ne démontrerait pas une compatibilité universelle. Comparer les standards existants avant toute prétention à la normalisation.

Voir aussi [protocole d'expérimentation](../DEMONSTRATION.md).

## Exemple d'échange fictif et architecture

```mermaid
flowchart LR
  V[Outil de veille autonome] --> X[Enveloppe versionnée]
  X --> I[Validation import]
  I --> K[Corpus local]
  K --> E[Parcours pédagogique autonome]
```

Un outil de veille transmet une ressource documentaire fictive à un outil d'apprentissage. Le destinataire conserve les références originales et vérifie les champs, la version et l'empreinte avant import. Il décide ensuite de son usage pédagogique selon ses propres règles. La ressource reçue ne devient pas automatiquement une connaissance validée ni une compétence acquise.

## Validation et évolution

Tester successivement un import valide, un réimport identique, une collision d'identifiant et une empreinte erronée. Un projet peut refuser un type ou une version qu'il ne comprend pas. Évaluer ensuite les besoins de consentement, retrait, contrôle d'accès et évolution du vocabulaire selon les usages réels. Le contrat ne définit pas de stockage partagé, de transport obligatoire ni de politique d'autorisation universelle.

Ce schéma est dérivé de la proposition du 31 octobre ; les échanges réels et l'adéquation aux standards existants restent à démontrer.
