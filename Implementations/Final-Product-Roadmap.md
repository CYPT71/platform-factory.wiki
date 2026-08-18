# v6 — Graal : Platform Factory

> **Audit commencé le 11 août 2026 : 59/675 prouvées, 616 ouvertes.** Cette
> roadmap historique contenait 665 cases toutes vierges alors que plusieurs verticales v6 existent déjà.
> Une case n'est cochée ci-dessous qu'avec un chemin produit et des tests dans
> le dépôt; les formulations plus ambitieuses que l'implémentation restent
> ouvertes. Premier passage : invariants, fondation CLI et détection plugin.
>
> **Passage du 12 août 2026 (Priorité 0) : 68/675 prouvées (+9), 2 corrections
> livrées.** Audit ciblé sur les 8 items "Fermer v4" : preuve directe
> (fichier:ligne, tests réels) pour chacun, cf. notes en ligne ci-dessous.
> Deux gaps confirmés ont été corrigés (fallback QEMU implicite; PID de
> superviseur non lié à une instance de processus précise via pidfd) ; trois
> gaps restent ouverts et documentés (heartbeat de l'agent invité; volume
> virtio-blk unique; relai stdin absent).
>
> **Même jour, passage suivant (Priorité 1) : 73/675 prouvées (+5), 602
> ouvertes.** 5 des 7 items "Façade Platform Factory" étaient déjà réels et
> testés (binaire, alias `pf`, `pf init` projets modernes, `pf build`,
> `pf publish`) mais non cochés ; preuve directe pour chacun ci-dessous. Les
> 2 items restants (`platform-factory.yaml`/`.lock` "stabilisés") touchent le
> chantier actif d'un collaborateur (`internal/project/config.go`,
> `internal/app/projectinit`) et ont été laissés ouverts, documentés,
> **sans aucune modification de code dans cette zone**.
>
> **Même jour, passage suivant (Priorité 2) : 75/675 prouvées (+2), 600
> ouvertes.** Contrairement aux deux passages précédents, ce palier n'était
> **pas** une simple correction de cases obsolètes : seuls 2 des 5 items
> l'étaient (détection de formats de disque; absence de conversion
> automatique). Les 3 autres (lecture de systèmes de fichiers, inventaire
> OS/services/utilisateurs/ports, rapport de compatibilité) sont
> réellement non entamés — voir notes ci-dessous. Volontairement non
> implémentés dans cette passe : ce sont des parseurs de systèmes de
> fichiers destinés à des images disque non fiables, un chantier
> pluri-session qui mérite sa propre revue, pas une improvisation en fin de
> session.
>
> **Passage contrats produit du 12 août 2026 : P1 fermé et rapport P2
> réconcilié.** `pf.yaml` possède déjà validation stricte, version et migrations.
> `pf.lock` possède désormais son propre schéma public v1, un lecteur borné et
> strict, le refus des versions futures/pins invalides et une validation dans
> le chemin normal `project.Discover`. La politique est publiée dans
> `docs/api-compatibility.md`. Le rapport legacy P2, déjà accessible par
> `microvm inspect-legacy-disk` et testé, est reconnu comme livré sans prétendre
> que l'inventaire filesystem encore absent serait terminé.
>
> **Même jour, passage suivant (v6.2 "Rapport d'analyse") : 80/675 prouvées
> (+5), 595 ouvertes.** Implémentation réelle, nouvelle, de la sous-section
> "Rapport d'analyse" - la seule partie de v6.2 qui ne dépendait pas des
> lecteurs de systèmes de fichiers non entamés : `internal/vmdisk/discovery.go`
> (`BuildDiscoveryReport`, `DiscoveryReport.RenderText`) et la nouvelle
> commande `platform-factory microvm inspect-legacy-disk`, testés (positif,
> négatif, échec fermé sur format non reconnu, ambiguïté de disque de boot
> traitée comme un élément à revoir plutôt qu'un échec). Chaque champ
> d'inventaire que ce passage ne peut pas remplir honnêtement (applications,
> services, données, dépendances, risques) reste présent mais explicitement
> vide plutôt que coché ou fabriqué - seuls les 5 items réellement satisfaits
> sont cochés ci-dessous.
>
> **Même jour, passage suivant (Priorité 4) : 86/675 prouvées (+6), 589
> ouvertes.** Contrairement à Priorité 0/1, ce palier n'était pas
> majoritairement des cases obsolètes : sur les 6 items de synthèse, aucun
> n'est entièrement fait aujourd'hui, chacun documenté avec sa part réelle
> et son écart précis (voir Priorité 4 et v6.7/v6.8/v6.9 ci-dessous). Les 6
> cases effectivement corrigées sont granulaires (v6.7 : `create`/`start`/
> `state`/`kill`/`delete` déjà réels via le cycle E2E Podman, et `wait`,
> testé mais non coché). Rien d'implémenté dans cette passe - Priorité 3
> (bloquée par les mêmes lecteurs de systèmes de fichiers non entamés que
> Priorité 2) et Priorité 5, ainsi que le reste de v6.3/v6.5/v6.6/v6.10 à
> v6.14, n'ont pas été audités.
>
> **Même jour, passage suivant (reste de v6.7) : 101/675 prouvées (+15).**
> Le reste de "Conteneur standard" et "MicroVM secure-oci" corrigé avec
> preuve (installateur `install-podman-runtime.sh`, cycle E2E réel pour
> `podman ps`/`inspect`, superviseur unique, pas de conteneur proxy). Une
> vraie implémentation, minimale : `--volume`/`-v` et `--env`/`-e` sur
> `platform-factory run`/`launch --isolation=container`, testés. "Logs
> persistants" corrigé (déjà couvert par conmon, prouvé par
> `tests/microvm/test-podman-kvm.sh`) sans réimplémenter ce que conmon
> possède déjà — nouvel invariant : le code doit rester simple.
>
> **Même jour, passage suivant (v6.9 manifestes) : 107/675 prouvées (+6).**
> `serviceManifest` + `combinedManifest` (List Kubernetes standard) ajoutent
> un `Service` réel à côté du `Deployment`, testé. `Deployment`/`Job` déjà
> réels mais non cochés, corrigés. Digest-only, politiques de sécurité et
> déterminisme des manifestes confirmés et cochés.
>
> **Même jour, passage suivant : 108/675 prouvées (+1).** `readinessProbe`/
> `livenessProbe` en `tcpSocket` sur le `Deployment`, testé.
>
> **Même jour, passage suivant : 109/675 prouvées (+1).** `--cpu-request`/
> `--memory-request` sur `Deployment` et `Job`, testé.
>
> **Même jour, passage suivant : 110/675 prouvées (+1).** `--trace-id` livré
> comme variable d'environnement `PLATFORM_FACTORY_TRACE_ID`, cohérent avec
> le reste du projet, testé.
>
> **Même jour, passage suivant : 115/675 prouvées (+5).** `--policy`/
> `--evidence` sur `pf deploy` (`evaluateDeploymentPolicy`, réutilise le
> mécanisme déjà testé de `pf publish` plutôt que d'en inventer un second) ;
> rollout/rollback déjà réels mais non cochés, corrigés. En cours de route :
> `decodeStrictJSON` migré vers le nouveau paquet canonique
> `internal/strictjson` apparu de façon concurrente dans le dépôt pendant
> cette session — une seule façon de décoder du JSON strict, pas deux.
>
> **Même jour, passage suivant (v6.8 Docker) : 117/675 prouvées (+2).**
> `install-docker-runtime.sh` + `test-docker-kvm.sh` (miroir Podman) écrits
> et testés là où c'était possible sans `/dev/kvm` réel (fusion JSON
> sûre, échec fermé). Les items nécessitant un vrai daemon/KVM restent
> ouverts, honnêtement — voir notes v6.8 ci-dessous.
>
> **Même jour, passage suivant (v6.11 heartbeat) : 135/675 prouvées (+18).**
> Vraie implémentation : `guesttransport.RunHeartbeat` sonde `OpState`
> périodiquement et ne signale un changement d'état qu'au franchissement
> d'un seuil de sondes consécutives manquées (jamais sur une seule sonde -
> observé ≠ confirmé), câblée dans `internal/ociruntime/supervisor_linux.go`
> comme goroutine d'observabilité pure (log structuré seulement, aucune
> action automatique sur le guest). Testée avec `-race`, 10 exécutions
> consécutives, sur Linux réel non émulé. Le reste de v6.11 était déjà
> réel mais non coché - corrigé avec preuve précise, y compris les nuances
> sur ce qui est un chemin de production réel (signaux) vs. une capacité de
> protocole testée mais pas encore branchée (Exec, Shutdown).
>
> **Même jour, passage suivant (Priorité 5) : 136/675 prouvées (+1).** Palier
> jamais audité jusqu'ici, et contrairement à sa formulation "non entamé" à
> 5 lignes vierges, ~6300 lignes de code réel et testé existent déjà :
> `internal/control` (control plane transport-agnostic : baux, workers,
> reap idempotent), `cmd/platform-factory-control-plane`/`-worker` (service
> HTTP mTLS + client), `internal/quota` (quotas/équité par tenant),
> `internal/cache/replicate.go` (réplication de blob vérifiée). Seule la
> persistance (`internal/control/persistence.go`, snapshot atomique,
> rejouée au redémarrage) est *entièrement* faite et cochée ici. Les 4
> autres items restent chacun réellement partiels avec un écart précis
> documenté ci-dessous (pas de HA/consensus; l'exécuteur de bail est un
> simulateur documenté comme tel, pas `internal/pipeline`; la réplication
> CAS est un primitif testé mais jamais appelé en dehors des tests). Rien
> réimplémenté par prudence : chacun des 4 écarts restants exige une vraie
> décision d'architecture (format du payload d'un bail, topologie de
> réplication CAS hub vs. pair-à-pair, mécanisme de consensus pour HA) et
> mérite sa propre passe, pas une improvisation.
>
> **Même jour, nouvelle section (Marketplace de plugins) : 144/683 prouvées
> (+8 cases, +8 au dénominateur).** Demande explicite hors roadmap initiale :
> un marketplace de plugins inspiré du système de modules Go - Git + tags
> SemVer + manifeste `plugin.yaml` + index local + recherche fuzzy + TUI
> bubbletea, jamais un registry hébergé façon npm (MVP volontairement borné,
> conforme à la consigne explicite). Nouveau paquet `internal/marketplace`
> (manifeste, index, sync Git incrémental, recherche, gestionnaire
> d'installation atomique et vérifiée), `cmd/platform-factory/marketplace.go`
> (CLI), `cmd/tui/marketplacetui` (TUI). Tout testé pour de vrai contre de
> vrais dépôts Git locaux, y compris un cycle CLI complet
> sync→search→install→update→remove qui a trouvé un vrai bug (ordre des
> flags vs argument positionnel dans `flag.Parse`, corrigé). Voir la section
> détaillée sous "Création de plugins native multi-langage" ci-dessous.
>
> **Même jour, extension (Catalogue public de découverte) : 156/689
> prouvées (+6 cases, +6 au dénominateur).** Demande explicite : ajouter
> un catalogue JSON public pour la découverte automatique de dépôts, sans
> jamais lui accorder de confiance - séparation stricte `catalog =
> UNTRUSTED DISCOVERY` / `trust store = TRUST` implémentée dans
> `internal/marketplace/{catalog,catalog_security,catalog_client,
> publish}.go` : schéma strict (une entrée ne peut structurellement pas
> porter `verified`/`official`), protection SSRF (HTTPS, résolution DNS
> réelle contre loopback/privé/link-local/metadata, redirections
> bornées et revalidées), `pf marketplace publish` (détection d'origin,
> validation locale manifeste+tag avant tout réseau, GET-modification-PUT
> avec ETag/If-Match optimiste), `pf marketplace sync --catalog-url`
> fusionnant en mémoire avec `marketplace-sources.json` sans jamais
> l'écrire. Vérifié avec le vrai binaire `pf` contre un vrai serveur
> HTTP local : publish idempotent, sync combinant source explicite et
> catalogue dans le même appel, entrée catalogue non clonable qui échoue
> proprement sans bloquer le reste.
>
> **Passage suivant (v6.4 "pf build") : 215/689 prouvées (+59).** Palier
> jamais audité cette session, 82 cases sur 101 encore vierges bien que
> le dépôt contienne des paquets bien testés (`internal/oci`,
> `internal/scheduler`, `internal/cache`, `internal/executor`,
> `internal/sbom`, `internal/attestation`, `internal/signing`,
> `internal/rootfs`, `internal/runtime`) couvrant une bonne partie de ce
> que la section décrit. Audit en trois passes parallèles (une par groupe
> de sous-sections) avec preuve directe fichier:ligne et nom de test pour
> chaque case, +59 cases cochées au total : "Construction OCI standard"
> (16/18, le palier le plus solide), "Pipeline et caches" (13/13, section
> entièrement réelle), "Sécurité du build" (9/9 restantes, sandbox par
> stage complet), "Construction MicroVM" (8/12), "Preuves natives"
> (10/12), "Validation préalable" (3/12, le plus faible : DAG/politiques/
> budgets/signatures existent ailleurs mais `pf build` lui-même ne les
> appelle jamais). Deux sous-sections restent à 0 : "Construction depuis
> un disque legacy" (le dépôt l'admet lui-même : "No conversion to OCI...
> `legacy_disks` is inert", même blocage que Priorité 2/3 déjà documenté)
> et "Sorties" (`dist/`/`reports/` : le dépôt l'admet aussi dans un
> commentaire de code annonçant "Meine-Graal v6.4 'Sorties' will land" —
> toutes les preuves existent réellement mais vont sur stdout, jamais sur
> ces chemins). Chaque case restée ouverte porte une note précise sur
> l'écart réel (primitif existant mais non branché à `pf build`, vs.
> absence complète) plutôt qu'un silence.
>
> **Passage suivant (v6.4 sorties, code réel) : `pf build` accepte
> désormais `--dist DIR`/`--reports DIR` (`cmd/platform-factory/main.go`,
> `runBuild`/`runReproducibleBuild`/`emitRebuildResult`) : layout OCI sous
> `dist/oci-layout` (sauf `--output`/`-o` explicite, prioritaire), SBOM
> native sous `dist/sbom.json` (`writeSBOMToDist`, réutilise
> `internal/sbom.Generate` sur l'entrypoint résolu + `--extra-file`),
> rapport de build sous `reports/build.json` et, avec `--rebuild`, rapport
> de reproductibilité sous `reports/reproducibility.json`. Testé pour de
> vrai : `TestRunBuildWritesDistAndReports`,
> `TestRunBuildDistRespectsExplicitOutput`,
> `TestRunBuildRebuildWritesReproducibilityReport`,
> `TestRunBuildRebuildWritesDistSBOMAlongsideReproducibilityReport` — plus
> vérification manuelle contre le vrai binaire `pf` sur un ELF réel
> (digests identiques, SBOM correcte). `dist/boot-bundle/`,
> `dist/provenance.json`, `dist/attestations/`, `dist/signatures/`,
> `reports/policy.json` et le résumé unifié restent ouverts, honnêtement :
> chacun exige une vraie décision (forme du prédicat de provenance hors
> pipeline, mécanisme de clé de signature, câblage de `internal/policy`
> dans `pf build`) plutôt qu'une donnée fabriquée. `go test ./...
> -race -count=1` sur tout le dépôt : aucune régression.
>
> **Passage suivant (v6.5 "pf publish") : audit complet.** Le contrat
> utilisateur documenté (`pf publish <target>`, `--target`, `--push-only`,
> `--deploy-only`, `--wait`) n'a jamais été construit tel quel — zéro
> occurrence de ces noms de flag dans le code. Ce qui existe est
> équivalent en substance mais différent en syntaxe : deux commandes de
> premier niveau indépendantes, `runPublish` (artefact seulement : push +
> SBOM/signature/provenance/politique + tag,
> `cmd/platform-factory/lifecycle.go:135`) et `runDeploy` (Kubernetes
> seulement, digest imposé, `lifecycle.go:508`), routées séparément
> (`main.go:125-133`). 3 cases corrigées avec preuve directe : séparation
> conceptuelle publication/déploiement (réelle, deux fonctions
> indépendantes testées séparément), déploiement uniquement par digest
> immutable (`validDigestReference`, testé), tag jamais déplacé après un
> refus de politique (ordre de contrôle structurel + test qui échoue si
> `tagOCI`/`kubectl` est invoqué malgré un refus). Restent ouvertes,
> honnêtement : `--push-only`/`--deploy-only` (aucun flag de ce nom
> n'existe, même si le comportement de fait s'en approche par la
> séparation des commandes), le refus `--deploy-only` sans digest distant
> vérifié (le format est validé, jamais l'existence réseau du digest), et
> le plan complet en `--dry-run` (`pf deploy --dry-run` est complet, `pf
> publish --dry-run` n'affiche ni la décision de politique ni l'aperçu du
> déplacement de tag). Roadmap vérifiée par comptage direct sur le fichier
> live : **227/689 prouvées, 462 ouvertes.**

## Vision

Platform Factory fournit une interface unifiée permettant de transformer une source applicative, une image OCI ou une machine virtuelle historique en charge de travail sécurisée, reproductible et déployable.

L’expérience principale repose sur trois commandes :

```bash
pf init <source>
pf build
pf publish <target>
```

Le nom officiel du produit est :

```text
Platform Factory
```

Le nom du binaire installé est :

```text
platform-factory
```

L’alias CLI recommandé est :

```text
pf
```

---

# Principes non négociables

* [x] Conserver la génération OCI indépendante de Docker, Podman et BuildKit — builder natif `internal/oci`, interopérabilité testée seulement après construction.
* [x] Ne pas utiliser de moteur de build tiers dans le chemin principal — pipeline et assemblage Go natifs.
* [x] Ne pas utiliser de moteur de virtualisation tiers dans le chemin MicroVM natif — backends KVM/HVF natifs; QEMU reste un chemin legacy explicite.
* [x] Ne pas déléguer silencieusement une capacité critique à une commande externe — capabilities externes déclarées et vérifiées; commandes runtime explicites.
* [x] Valider toutes les entrées non fiables — validateurs, limites, fuzzing et tests négatifs aux frontières OCI/plugin/config.
* [x] Produire des résultats reproductibles et adressés par contenu — digests canoniques et CI de reproductibilité.
* [x] Relier chaque preuve au digest exact de l’artefact et au SHA du code testé — provenance/release evidence et `verify-release`.
* [x] Conserver une seule source de vérité pour le cycle de vie des workloads — journal d'opérations et superviseur natif partagés par les façades.
* [x] Expliquer les décisions automatiques avant toute mutation — plans/dry-run et confirmation `--yes`.
* [x] Refuser explicitement les fonctionnalités dont la sémantique n’est pas prise en charge — allowlists exactes, capabilities et erreurs fail-closed.
* [x] Préserver les modes conteneur, MicroVM OCI et MicroVM sans OCI — routage explicite `run`/`launch`/`microvm`.
* [x] Ne jamais modifier une image disque source par défaut — inspection/boot legacy en lecture seule, tests d'immuabilité.

---

# Architecture cible

```text
Source
  │
  ├── dépôt local ou Git
  ├── projet applicatif
  ├── archive
  ├── image ou layout OCI
  └── disque de VM
          │
          ▼
       pf init
          │
          ▼
Analyse, inventaire et plan de transformation
          │
          ▼
       pf build
          │
          ▼
OCI / boot bundle / MicroVM
SBOM / provenance / signature
          │
          ▼
      pf publish
          │
   ┌────────────────┼─────────┬─────────┐
   ▼                ▼         ▼         ▼
Registry           Podman   Docker   Kubernetes
                     │        │         │
                     └──── MicroVM ─────┘
```

---

# v6.0 — Fondation de la CLI

## Identité et distribution

* [x] Créer le binaire `platform-factory` — `cmd/platform-factory`.
* [x] Fournir l’alias officiel `pf` — installateur: symlink POSIX/copie Windows, testé.
* [x] Ajouter `pf version` — dispatch et tests CLI.
* [x] Ajouter `pf help` — aide racine et commandes.
* [x] Ajouter la complétion Bash — `pf completion bash`.
* [x] Ajouter la complétion Zsh — `pf completion zsh`.
* [x] Ajouter la complétion Fish — `pf completion fish`.
* [x] Ajouter la complétion PowerShell — `pf completion powershell`.
* [x] Fournir des paquets Linux — archive native relocatable `platform-factory-VERSION-linux-amd64.tar.gz`, manifeste v1 par fichier, checksum externe, alias `pf`, commandes et huit plugins; produite/vérifiée ici, puis construite, extraite et exécutée sur `ubuntu-24.04` par le job release natif.
* [x] Fournir un paquet macOS — archive arm64 native avec CLI CGO/HVF, même contrat de manifeste/checksum; produite, extraite et réellement exécutée ici (`pf version`, huit plugins chargés), plus gate `macos-15` à chaque release.
* [x] Fournir un paquet Windows — ZIP amd64 avec `pf.exe`, activation PowerShell/CMD, commandes et huit plugins; produit/vérifié ici par cross-build, et obligatoirement extrait puis exécuté sur `windows-2025` avant attachement à la release.
* [x] Documenter la politique de compatibilité CLI — guide CLI et politique de compatibilité API.
* [x] Stabiliser les codes de sortie — 0 succès, 1 échec opérationnel, 2 usage/validation; tests de dispatch et conformance backend.
* [ ] Stabiliser le format de sortie machine — progression : enveloppe `platform-factory.dev/cli-output/v1` présente et testée sur `detect`, `verify/inspect` (layout et archives), `build`/dry-run/événements, `status`, `doctor`, `diff`, `pipeline plan/run`, `registry inspect`, `project`, `publish`, `verify-release`, `evidence` et `microvm probe`; les documents OCI, SPDX, provenance, journal pipeline et Kubernetes conservent leurs schémas standards propres. Ne reste ouverte que la couverture exhaustive des surfaces plugin/marketplace et de tous les artefacts persistés deploy avant de revendiquer une stabilité globale.
* [x] Propager un identifiant de trace sur toute opération — contexte commande, plugins, build/publish/deploy et preuves machine.

## Commandes principales

* [x] Implémenter `pf init` — expérience dépôt vide et CI Docker/Podman.
* [x] Implémenter `pf build` — projet `pf.yaml` relié au builder OCI natif.
* [x] Implémenter `pf publish` — Registry natif, evidence gate et journal.
* [x] Ajouter `--yes` — init et mutations live.
* [x] Ajouter `--dry-run` — init/build/publish/deploy/rollback, non-mutation testée.
* [x] Ajouter `--json` — sorties machine des commandes qui exposent un contrat structuré.
* [x] Ajouter `--quiet` — flag global `--quiet`/`-q` accepté avant ou après la commande, supprime uniquement la sortie de succès et conserve codes/erreurs ; testé sur `version` aux deux positions.
* [x] Ajouter `--verbose` — flag global `--verbose`/`-v`, émet commande et trace ID sans recopier les arguments potentiellement sensibles ; incompatible explicitement avec quiet et testé.
* [x] Ajouter `--trace-id` — mécanisme choisi : variable d'environnement `PLATFORM_FACTORY_TRACE_ID` (`commandContext`, `cmd/platform-factory/main.go`), cohérent avec les autres overrides déjà existants du projet (`PLATFORM_FACTORY_OPERATION_JOURNAL_DIR`, etc.) plutôt qu'un nouveau mécanisme de flag global. Testé (`TestCommandContextHonorsExternalTraceIDEnvVar`).
* [x] Ajouter `--config` — découverte et sélection explicite de configuration projet.
* [x] Ajouter `--profile` — build/détection et configuration projet.
* [x] Garantir un comportement homogène entre les commandes — audité le 13 août 2026 en rejouant les trois parcours empty-workspace de `demo/validate-personas.sh` à la main : `pf build`/`status`/`publish`/`deploy --help` (bruts, alphabétiques, sans exemples) alignés sur le niveau déjà atteint par `pf plugin`/`pf pipeline` via un en-tête `printXUsage` partagé (`containsHelpFlag`, `cmd/platform-factory/main.go`); `pf microvm --help` ne renvoyait plus l'usage global au lieu du sien (`TestRunMicroVMHelpShowsMicroVMUsageNotGlobalUsage`); `pf init` affichait deux fois le même échec (panneau + doublon stderr), corrigé (`resolvedEcosystem.explained`). Voir patch.md "CLI quality pass" pour le détail complet.

## Réutilisation du moteur existant

* [x] Utiliser les bibliothèques internes existantes sans recopier leur logique dans la CLI — composition dans `cmd`, logique dans `internal`/`sdk`.
* [x] Relier `pf build` au pipeline et au constructeur OCI existants.
* [x] Relier `pf publish` au Registry natif existant.
* [x] Relier les preuves au moteur natif de SBOM, provenance et signature.
* [x] Relier les workloads MicroVM au même superviseur que les façades OCI.
* [x] Ne pas créer une seconde base d’état propre à Platform Factory — stores/journaux natifs partagés.

---

# v6.1 — `pf init`

## Contrat utilisateur

```bash
pf init <source>
```

La commande initialise un espace Platform Factory à partir d’une source existante ou d’un nouveau projet.

Exemples :

```bash
pf init .
pf init ./application
pf init ./legacy.qcow2
pf init ./server.vmdk
pf init oci://registry.example.com/team/app:1.0
pf init git://example.com/team/application.git
```

## Initialisation du projet

* [x] Détecter la racine du projet — `projectinit.ResolveRoot` utilise exclusivement le top-level du worktree Git réel (`git rev-parse --show-toplevel`) et vérifie l'inclusion sur chemins physiques, ce qui couvre aussi l'alias macOS `/var`→`/private/var`; hors Git, le chemin explicitement fourni reste la racine sans heuristique ascendante. Sous-répertoire Git, répertoire non-Git et symlink hostile testés.
* [x] Initialiser un dépôt Git lorsqu’aucun dépôt n’existe — `BuildPlan` planifie `ActionGitInit`; `Execute` réserve `.git` exclusivement avant `git init`, et le vrai parcours E2E depuis un dossier vierge vérifie le dépôt créé.
* [x] Refuser d’écraser un dépôt Git existant — un `.git` existant est conservé sans réinitialisation (sentinelle testée); une apparition concurrente après planning échoue et survit au rollback; symlinks/métadonnées de type inattendu sont refusés.
* [x] Générer un `.gitignore` — créé exclusivement avec `.pf/`, `.platform-factory/`, `dist/` et `reports/`; un fichier utilisateur préexistant est conservé octet pour octet, testé.
* [x] Générer `platform-factory.yaml` — `pf init --filename-style long` crée ce nom comme unique source de vérité (style court `pf.yaml` par défaut), dans le même plan atomique, y compris lors d'une migration legacy; découverte normale et démo Python depuis un dossier propre testées.
* [x] Générer `platform-factory.lock` — le style long crée et valide le lock assorti; aucun alias court n'est créé, plusieurs configs ou les deux spellings de lock sont refusés avec erreur actionnable plutôt que choisis implicitement. Tests plan/CLI/découverte/conflits et démo produit verts.
* [x] Générer le répertoire `.pf/` — plan explicite, création exclusive, README de rôle et rollback testés dans le parcours réel.
* [x] Générer le répertoire `policies/` — plan explicite avec politique stricte `default.json` validée par le type natif, sans remplacer un répertoire existant.
* [x] Générer le répertoire `deploy/` — plan explicite et README honnête sur l'état du générateur de manifests.
* [x] Générer le répertoire `dist/` — plan explicite, gitignoré, avec README de destination de build.
* [x] Générer le répertoire `reports/` — plan explicite avec README des rapports réellement produits; symlink hostile refusé avant toute mutation.
* [x] Conserver les fichiers utilisateur existants — créations exclusives, collision apparue après planning refusée et fichier préexistant vérifié byte pour byte dans `TestRunInitCreatesOnlyMinimalProjectFiles`.
* [x] Produire un plan avant toute écriture — `BuildPlan` est déterministe et non mutant ; dry-run vérifie l'arbre avant/après, puis confirmation séparée.
* [x] Rendre toutes les mutations atomiques — fichiers validés en temporaire puis installés par lien exclusif ; répertoires/Git réservés sans écrasement, tests de courses fichier/répertoire.
* [x] Permettre l’annulation sans laisser de projet partiellement initialisé — refus interactif écrit zéro octet ; toute erreur d’Execute déclenche Rollback, y compris restauration de migration et rapport des collisions de restauration.

## Compatibilité avec les configurations existantes

* [x] Découvrir les fichiers `.config_image.yaml` — `project.ConfigNames`, découverte ascendante et tests de chargement/migration.
* [x] Découvrir les fichiers `.config_image.yml` — même catalogue ordonné et parseur strict.
* [x] Découvrir les fichiers `.config_img.yaml` — même catalogue ordonné et parseur strict.
* [x] Découvrir les fichiers `.config_img.yml` — chemin explicitement testé par `config_test.go`.
* [x] Découvrir leurs variantes JSON — `.config_image.json` et `.config_img.json` partagent le décodeur YAML/JSON strict.
* [x] Importer leur contenu vers `platform-factory.yaml` — import réel vers le nom canonique produit actuel `pf.yaml` (alias long toujours lu), retrait de l'ancien fichier et rollback transactionnel testés.
* [x] Conserver une trace de migration — toute migration legacy réussie écrit `.pf/migration.json`, reçu borné/versionné avec date observée, noms de fichiers relatifs uniquement, destination et `normalized:false`; l'action appartient à la même transaction et disparaît au rollback, testé par le vrai `pf init`.
* [x] Refuser les champs inconnus — `yaml.Decoder.KnownFields(true)`, limite 1 MiB et exactement un document pour YAML comme JSON.
* [x] Expliquer toute valeur modifiée ou normalisée — `project migrate` retourne pour chaque réécriture `{field,from,to,reason}`; `pf init` copie les documents legacy octet pour octet et son reçu `.pf/migration.json` porte désormais `normalized:false` plus le seul changement réel (`filename`, ancien→`pf.yaml`, raison explicite). Tests d'idempotence, préservation des commentaires/champs et reçu CLI réel.
* [x] Maintenir la compatibilité ascendante des schémas — `pf.yaml`/`pf.lock` v1 rejettent versions futures, champs inconnus et documents multiples; migrations versionnées automatisées, politique additive/major publiée, schémas JSON Schema 2020-12 fermés publiés et tests de parité propriétés Go + empreintes SHA-256 empêchent une modification silencieuse de v1.

## Sources applicatives

* [x] Supporter un répertoire local — entrée principale de `pf init`, racine réelle non-symlink exigée, dry-run et quatre stacks validés depuis des répertoires propres.
* [x] Supporter un dépôt Git local — `pf init` accepte tout sous-répertoire d'un worktree local, initialise le top-level existant sans clone ni réinitialisation et conserve `.git`; vrai test CLI depuis `repo/cmd/demo` avec config créée uniquement à la racine.
* [x] Supporter une archive tar — `pf init --archive-format tar --extract-to NOUVEAU_DIR ARCHIVE` réserve exclusivement la destination, extrait en Go avec nombres d'objets/octet/payload bornés et applique ensuite le vrai parcours init; chemins absolus/traversants/doublons, liens et fichiers spéciaux refusés, destination existante jamais touchée et résidu supprimé sur toute erreur.
* [x] Supporter une archive tar compressée — même contrat pour `tar.gz`, gzip invalide/tronqué/trailing refusé; dry-run extrait uniquement dans un temporaire privé et laisse la destination absente, succès et échec post-extraction testés avec rollback complet.
* [x] Supporter un layout OCI — format natif construit atomiquement et vérifié par `pf build|verify|inspect|compose`; `run`/`import` refusent un layout invalide avant tout runtime (`prepareContainerImage`), `publish`/`deploy` vérifient avant mutation et les chemins rootfs/MicroVM relisent les blobs par digest. Tests positifs, descripteurs/digests/tailles/chemins hostiles et absence d'installation partielle couverts.
* [x] Supporter une archive OCI — `pf verify|inspect --archive-format oci-layout.tar.gz [--sha256 sha256:HEX] ARCHIVE` expose le vérificateur natif : digest optionnel exact comparé en temps constant, expansion/fichiers/octets bornés, chemins absolus/traversants/doublons/liens/PAX excessif/membres gzip concaténés refusés, répertoire privé toujours nettoyé, puis validation OCI canonique avec vrai rapport manifeste/blob/plateforme; positif, mismatch et entrées hostiles testés sans extracteur externe.
* [x] Supporter une archive Docker Save — `pf verify|inspect --archive-format docker-save.tar ARCHIVE` parse `manifest.json` strictement, borne fichiers/entrée/total, n'accepte que des fichiers réguliers, exige toutes les configs/couches référencées et vérifie le SHA-256 des noms content-addressés; interop testée contre le Docker Save réellement émis par PF, archive malformée/référence absente/traversée/mismatch refusés sans appeler Docker.
* [x] Supporter une référence Registry OCI — `pf registry inspect REGISTRY/REPOSITORY@sha256:HEX` impose une référence immuable pleinement qualifiée, refuse tags/hex non canonique avant réseau, utilise le client Distribution natif borné et recalcule le digest du corps du manifeste avant de retourner média type/taille; auth explicite/env, réponses altérées et frontières transport testées sans sheller vers un runtime.
* [x] Supporter plusieurs sources dans un même projet — `include` et `shared_deps` composent fichiers/répertoires locaux vers des destinations OCI propres et uniques, avec catégories sémantiques; `pf build` exige désormais un `pf freeze` dès qu'une source additionnelle existe, recalcule taille+SHA-256 de chacune avant commande/build, refuse absent/ajouté/modifié et produit ensuite un layout valide. Cycle sans freeze→refus, altération→refus, re-freeze→succès testé.
* [x] Vérifier les digests fournis — `--sha256` d'archive OCI est syntaxiquement strict puis comparé aux octets, toute référence Registry distante impose `@sha256` et `GetManifest/GetBlob` recalcule le corps, les sources locales additionnelles sont gelées taille+SHA-256 avant build; mismatchs de chaque chemin refusés et testés.
* [x] Épingler les sources distantes — la seule source distante acceptée aujourd'hui est `pf registry inspect`, qui refuse tout tag mutable et exige une référence pleinement qualifiée `REGISTRY/REPOSITORY@sha256:HEX`; Git distant reste explicitement non supporté, donc aucune source distante acceptée ne peut être non épinglée.
* [x] Refuser les redirections ou références non conformes à la politique — tags/whitespace/traversée/hex non canonique refusés avant requête; le client Registry clone tout transport avec `CheckRedirect=http.ErrUseLastResponse`, traite donc 3xx comme erreur et ne rejoue jamais credentials/requête automatiquement; les seules `Location` d'upload permises sont résolues explicitement et doivent conserver l'hôte. GET manifeste/blob 307 cross-host testés en échec fermé.

## Détection des écosystèmes

* [x] Détecter Go — plugin langage Go.
* [x] Détecter Node.js — plugin langage Node.
* [x] Détecter Python — plugin langage Python.
* [x] Détecter Java — plugin langage Java.
* [x] Détecter .NET — plugin langage .NET.
* [x] Détecter Rust — plugin langage Rust.
* [x] Détecter Ruby — plugin langage Ruby.
* [x] Détecter PHP — plugin langage PHP.
* [x] Supporter les commandes personnalisées — `pf init --build-command EXECUTABLE --build-arg ARG...` remplace explicitement la proposition plugin et sérialise `build_command` comme argv YAML; aucun shell/word-splitting, arguments vides/NUL et `--build-arg` orphelin refusés avant écriture. Dry-run affiche l'argv JSON non ambigu; espaces, `$HOME` et `;` préservés littéralement et testés par le vrai CLI.
* [x] Détecter les projets multi-écosystèmes — `pf init` conserve toutes les inspections plugin correspondantes dans `.pf/inventory.json`, triées et versionnées, même lorsque `--language` choisit un écosystème principal pour `pf.yaml`; Go+Node+Python (JS/TS partagé par Node) testé depuis un répertoire propre.
* [x] Résoudre ou signaler les ambiguïtés — sélection interactive/flags et refus non interactif testés.
* [x] Produire un inventaire de gel SHA-256 — `pf project freeze` écrit `.platform-factory/freeze.lock.json`, inventorie taille+SHA-256, trie les chemins, exclut sa propre sortie et ne fuit aucun chemin absolu ; stabilité byte-identique testée.
* [x] Identifier toolchains, dépendances, application et métadonnées — inventaire v1 strict par écosystème avec profil/commande (version explicitement inconnue), mode/manifeste/imports, artefact/entrée, ports, stockage et seuls noms de variables d'environnement; valeurs secrètes jamais sérialisées, chemins traversants/clefs invalides/volumes d'objets excessifs refusés avant mutation.
* [x] Préparer un DAG initial pour `pf build` — `.pf/build.pipeline.json` matérialise la commande sélectionnée sous forme d'argv, réseau `none`, puis passe le vrai validateur topologique `scheduler.Analyze` avant toute écriture; un artefact préconstruit reçoit un stage `assemble` explicite.

## Création de plugins native multi-langage

* [x] Fournir un SDK natif Go — handlers strictement typés via `RegisterTyped`.
* [x] Fournir un SDK natif Python — décorateurs `handle`/`handle_context` et `RequestContext` immuable.
* [x] Fournir un SDK natif JavaScript — `handleContext`, constantes de capacités et erreurs RPC.
* [x] Fournir un SDK natif TypeScript — types génériques Params/Result/RequestContext.
* [x] Fournir un SDK natif C# — surcharge contextuelle `Handle`, `Capabilities` et valeurs .NET natives.
* [x] Permettre toute capability standard ou spécifique sans réimplémenter le protocole.
* [x] Propager TraceID et OperationID jusqu'aux fonctions natives de chaque langage.
* [x] Faire posséder framing, limites, dispatch et erreurs RPC par les SDK.
* [x] Fournir des exemples comparables Docker/Podman dans les cinq SDK.
* [x] Compiler et tester les exemples dans leurs toolchains réelles.

## Marketplace de plugins

**Nouveau ce passage (12 août 2026), demande explicite hors roadmap
initiale : un marketplace de plugins inspiré du système de modules Go —
chaque plugin vit dans son propre dépôt Git, tagué en SemVer, jamais
hébergé par platform-factory lui-même.** MVP volontairement borné : Git +
tags SemVer + manifeste + index local + recherche + TUI, sans registry
hébergé façon npm (cf. instruction explicite de l'utilisateur).

* [x] Manifeste `plugin.yaml` — nom, version SemVer, description, auteur, tags, entrypoint, compatibilité (contraintes SemVer contre la version hôte), permissions, signature Ed25519 optionnelle. `internal/marketplace/manifest.go` (`DecodeManifest`, `Validate`, `Encode`, `Sign`/`VerifySignature`, `CompatibleWith`), testé (`manifest_test.go`).
* [x] Index central — cache local synchronisé, jamais un service hébergé : `internal/marketplace/index.go` (`Index`, `PluginEntry`, `ReleaseEntry`, écriture atomique via `internal/atomicfile`, rejet fermé des symlinks/versions inconnues), testé (`index_test.go`).
* [x] Synchronisation Git — découverte des tags SemVer réels (`git ls-remote --tags`), clone superficiel par tag, lecture de `plugin.yaml`, empreinte sha256 déterministe de l'entrypoint (fichier ou répertoire source), synchronisation incrémentale (les tags déjà indexés ne sont jamais re-récupérés). `internal/marketplace/sync.go`, testé avec de vrais dépôts Git locaux (`sync_test.go`, `gitfixture_test.go`) — aucune simulation.
* [x] Liste de sources suivies — `internal/marketplace/sources.go` (`Sources`, `SyncAll` agrège plusieurs dépôts, une source injoignable n'interrompt pas la synchronisation des autres), testé (`sources_test.go`).
* [x] Moteur de recherche — fuzzy (sous-séquence pondérée, bonus préfixe/substring), filtres (vérifié, tag), tri (pertinence/popularité/nom/date), pagination ; entièrement en mémoire (le choix explicite pour un MVP qui n'est pas un registry hébergé). `internal/marketplace/search.go`, testé (`search_test.go`).
* [x] Gestionnaire de plugins — installation d'une version précise (`NAME@vX.Y.Z`), vérification checksum + compatibilité + signature avant toute écriture, installation atomique (répertoire temporaire puis renommage, sauvegarde-et-restauration en cas d'échec d'une mise à jour), mise à jour, suppression idempotente. `internal/marketplace/manager.go`, testé y compris rejet réel d'un checksum trafiqué et d'une signature non fiable (`manager_test.go`).
* [x] CLI — `platform-factory marketplace sources|sync|search|install|update|remove|list|tui`. `cmd/platform-factory/marketplace.go`, vérifié en conditions réelles (dépôt Git local, cycle complet sync→search→install→update→remove) — un vrai bug d'ordre des flags trouvé et corrigé pendant ce test.
* [x] TUI interactive — recherche instantanée, tri/filtre au clavier, vue détaillée (versions, permissions, compatibilité), installation/mise à jour/suppression en tâche de fond (jamais de blocage de la boucle de rendu pendant un clone Git réel). `cmd/tui/marketplacetui` (bubbletea/bubbles/lipgloss).

### Catalogue public — découverte non fiable

**Nouveau ce passage (12 août 2026), extension explicite du marketplace
existant.** Sépare explicitement `catalog = UNTRUSTED DISCOVERY` de
`trust store / signatures / vérification locale = TRUST`, exactement comme
demandé : le catalogue ne fait jamais autorité, il ne fait que suggérer des
URLs de dépôts, retraitées par le pipeline de vérification déjà existant
(manifeste, SemVer, checksum, signature) sans aucun raccourci de confiance.

* [x] Modèle et parsing stricts — `internal/marketplace/catalog.go` : schéma exact-match `platform-factory.dev/catalog/v1`, lecture bornée (1 MiB), limite de 500 dépôts, normalisation/déduplication/tri déterministe. Une entrée individuelle invalide est ignorée sans faire échouer tout le document (même philosophie que `SyncSource` pour un tag invalide) ; les violations structurelles (schéma, taille, nombre) rejettent tout le document. Testé (`catalog_test.go`), y compris la preuve qu'un document essayant d'attacher `verified`/`official` à une entrée est rejeté d'office (le schéma ne peut structurellement pas porter de métadonnée de confiance).
* [x] Sécurité réseau — `internal/marketplace/catalog_security.go` : HTTPS obligatoire, rejet des identifiants dans l'URL, résolution DNS réelle puis rejet de toute IP loopback/privée/link-local/metadata cloud (couvre 169.254.169.254 et fd00:ec2::254), limite de sauts de redirection avec revalidation de chaque cible. Séparation de modèle de menace explicite et documentée : l'URL du catalogue elle-même est une configuration opérateur (jamais bloquée par IP — sinon un catalogue d'entreprise interne serait impossible) ; tout ce qui revient du réseau ensuite (cibles de redirection, chaque URL de dépôt dans le corps JSON) est non fiable et intégralement vérifié. Limitation honnête documentée : ne protège que les appels HTTP de ce processus, pas la résolution DNS séparée du sous-processus `git`. Testé (`catalog_security_test.go`), y compris un vrai `httptest.Server` émettant une redirection vers une cible bloquée.
* [x] Client HTTP injectable — `internal/marketplace/catalog_client.go` (`FetchCatalog`), `*http.Client` toujours injectable donc aucun test ne touche le réseau. Testé : succès, erreur HTTP, 404 distinct (`ErrCatalogNotFound`), JSON invalide, ETag capturé, timeout (`catalog_client_test.go`).
* [x] Publication — `internal/marketplace/publish.go` : détection du remote `origin` (canonicalisé par le même validateur que les entrées de catalogue — publish refuse ce que sync refuserait), vérification locale du `plugin.yaml` et de la cohérence tag/version avant tout réseau, cycle GET-modification-PUT avec concurrence optimiste via ETag/If-Match quand le serveur le supporte (`ErrCatalogConflict` sur 412), amorçage d'un catalogue absent (404 → document vide). Idempotent. Explicitement non authentifié pour cette version expérimentale, documenté comme tel. Testé (`publish_test.go`), y compris publication nouvelle/déjà présente, tri déterministe, erreurs GET/PUT, conflit ETag.
* [x] CLI — `platform-factory marketplace sync --catalog-url` fusionne les dépôts découverts avec `marketplace-sources.json` **en mémoire uniquement**, sans jamais écrire dans ce fichier (reste le seul fichier géré à la main) ; `platform-factory marketplace publish [--catalog-url] [--dir]` nouveau. Aide CLI mise à jour avec la séparation discovery/trust explicite. `SyncAllWithOptions` (nouveau, `sources.go`) borne chaque dépôt par son propre timeout (`DefaultPerRepositorySyncTimeout`, 60s) pour qu'un hôte Git lent ne bloque pas le reste du lot — risque réel une fois les dépôts découvrables via un catalogue non fiable, pas seulement ajoutés à la main.
* [x] Vérifié en conditions réelles avec le vrai binaire `pf`, pas seulement en tests unitaires : `publish` contre un vrai serveur HTTP local (cycle GET/PUT/ETag réel, amorçage d'un catalogue vide, idempotence confirmée), puis `sync --catalog-url` combinant une source explicite réelle et l'entrée découverte via catalogue dans le même appel — l'entrée catalogue (une URL non clonable, volontairement) échoue proprement sans bloquer la source explicite, qui se synchronise, s'installe (`install --allow-unsigned`) et dont le contenu installé est vérifié correct.

---

# v6.2 — Import de VM legacy

## Formats de disques

* [x] Détecter RAW — signature MBR 0x55AA ou GPT positive, jamais simple fallback ; tests MBR et GPT.
* [x] Détecter QCOW2 — magic QFI et version 2/3 exigés, v1/troncature refusés ; mapping L1/L2 borné testé.
* [x] Détecter VMDK — sparse extent binaire et descripteur texte identifiés ; mapping sparse borné ou refus explicite.
* [x] Détecter VHD — cookie début/footer, fixed et dynamic mappés ; differencing/valeurs incohérentes refusés.
* [x] Détecter VHDX — identifiant, Region/BAT/Metadata bornés, blocs absents zéro ; parent/differencing refusé.
* [x] Détecter ISO — signature CD001 au secteur 16 ; format identifié mais mapping partition explicitement non supporté.
* [x] Détecter les formats non supportés sans tenter de les monter — `ErrUnsupportedFormat`, contenu aléatoire testé ; aucun syscall de mount/loop/qemu-img dans `internal/vmdisk`.
* [x] Valider les en-têtes et tailles avant lecture approfondie — minimum 512 octets, fenêtres header 64 KiB/footer 512, compte/tailles de tables et blocs contrôlés avant allocation.
* [ ] Borner le temps, la mémoire et le nombre d’objets analysés.
* [ ] Tester les images tronquées, cycliques et malformées.

## Lecture sécurisée

* [x] Ouvrir les disques en lecture seule — `os.Open` exclusivement dans Detect, mapping logique et calcul de digest.
* [x] Refuser l’écriture implicite — aucune API d'écriture/mutation de disque dans le package ; les formats sparse non alloués sont synthétisés en zéros en mémoire.
* [x] Ne pas utiliser un montage hôte non confiné — inspection pure `ReadAt` sur fichiers, aucun montage, loop device ou processus externe.
* [ ] Isoler le parseur de disque.
* [x] Borner les offsets et tailles — `readAtBounded` refuse offsets négatifs et régions >64 MiB ; scan partition limité à 64 KiB, GPT limité à 256 entrées de 128–512 octets.
* [ ] Détecter les chevauchements de partitions.
* [ ] Détecter les tables de partitions corrompues.
* [ ] Ne jamais suivre un chemin hors de l’image analysée.
* [ ] Journaliser les décisions sans exposer de secrets.

## Partitions et volumes

* [x] Supporter MBR — lecture des quatre entrées et drapeau active/bootable sur espace logique RAW/VHD/VHDX/QCOW2/VMDK.
* [x] Supporter GPT — protective MBR, header EFI PART, ESP et attribut Legacy BIOS Bootable dans une fenêtre bornée.
* [ ] Détecter les partitions étendues.
* [ ] Détecter LVM.
* [ ] Détecter les volumes chiffrés.
* [ ] Signaler les volumes nécessitant une clé.
* [x] Supporter plusieurs disques associés à une VM — `SelectBootDisk`/rapport prennent une liste ordonnée, digèrent chaque source et conservent toutes les entrées.
* [x] Identifier le disque racine probable — sélection unique par preuve MBR/GPT, override explicite, ambiguïté refusée/rapportée ; tests OS+data et multi-boot.
* [x] Identifier les volumes de données — tous les disques non sélectionnés comme boot sont conservés comme data dans `LegacyDiskConfig`, sans inventer de contenu de volume.
* [ ] Détecter les volumes swap.
* [ ] Produire une cartographie stable des volumes.

## Systèmes de fichiers

* [ ] Lire ext2.
* [ ] Lire ext3.
* [ ] Lire ext4.
* [ ] Lire XFS.
* [ ] Lire Btrfs.
* [ ] Lire FAT.
* [ ] Lire NTFS en lecture seule.
* [ ] Détecter les filesystems non supportés.
* [ ] Détecter les métadonnées incohérentes.
* [ ] Limiter le nombre de fichiers inventoriés.
* [ ] Limiter la taille totale logique analysée.
* [ ] Préserver les informations de permissions et propriétaires.
* [ ] Préserver ou signaler les ACL et attributs étendus.

## Détection du système

* [ ] Identifier la distribution Linux.
* [ ] Identifier la version.
* [ ] Identifier l’architecture CPU.
* [ ] Identifier le noyau attendu.
* [ ] Identifier systemd.
* [ ] Identifier SysV init.
* [ ] Identifier OpenRC.
* [ ] Identifier BusyBox init.
* [ ] Identifier les unités de service.
* [ ] Identifier les scripts de démarrage.
* [ ] Identifier les tâches cron.
* [ ] Identifier les timers systemd.
* [ ] Identifier les utilisateurs et groupes.
* [ ] Identifier les services réseau.
* [ ] Identifier les ports probables.
* [ ] Identifier les mounts et volumes persistants.

## Inventaire applicatif

* [ ] Détecter les binaires exécutables.
* [ ] Détecter les dépendances ELF.
* [ ] Détecter les interpréteurs.
* [ ] Détecter les runtimes applicatifs.
* [ ] Détecter les bibliothèques partagées.
* [ ] Détecter les fichiers de configuration.
* [ ] Détecter les certificats.
* [ ] Détecter les secrets probables sans révéler leur contenu.
* [ ] Détecter les sockets Unix.
* [ ] Détecter les périphériques requis.
* [ ] Détecter les modules noyau requis.
* [ ] Détecter les dépendances à `/proc`, `/sys` et `/dev`.
* [ ] Identifier le processus principal probable.
* [ ] Produire un niveau de confiance pour chaque détection.

## Rapport d’analyse

* [x] Générer `reports/discovery.json` — `internal/vmdisk.BuildDiscoveryReport` + `platform-factory microvm inspect-legacy-disk --disk PATH [--boot-disk PATH] [--report-dir DIR]` (`cmd/platform-factory/microvm.go`, `internal/vmdisk/discovery.go`), testé.
* [x] Générer un rapport humain lisible — `DiscoveryReport.RenderText`, écrit dans `reports/discovery.txt` et affiché sur stdout, testé.
* [ ] Lister les applications détectées — champ `DetectedApplications` toujours présent mais honnêtement vide : aucune lecture de système de fichiers n'existe encore (voir Priorité 2 ci-dessus/`Systèmes de fichiers` plus haut).
* [ ] Lister les services exclus — idem (`ExcludedServices`), dépend de l'inventaire de services non encore implémenté.
* [ ] Lister les données persistantes — idem (`PersistentData`).
* [ ] Lister les dépendances système — idem (`SystemDependencies`).
* [ ] Lister les risques de migration — champ `MigrationRisks` présent mais vide ; aucune heuristique de risque n'existe encore au-delà des `HumanReviewItems` génériques.
* [x] Lister les éléments nécessitant une intervention humaine — `HumanReviewItems` : ambiguïté de disque de boot, table de partition non scannable, et le rappel permanent qu'aucun inventaire OS/service/utilisateur/port n'existe encore ; testé.
* [x] Expliquer les limites de l’analyse — champ `Limitations`, explicite sur ce que `internal/vmdisk` peut et ne peut pas voir ; testé.
* [x] Relier le rapport au digest exact du disque source — `DiskDiscovery.SHA256`, sha256 réel du contenu complet du fichier disque (jamais une fenêtre bornée), vérifié en test contre un hash calculé indépendamment.

---

# v6.3 — Plan de transformation

## Modes d’exécution

Platform Factory doit choisir ou proposer l’un des modes suivants :

```text
container
microvm-oci
microvm-direct
vm-encapsulation
unsupported
```

## Classification

* [ ] Déterminer si l’application peut fonctionner en conteneur standard.
* [ ] Déterminer si elle nécessite un noyau dédié.
* [ ] Déterminer si elle nécessite un périphérique particulier.
* [ ] Déterminer si elle dépend de services système non extractibles.
* [ ] Déterminer si les données peuvent être séparées de l’application.
* [ ] Déterminer si une extraction OCI est sûre.
* [ ] Déterminer si une encapsulation MicroVM est nécessaire.
* [x] Refuser toute décision automatique dont la confiance est insuffisante — `BuildCompatibilityReport` retourne `unsupported`, confiance 0 et `deployment_blocked=true` en mode `auto` tant que l'inventaire filesystem/OS/applicatif est inconnu ; testé.
* [x] Permettre une stratégie explicitement choisie par l’utilisateur — `microvm inspect-legacy-disk --strategy auto|container|microvm-oci|microvm-direct|vm-encapsulation|unsupported`; seule l'encapsulation explicitement demandée avec disque de boot résolu est aujourd'hui éligible, les stratégies inconnues sont refusées avant toute écriture ; testé CLI.
* [x] Ne jamais masquer les incompatibilités — chaque mode expose éligibilité et raison ; les preuves manquantes deviennent des conditions bloquantes, jamais une compatibilité implicite.

## Rapport de compatibilité

* [x] Générer `reports/compatibility.json` — `inspect-legacy-disk` écrit le JSON structuré et `compatibility.txt` avec les rapports discovery, testé par le vrai chemin CLI.
* [x] Fournir le mode recommandé — `recommended_mode`, fail-closed sur `unsupported` sauf encapsulation explicitement choisie et prouvée bootable.
* [x] Fournir les modes alternatifs — évaluation structurée de `container`, `microvm-oci`, `microvm-direct` et `vm-encapsulation`, avec éligibilité et raison.
* [x] Fournir un score de confiance — score borné 0..1 ; 0 pour toute décision automatique avec preuves insuffisantes, 0,8 pour l'éligibilité étroite d'une encapsulation explicitement choisie avec boot disk résolu.
* [x] Expliquer chaque décision — raisons globales et raison par mode dans JSON et rendu humain.
* [x] Documenter les fonctionnalités perdues — `lost_functionality`, présent même quand l'inventaire empêche une conclusion positive.
* [x] Documenter les différences réseau — `network_differences` explique que ports/configuration guest restent inconnus et exigent une revue explicite.
* [x] Documenter les différences de stockage — `storage_differences` traite tous les disques comme stateful tant que les frontières persistantes sont inconnues.
* [x] Documenter les différences de sécurité — `security_differences` rend explicite l'exécution du bootloader/kernel/userspace non fiables de la source en encapsulation.
* [x] Documenter les écarts de performances attendus — `performance_differences` explicite l'overhead de virtualisation et l'impossibilité d'estimer les ressources depuis les seules partitions.
* [x] Indiquer les conditions empêchant le déploiement — `blocking_conditions` + `deployment_blocked`, affichés dans le rapport humain ; disparaissent seulement pour le choix explicite réellement éligible.

## Manifeste produit

* [ ] Écrire le plan retenu dans `platform-factory.yaml`.
* [ ] Épingler les sources dans `platform-factory.lock`.
* [ ] Épingler les toolchains.
* [ ] Épingler les bases.
* [x] Épingler les plugins — manifeste digest-pinned et signature vérifiée avant démarrage.
* [ ] Épingler le kernel et l’initramfs en mode MicroVM.
* [ ] Calculer une empreinte canonique du plan.
* [ ] Refuser un build lorsque le plan et le lock sont incohérents.

---

# v6.4 — `pf build`

## Contrat utilisateur

```bash
pf build
```

Options principales :

```bash
pf build --target container
pf build --target microvm
pf build --target auto
pf build --verify-only
pf build --reproducible
pf build --no-cache
```

## Validation préalable

**Audité le 13 août 2026 : les primitives (DAG, cycles, politiques, budgets,
signatures) existent souvent ailleurs dans le dépôt, réelles et testées,
mais `pf build` (`cmd/platform-factory/main.go` `runBuild`, `project.go`
`buildProjectContext`) ne les appelle pas — seules `pf pipeline`/`pf
publish`/`pf deploy` le font. Une case n'est cochée ici que si `pf build`
lui-même l'applique, pas si le moteur existe quelque part dans le dépôt.**

* [x] Charger strictement `platform-factory.yaml` — `internal/project/config.go` (`yaml.Decoder.KnownFields(true)`, document unique rejeté), testé (`config_test.go`).
* [ ] Charger strictement `platform-factory.lock` — le fichier réel s'appelle `pf.lock`, pas `platform-factory.lock`, et ne porte que `{version, git_commit}` (`internal/project/lock.go`), pas les digests de sources que ce point suppose ; strictement chargé et testé (`lock_test.go`) mais un contrat différent de celui décrit ici.
* [x] Vérifier la version des schémas — `config.go` (version inconnue/supérieure rejetée) et `lock.go`, testé (`migrate_test.go`).
* [x] Vérifier les digests de toutes les sources — pour tout projet à dépendances gelées, `pf build` recharge strictement `.platform-factory/freeze.lock.json`, exige version/langage/config identiques, recalcule taille+SHA-256 de chaque source déclarée et bloque avant la build command au moindre écart ; traversées, champs inconnus, ordre non canonique et fichiers dangereux sont refusés et testés. Les modes `none`/`external` restent explicitement hors inventaire.
* [ ] Vérifier les signatures exigées — `internal/signing`/`internal/attestation` existent (réels, testés) mais ne sont atteignables que depuis `publish`/`verify`, jamais depuis `build`.
* [ ] Vérifier les capacités de la plateforme — `validateBuildCapability` (`cmd/platform-factory/project.go`) vérifie seulement qu'un runtime de langage interprété est sélectionné, pas les capacités de plateforme en général (virtualisation, sandbox...).
* [ ] Vérifier les politiques — `internal/policy` (réel, testé) n'est appelé que par `publish`/`deploy`, jamais par `build`.
* [x] Vérifier les budgets de ressources — `pf build` bas niveau et projet exposent `--max-wall-clock`, `--max-cpu`, `--max-memory` (B/KiB/MiB/GiB), valident les valeurs puis propagent le même `budget.Budget` à `oci.Build`; dépassement avant installation laisse zéro layout. Tests CLI réels sur les deux chemins.
* [x] Vérifier les chemins et références d'artefacts — `Loaded.ImageFiles` résout/valide les sources, rejette symlinks et collisions de destination (`internal/project/files.go`), testé (`project_test.go`).
* [x] Vérifier le DAG — `pf build` ouvre désormais `.pf/build.pipeline.json` en fichier régulier non-symlink, le décode strictement (≤1 MiB, champs/trailing refusés) et appelle le vrai moteur `pipeline.Analyze` avant freeze, commande personnalisée ou écriture; les anciens projets sans fichier reconstruisent/valident le DAG depuis `pf.yaml`.
* [x] Détecter les cycles — le DAG persisté cyclique est refusé par `pf build` avant toute commande/layout, testé avec cycle a↔b; champ inconnu et symlink sont également négatifs, absence legacy reste positive.
* [x] Produire le plan résolu avant exécution — les deux chemins `pf build --dry-run` affichent sans mutation cibles/plateformes, entrypoint/profil ou commande projet, sortie, couches sémantiques et budgets résolus (`max_wall_clock`, `max_cpu`, `max_memory_bytes`) ; valeurs invalides refusées avant discovery, tests d'absence d'écriture. Politiques/signatures restent honnêtement des validations séparées non câblées au build (cases dédiées ci-dessus).

## Construction OCI standard

**Le palier le plus solide de v6.4 : `internal/oci/builder.go` (`Build`) est
réel, déterministe et largement testé — contrairement à "Validation
préalable" ci-dessus, cette sous-section décrit exactement ce que `pf
build` fait déjà.**

* [x] Construire un layout OCI déterministe — `internal/oci/builder.go` `Build()`, testé (`TestBuildWritesValidLayout`, `TestBuildIsDeterministicWithExtraFiles`).
* [x] Construire en streaming — `writeLayerStream` copie via un buffer de taille fixe, testé (`TestBuildStreamsLargeSparseInputWithBoundedHeap`).
* [x] Borner la mémoire — streaming à buffer fixe et limite heap explicite `--max-memory` propagée au tracker ; tailles binaires décimales strictes, négatifs/overflow/suffixes ambigus refusés.
* [x] Normaliser les timestamps — `ModTime: time.Unix(0,0)` pour gzip/tar et `Created` par défaut (builder.go).
* [x] Normaliser UID et GID — `tar.Header` ne fixe jamais Uid/Gid (défaut 0/0) ; couvert indirectement par les tests de déterminisme, sans assertion numérique dédiée.
* [x] Normaliser les permissions — modes explicites (0555/0444/0644…), assertés dans `TestBuildWritesValidLayout`.
* [x] Normaliser l'ordre des fichiers — `sort.Slice(sortedFiles, ...)` (builder.go).
* [x] Vérifier les tailles et digests — `copyStreamFile` détecte taille/EOF incohérents et une mutation de la source en cours de build (builder.go).
* [x] Vérifier les `diff_id` — hash du tar brut capturé séparément du hash compressé (builder.go).
* [x] Vérifier les plateformes — `normalize()` restreint arch à amd64/arm64, OS à linux, testé (`TestNormalizeValidation`).
* [x] Produire amd64 — même mécanisme.
* [x] Produire arm64 — même mécanisme, testé (multi-plateforme, `main_test.go`).
* [x] Produire un index multi-architecture — `internal/layout.Compose`, invoqué par `runBuild` pour un `--platform` multiple, testé (`main_test.go`).
* [ ] Supporter plusieurs images et tags — une seule paire image:tag par invocation ; la composition multi-plateforme existe, pas "plusieurs images/tags" en un seul run.
* [x] Produire plusieurs couches sémantiques — `SemanticLayers`/regroupement par catégorie (builder.go), testé (`TestBuildProducesSemanticLayers`).
* [x] Séparer toolchain, dépendances, application et métadonnées — mêmes catégories (`CategoryToolchain`/`Dependencies`/`Application`/`Metadata`).
* [x] Garantir la stabilité octet par octet — `--rebuild N` + `layout.Diff`, testé (`main_test.go`).
* [x] Expliquer toute divergence — `layout.DiffReport`/`WriteText`, exposé via `emitRebuildResult`, testé (`TestEmitRebuildResultDivergence`).

## Construction depuis un disque legacy

**Génuinement non entamé, et le dépôt le documente lui-même sans détour :
`docs/legacy-vm-disk-boot.md` déclare explicitement "No conversion to OCI.
This boot mode is entirely separate from `pf build`... `legacy_disks` in
the config is inert." `internal/vmdisk` ne fait que de la détection de
format et du scan de partition de boot au niveau bloc, jamais
d'extraction au niveau fichier. Même blocage que Priorité 2/3, déjà
documenté cette session : un vrai chantier pluri-session (parseurs de
systèmes de fichiers pour images disque non fiables), pas une case à
improviser en fin de section.**

* [ ] Extraire les fichiers applicatifs sélectionnés.
* [ ] Préserver les permissions nécessaires.
* [ ] Préserver les propriétaires nécessaires.
* [ ] Convertir le service principal en configuration OCI.
* [ ] Convertir les variables d’environnement.
* [ ] Convertir le répertoire de travail.
* [ ] Convertir l’utilisateur et les groupes.
* [ ] Convertir les volumes persistants.
* [ ] Convertir les ports détectés.
* [ ] Exclure les fichiers système inutiles.
* [ ] Exclure les secrets par défaut — un filtrage générique de motifs de secrets existe (`internal/migration/model.go`, `secretKey`/`secretValue`) mais fait partie du planificateur générique non branché, jamais appliqué à une extraction de disque réelle.
* [ ] Produire un rapport des éléments exclus.
* [ ] Vérifier les dépendances dynamiques — la détection de fermeture ELF existe pour le chemin de build OCI standard (`internal/oci/elf.go`) mais n'est jamais appliquée à quoi que ce soit extrait d'un disque legacy, puisque cette extraction n'existe pas.
* [ ] Refuser une extraction incomplète non déclarée.
* [ ] Permettre un mode encapsulé lorsque l’extraction n’est pas possible — `platform-factory microvm run-legacy-disk` démarre le bootloader/kernel du disque tel quel via QEMU (`internal/vmdisk.SelectBootDisk`/`ScanBootPartition`), réellement implémenté et testé contre des en-têtes de disque synthétiques (`vmdisk_test.go`, `selectboot_test.go`, `bootdisk_test.go`) — mais jamais validé contre une vraie sortie qemu-img/VMware/Hyper-V ou du matériel réel, amd64 seulement, et non invoqué automatiquement depuis `pf build`/`pf init`.

## Construction MicroVM

**Contrairement à "Validation préalable", `pf build` n'a aujourd'hui aucun
`--target microvm/container/auto` (il ne construit que des images OCI
standard) — la construction MicroVM elle-même est réelle, testée et
atteignable, mais via des binaires/sous-commandes séparés
(`cmd/microvm-initramfs`, `platform-factory microvm`), pas par `pf
build`. Coché ici quand la capacité elle-même est prouvée, avec cette
nuance d'accès notée une fois plutôt que répétée à chaque ligne.**

* [x] Produire un rootfs vérifié — `rootfs.Convert` (`internal/rootfs/rootfs.go`) vérifie le marqueur de layout OCI, les digests manifest/config/layer et les `diff_id` avant installation atomique, testé (`TestConvertAppliesLayersAndWhiteoutsDeterministically`, `TestConvertRejectsCorruptedLayerDigest`).
* [x] Produire un initramfs déterministe — `rootfs.WriteInitramfs` (`internal/rootfs/initramfs.go`), mtimes epoch, inodes séquentiels, testé (`TestWriteInitramfsIsDeterministic`).
* [x] Produire un boot bundle adressé par contenu — `runtime.NewBootBundle` (`internal/runtime/bundle.go`) hash le JSON canonique en `Digest`, testé (`TestBootBundleIsDeterministic`).
* [x] Épingler kernel, initramfs et ligne de commande — `NewBootBundle` exige kernel/rootfs/initrd épinglés par sha256, testé (`TestBootBundleRejectsEveryUnpinnedInput`) ; `internal/directboot/verify.go` revérifie les digests au boot.
* [x] Configurer l'entrypoint invité — `rootfs.InstallInit` écrit `/etc/platform-factory/entrypoint.json`, testé (`TestInstallInitRejectsInvalidEntrypoint`).
* [x] Configurer environnement, cwd, UID, GID et groupes — `rootfs.ProcessConfig`/`InstallProcessConfig` valident/écrivent Env, Cwd, UID, GID, Groups, Rlimits, testé (`TestInstallProcessConfigWritesValidatedOCIContract`).
* [ ] Produire les métadonnées de volumes — `api.MachineSpec.Volumes` existe mais rien au moment du build ne construit jamais un `MachineSpec{}` avec des Volumes peuplés ; le backend Darwin refuse même explicitement toute spec en portant (`validateDarwinMachineSpecSupport`), le backend KVM Linux n'a aucune gestion du tout.
* [ ] Produire les métadonnées réseau — même constat que ci-dessus pour `Ports`/`DNS` (refusés côté Darwin, absents côté Linux).
* [x] Vérifier le boot bundle — `runtime.ValidateBootBundle` redérive et compare le digest en temps constant, testé (`TestValidateBootBundleRejectsTamperingAndNonCanonicalInputs`).
* [ ] Tester le démarrage avant publication lorsque la plateforme le permet — aucune étape de smoke-boot au moment du build ; seuls des scripts shell d'intégration existent (`tests/microvm/*.sh`), hors du flux `pf build`/`publish`.
* [ ] Refuser les options OCI non traduites dans le guest — `validateDarwinMachineSpecSupport` le fait réellement et c'est testé (`TestDarwinCapabilitiesAndUnsupportedMachineSpecFieldsAreExplicit`), mais uniquement pour le backend Darwin ; le backend natif Linux n'a pas d'équivalent.
* [x] Conserver le chemin MicroVM direct sans OCI — `platform-factory microvm run --kernel/--initramfs` (`cmd/platform-factory/microvm.go`) appelle `directboot.Run` en court-circuitant OCI/layout, mutuellement exclusif avec `--layout`, testé (`internal/directboot/guest_test.go`, `guest_linux_test.go`).

## Pipeline et caches

**Section entièrement réelle et testée : `internal/scheduler` (le moteur
DAG derrière `pf pipeline`) et `internal/cache`/`internal/executor` (CAS,
dédup, reprise, leases/GC, exclusion des secrets) couvrent chaque point
ci-dessous avec une preuve directe — audité le 13 août 2026.**

* [x] Utiliser le DAG multi-stage existant — `scheduler.Analyze`/`Graph` (`internal/scheduler/graph.go`), réexposé via `internal/pipeline/canonical.go`, testé (`graph_test.go`).
* [x] Exécuter les branches indépendantes en parallèle — pool de workers sur l'ensemble "prêt" (`scheduler.go` `schedule`), testé (`TestSchedulerRunsTwoIndependentStagesSimultaneously`, `TestSchedulerOverlapsIndependentBranches`).
* [x] Propager les annulations — `runStage` retourne `StageCanceled` sur `ctx.Err()`, testé (`TestSchedulerPropagatesCancellationAndWaitsForRunner`).
* [x] Bloquer les descendants d'un stage en échec — `blockedBy`/`admit`, testé (`TestSchedulerBlocksEntireDownstreamChain`).
* [x] Laisser poursuivre les branches indépendantes — testé (`TestSchedulerFailureBlocksOnlyDescendants`).
* [x] Vérifier les digests lors des transferts d'artefacts — `StagingRunner.materialize` revérifie le digest sha256 à la consommation (`internal/executor/materialize.go`), testé (`materialize_test.go`).
* [x] Utiliser le CAS natif — `cache.Store`, magasin de blobs adressé par contenu (`internal/cache/store.go`), testé (`store_test.go`).
* [x] Dédupliquer blobs et chunks — `Store.Put` déduplique par digest avant renommage ; `PutChunked` chunke et déduplique via `Put` répété (`content.go`), testé (`content_test.go`, `store_test.go`).
* [x] Reprendre les transferts interrompus — `ChunkSession`/`OpenChunkSession`/`Append`/`Offset` checkpointent par chunk (`content.go`), testé (`content_test.go`).
* [x] Gérer leases et garbage collection — `Store.Acquire`/`Release`/`GC` (`store.go`), testé (`TestGCRespectsLeasesAndAge`).
* [x] Exclure la valeur des secrets des clés de cache — `cache.StageKey` hash uniquement les identités `SecretReference{ID,Target}`, jamais les valeurs (`internal/cache/stagekey.go`), testé (`stagekey_test.go`, `TestCachingRunnerNeverPersistsSecretTaintedStage`).
* [x] Désactiver la persistance pour les stages sensibles — `CachingRunner.Run` : `if len(stage.Secrets) > 0 { return nil }` (`internal/executor/caching.go`), testé (`TestCachingRunnerNeverPersistsSecretTaintedStage`).
* [x] Nettoyer les écritures partielles après crash ou ENOSPC — `Store.Put` écrit dans un fichier temporaire supprimé en cas d'échec, `RebuildIndex` ignore les temporaires de crash (`store.go`), testé (`TestPutCleansPartialBlobAfterDiskFull`, `TestRebuildIndexIgnoresCrashTemporaryFiles`).

## Sécurité du build

**Le reste de cette section (au-delà des deux items déjà cochés) était
déjà entièrement réel et testé, audité le 13 août 2026 :
`internal/executor` implémente un sandbox par stage complet (namespaces,
cgroups v2, remount lecture-seule, secrets en tmpfs, redaction).**

* [x] Isoler chaque stage — `Executor.NewSandboxed`/`prepareSandboxed`, namespaces user/mount/PID/net/IPC/UTS frais + pivot_root (`internal/executor/sandboxed.go`, `sandbox_linux.go`), testé (`TestSandboxConfinesFilesystemWritesToStageRoot`, `TestSandboxRunsAsPidOneWithPrivateProc`).
* [x] Appliquer les politiques réseau — `effectiveNetwork`/CLONE_NEWNET + relais DNS pour la politique `resolve` (`sandboxed.go`), testé (`TestSandboxNetworkNoneHasOnlyLoopback`, `TestResolveNetworkRequiresPinnedForwarder`).
* [x] Appliquer CPU, mémoire et PIDs — cgroup v2 pour CPU/PIDs (`newStageCgroup`) + `RLIMIT_AS` mémoire via un helper re-exec (`rlimit_linux.go`), testé (`TestSandboxCgroupEnforcesPidLimit`, `TestSandboxCgroupAppliesCPUQuota`).
* [x] Appliquer les limites filesystem — racine remontée lecture-seule (`MS_REMOUNT|MS_BIND|MS_RDONLY`) et tmpfs de taille bornée, testé (`TestSandboxReadOnlyRootRejectsWrites`, `TestSandboxReadOnlyMountRejectsWrites`).
* [x] Monter les secrets en mémoire — tmpfs dédié (`size=1m,mode=0700`), testé (`TestSandboxSecretsAreDeliveredInMemoryAndRedacted`).
* [x] Ne jamais inclure les secrets dans les logs — `redactSecrets` nettoie stdout/stderr capturés, y compris les suffixes tronqués (`internal/executor/secrets.go`), testé.
* [x] Ne jamais inclure les secrets dans les caches — même mécanisme que "Pipeline et caches" ci-dessus (`caching.go`, stage avec secrets jamais persisté).
* [x] Ne jamais inclure les secrets dans les attestations — `provenance.Record` n'embarque que les identités de `Stage.Secrets`, jamais les valeurs (`internal/provenance/provenance.go`), testé (`TestFromJournalProducesSLSAAndRejectsSecrets`).
* [x] Refuser les plugins non vérifiés — comportement par défaut; dérogation explicitement nommée et policy-controlled.
* [x] Confiner fichiers et ressources des plugins — sandbox, permissions déclarées, workspace read-only et environnement remplacé.
* [x] Propager les budgets au pipeline complet — `Scheduler.Budget` borne l'exécution complète du pipeline et annule tout stage en cours, testé (`TestSchedulerBudgetCancelsInFlightStages`) ; nuance : les budgets par stage (CPU/mémoire/PIDs) sont appliqués séparément par l'executor (voir ci-dessus), et `internal/budget.Tracker` lui-même n'est câblé que dans les builds OCI mono-image, pas dans le pipeline multi-stage.

## Preuves natives

**Presque entièrement réel et testé, audité le 13 août 2026 — mais ces
primitives vivent dans des sous-systèmes séparés (`sbom`, `evidence`,
`publish`/`lifecycle`), pas dans une étape unique de `pf build` comme le
laisse supposer le titre de section.**

* [x] Générer la SBOM — `internal/sbom/sbom.go` `Generate`, `internal/app/sbom`, exposé via `pf sbom` (`cmd/platform-factory/sbom.go`), testé (`sbom_test.go` dans les trois paquets).
* [x] Générer la provenance — `internal/provenance/provenance.go` `Generate` (basé pipeline) et `journal.go` `FromJournal` (prédicat SLSA v1 depuis un vrai journal de build), utilisé par `pf publish --journal` (`lifecycle.go`), testé (`provenance_test.go`, `journal_test.go`, `fuzz_test.go`).
* [x] Produire les attestations DSSE — `internal/attestation/envelope.go` `Sign`/`Verify` (encodage RFC PAE), testé (`TestEnvelopeRoundTripAndTamperRejection`, `fuzz_test.go`), câblé dans `publish` via `nativePublicationArtifacts`.
* [x] Signer avec Ed25519 — `internal/signing/signing.go`, `filestore.go`, testé (`filestore_test.go`, `TestVerifySignedByCertificateEd25519`).
* [x] Signer avec ECDSA — `internal/signing/filestore_ecdsa.go` `SignECDSA` (P-256, SHA-256, ASN.1), testé (`TestFileKeyStoreECDSAGeneratesAndPersistsKey`, `TestFileKeyStoreSignECDSAVerifiesAgainstCertificate`).
* [ ] Vérifier les chaînes X.509 — `internal/signing/x509.go` `VerifyChain` est réel et testé (`TestVerifyChainAcceptsValidChain/RejectsUntrustedRoot/RejectsMissingIntermediate`), mais n'est appelé par aucun chemin de production (`internal/app/verify` ne vérifie que des signatures Ed25519 DSSE, jamais de chaîne X.509) — primitif câblé nulle part.
* [x] Exécuter deux rebuilds propres — `--rebuild N` (N≥2) sur `runBuild`, testé (`TestRunBuildRebuildVerifiesReproducibility`, `TestRunBuildRebuildTextAndExistingOutput`).
* [x] Comparer tous les descripteurs — `internal/layout/diff.go` `Diff` compare manifest/config/couches après vérification des deux layouts, testé (`TestDiffExplainsConfigDivergence`, `TestDiffExplainsLayerDivergence`, `TestDiffExplainsCompressionOnlyDivergence`).
* [x] Produire un rapport de non-reproductibilité — `emitRebuildResult` construit un rapport JSON/texte des divergences depuis `layout.DiffReport`, testé (`TestEmitRebuildResultDivergence`) — en sortie structurée, pas encore en fichier (voir "Sorties" ci-dessous).
* [x] Relier les preuves au digest exact — `internal/app/verify/verify.go` `VerifySignature` rejette explicitement une signature dont le `subject.Digest` signé ne correspond pas au digest de layout résolu, testé.
* [x] Refuser un artefact non reproductible selon la politique — `internal/policy/policy.go` (`RequireReproducible && !evidence.Reproducible`), testé (`cmd/platform-factory/lifecycle_test.go` "non reproducible evidence denies tag").
* [ ] Refuser une preuve incohérente avec le journal réel — `journal.go` échoue fermé si des champs ressemblant à des secrets apparaissent (testé) et `verify.go` rejette les incohérences digest/subject, mais aucune fonction ne revalide une attestation/provenance déjà produite contre un journal "réel" fourni indépendamment — `FromJournal` est à sens unique (journal → prédicat), pas un vérificateur de cohérence.

## Sorties

**Convention de sortie sur disque amorcée le 13 août 2026 : `pf build`
produit désormais le layout OCI, la SBOM et les rapports de build et de
reproductibilité aux emplacements demandés. Les preuves de provenance,
attestations, signatures et politiques existent déjà dans leurs sous-commandes
respectives, mais ne sont pas encore persistées par ce chemin `pf build`; les
cases correspondantes restent donc honnêtement ouvertes.**

* [x] Produire `dist/oci-layout/` — `pf build --dist DIR` choisit `DIR/oci-layout` par défaut tout en laissant un `--output`/`-o` explicite prioritaire (`cmd/platform-factory/main.go`, `runBuild`), testé par `TestRunBuildWritesDistAndReports` avec `layout.Verify` sur la sortie réelle.
* [ ] Produire `dist/boot-bundle/` lorsque nécessaire — le boot bundle existe (`internal/runtime/bundle.go`, testé) mais n'est jamais écrit sous un chemin `dist/`.
* [x] Produire `dist/sbom.json` — `writeSBOMToDist` réutilise le générateur natif `internal/sbom` sur l'entrypoint résolu et tous les `--extra-file`, puis écrit le JSON sous `--dist`; testé par `TestRunBuildWritesDistAndReports`.
* [x] Produire `dist/provenance.json` — `writeBuildEvidence` lie explicitement builder, plateforme, entrypoint et date reproductible au digest exact retourné par le build; écriture atomique et test de liaison au sujet dans `TestRunBuildWritesDistAndReports`.
* [x] Produire `dist/attestations/` — avec `--sign-key-dir`, `pf build` signe la provenance en DSSE/in-toto et l'écrit atomiquement dans `dist/attestations/provenance.dsse.json`; le test de contrat parse l'enveloppe.
* [x] Produire `dist/signatures/` — la même identité Ed25519 explicite signe le digest et la référence du sujet dans `dist/signatures/subject.dsse.json`; `TestRunBuildWritesDistAndReports` recharge la clé publique et vérifie cryptographiquement l'enveloppe, pas seulement sa forme JSON.
* [x] Produire `reports/build.json` — `pf build --reports DIR` persiste exactement le résultat machine déjà calculé pour stdout via `writeReportJSON`; testé par `TestRunBuildWritesDistAndReports` (JSON valide, layout et statut vérifiés).
* [x] Produire `reports/policy.json` — `writeBuildEvidence` évalue les règles natives sur les preuves du build et persiste règles, faits et décision dans un seul rapport atomique; testé avec une décision autorisée réelle.
* [x] Produire `reports/reproducibility.json` — `emitRebuildResult` persiste le même rapport structuré sous `--reports` lors de `--rebuild`; testé par `TestRunBuildRebuildWritesReproducibilityReport` (nombre de rebuilds et verdict vérifiés).
* [x] Produire un résumé humain lisible — `reports/summary.txt` expose sujet, plateforme et verdict de politique en quatre lignes stables; écriture atomique et contenu vérifié par `TestRunBuildWritesDistAndReports`.

## Provisionnement natif du runtime interprété

**Ajouté le 14 août 2026, en réponse directe à un blocage réel : `pf build`
refusait tout projet Python/Node/Java/dotnet/Ruby/PHP tant que `pf.yaml` ne
portait pas de champ `runtime` pointant vers un vrai binaire Linux, et rien
dans le produit n'aidait à en obtenir un. Vérifié à la main d'abord (pull
Docker manuel, extraction, calcul RPATH à la main, `pf.yaml` écrit à la
main) pour prouver que le mécanisme fonctionne, puis rendu natif à la
demande explicite de l'utilisateur : "je veux que ce soit natif au plugin
de chaque langage et que ça utilise l'oci natif" — aucun appel à
`docker`/`podman`, uniquement le client OCI déjà utilisé par `pf
publish`/`pf verify-release`.**

* [x] Résoudre une référence d'image tiers digest-pinnée, y compris un nom court Docker Hub — `registry.ParsePullReference` (`internal/registry/reference.go`), sœur en lecture de `ParseDigestReference` existante (jamais de tag flottant, cohérent avec l'exigence digest déjà imposée à `pf deploy`); `python@sha256:...` se résout vers `registry-1.docker.io/library/python@sha256:...`. Testé (`TestParsePullReference`).
* [x] Suivre en toute sécurité une redirection de blob — Docker Hub redirige systématiquement les GET de blob vers un hôte CDN séparé (307); `Client.FollowBlobRedirects` (opt-in, off par défaut pour tout appelant existant) suit une chaîne bornée (5 sauts) et validée (https uniquement, résolution DNS réelle, adresses loopback/privées/link-local/metadata refusées) — même modèle de menace que le fetcher de catalogue marketplace. Testé (`TestGetBlobFollowsABlobRedirectWhenOptedIn`, `TestGetBlobRejectsRedirectToABlockedAddress`, `TestGetBlobBoundsRedirectHops`), prouvé aussi contre le vrai `registry-1.docker.io`.
* [x] Matérialiser une image tiers pull comme layout OCI local puis l'extraire en toute sécurité — `pullImageRootfs` (`cmd/platform-factory/imagepull.go`) écrit les blobs pull vers un layout OCI temporaire puis appelle `internal/rootfs.Convert` (le même pipeline sûr, budgété, conscient des whiteouts déjà utilisé ailleurs) plutôt que de réimplémenter l'extraction tar. Testé hermétiquement contre un faux registre (`TestPullImageRootfsWithClientAgainstAFakeRegistry`, rejet de couche corrompue, sélection de plateforme depuis un index) et contre le vrai Docker Hub (`TestPullImageRootfsAgainstRealDockerHub`, gardé par `PLATFORM_FACTORY_TEST_LIVE_REGISTRY=1`).
* [x] Résoudre nativement la fermeture de dépendances ELF d'un interpréteur — `plugins/lang-python/runtime.go` utilise `debug/elf` (stdlib, aucune dépendance interne — les modules plugin ne peuvent importer que `sdk/langplugin`, jamais `internal/*`, vérifié par `internal/archtest`) pour marcher `PT_INTERP`/`DT_NEEDED`/`DT_RPATH`/`DT_RUNPATH` récursivement, y compris les modules d'extension C de la bibliothèque standard (`lib-dynload/*.so`) que `internal/oci`'s propre validateur de complétude ELF exige aussi. Distinction `$ORIGIN`-relatif vs recherche standard vérifiée à la main puis testée (`TestResolveSharedLibraryPrefersOriginRelativeOverStandardSearch`, `TestBuildSearchDirsExpandsOriginAndKeepsAbsoluteEntriesUnexpanded`) et contre un vrai ELF cross-compilé (`TestResolveRuntimeClosureAgainstARealCrossCompiledELF`).
* [x] Exposer une nouvelle sous-commande de plugin `runtime` — `plugins/lang-python/main.go` (`platform-factory-lang-python runtime --root DIR --image-root DIR`), même forme de verbe que `inspect`/`freeze`/`build-layer` déjà documentée (`docs/language-plugin-layers.md`).
* [x] Câbler une commande hôte explicite, jamais implicite pendant un build — `pf plugin provision-runtime --language LANGUAGE --image IMAGE@sha256:DIGEST` (`cmd/platform-factory/provisionruntime.go`), même discipline que `pf plugin load` : aucun accès réseau caché déclenché par `pf build` lui-même. Écrit `runtime`/`args`/`include` dans `pf.yaml` après validation par relecture réelle via `project.Load` (le chargeur que `pf build` utilise lui-même) — un ajout invalide n'écrase jamais le fichier réel. Testé (`TestAppendRuntimeToConfigProducesAValidLoadableConfig`, `TestAppendRuntimeToConfigLeavesFileUntouchedOnValidationFailure`).
* [x] Bout en bout, réellement vérifié : `pf init` → `pf plugin provision-runtime` → `pf freeze` → `pf build` → `pf verify` → `pf launch` — image Python construite depuis un `python:3.12-slim` réellement pull, exécutée via Docker réel, affichant `hello from pf mvp`. Non un test automatisé (dépend du vrai Docker Hub) mais une preuve réelle, répétée après chaque correction.

**Trois bugs réels trouvés et corrigés en `internal/rootfs` pendant cette
vérification (tous les tests existants revérifiés après coup, aucune
régression) : une entrée racine `"./"` que BuildKit émet couramment était
refusée à tort (`isRootSelfEntry`); une cible de symlink absolue
(`/usr/bin/mawk`, motif Debian `update-alternatives` réel) était rejetée
plutôt que réécrite en forme relative à l'arbre, sûre et équivalente
(`validateSymlinkTarget`); `os.Chtimes` sur un symlink pendant la
normalisation d'empreinte du répertoire suivait la cible et échouait sur un
symlink cassé (motif réel dans une image Debian slim) — remplacé par un
skip explicite des symlinks, sans affaiblir la garantie de digest
déterministe puisque l'empreinte ne dépend jamais du mtime. Un
faux-positif réel du détecteur de secrets (`internal/layout.
containsSecretMarker`) a aussi été corrigé : `password=None`/
`password=password`, omniprésents dans toute bibliothèque standard réelle
gérant l'authentification, étaient signalés comme fuite; désormais seule
une valeur non-triviale après le marqueur est signalée, testé contre les
12 correspondances réelles trouvées dans la bibliothèque standard Python
elle-même (`TestContainsSecretMarkerAcceptsRealStandardLibraryPatterns`)
et contre de vrais motifs de fuite (`TestContainsSecretMarkerStillRejectsRealSecrets`).**

Explicitement hors de portée pour cette passe : seul Python. `node`/`ruby`/
`php`/`java`/`dotnet` peuvent suivre le même patron plus tard, mais
java/dotnet en particulier ont des conventions de chargement différentes
(JVM/CLR) qui ne doivent pas être supposées être une extension triviale
sans vérification propre.

---

# v6.5 — `pf publish`

## Contrat utilisateur

```bash
pf publish <target>
```

Exemples :

```bash
pf publish registry
pf publish podman
pf publish docker
pf publish kubernetes
pf publish production
```

Options principales :

```bash
pf publish --target registry
pf publish --target podman
pf publish --target docker
pf publish --target kubernetes
pf publish --push-only
pf publish --deploy-only
pf publish --dry-run
pf publish --wait
```

## Séparation des opérations

**Réaudité et prolongé le 13 août 2026 : `--push-only` et `--deploy-only`
sont désormais des contrats explicites et testés; `--target` et `--wait`
restent absents. Les deux opérations demeurent également disponibles comme
commandes de premier niveau indépendantes,
`pf publish [OPTIONS] [LAYOUT] IMAGE` (artefact seulement : push + SBOM +
signature + provenance + politique + déplacement de tag,
`cmd/platform-factory/lifecycle.go:135` `runPublish`) et `pf deploy
[OPTIONS] IMAGE@sha256:...` (Kubernetes seulement, digest imposé,
`lifecycle.go:508` `runDeploy`). Les cases ci-dessous sont jugées sur ce
concept réel, pas sur la syntaxe du contrat.**

* [x] Séparer conceptuellement la publication d’artefact et le déploiement — `runPublish` (push registre + SBOM/signature/provenance/politique + tag) et `runDeploy` (`kubectl apply`/rollout, jamais de push) sont deux fonctions/flag-sets entièrement indépendants, routés séparément (`cmd/platform-factory/main.go:125-133`), testés indépendamment (`TestRunPublishExecutesInOrderAndReportsFailure`, `TestRunDeployAndRollbackCommands`) et ensemble via le vrai CLI (`TestTopLevelDispatchCoversRemainingCommands`).
* [x] Permettre `--push-only` — flag explicite de `runPublish`, identique au comportement sûr par défaut (aucun déploiement), incompatible avec `--deploy-only`; exercé par `TestRunPublishDryRunIncludesSupplyChainOperations`.
* [x] Permettre `--deploy-only` — `pf publish --deploy-only` délègue au chemin `runDeploy` sans accepter d'IMAGE manuelle et consomme exclusivement `.platform-factory/published.json`; testé depuis le bundle projet complet.
* [x] Refuser `--deploy-only` lorsque le digest distant attendu est absent — le mode charge un état publié strict et cohérent puis appelle le client Registry natif `GetManifest` par digest (auth Basic/Bearer disponible), qui re-hashe le corps reçu; absence, erreur d'authentification ou digest incohérent arrêtent le déploiement avant Kubernetes. Testé dans `TestRunPublishDiscoversCompleteProjectReleaseBundle`, y compris `manifest not found`.
* [x] Déployer uniquement par digest immutable — `runDeploy` rejette tout tag non ancré par digest (`lifecycle.go:546-550`, `validDigestReference`), testé par `TestRunDeployDryRunEmitsHardenedManifest` (rejette `example/api:latest`, code 2) et `TestLifecycleRequiresConfirmationAndValidNames` (table de digests invalides).
* [x] Ne pas déplacer un tag après un refus de politique — dans `runPublish`, la décision de politique (`lifecycle.go:316-331`) est évaluée avant l'unique appel à `tagOCI`, rendant la séquence "refus puis déplacement" structurellement impossible; testé par `TestRunPublishAppliesPolicyDecision` (code 1, refus) et `TestRunPublishSurfacesArtifactPushFailure` (stub `tagOCI` avec `t.Fatal` si jamais appelé). Garde équivalente côté `runDeploy` (`lifecycle.go:551-562`), testée par `TestRunDeployAppliesPolicyDecision` (stub `execute` avec `t.Fatal` si `kubectl` est invoqué malgré un refus).
* [x] Produire un plan complet avant toute mutation — `pf publish --dry-run` vérifie désormais le bundle, évalue et affiche le verdict de politique lié au digest, énumère push/SBOM/signature/provenance et annonce explicitement le déplacement du tag seulement après preuves et politique; `pf deploy --dry-run` imprime le manifeste complet. Couvert par `TestRunPublishDiscoversCompleteProjectReleaseBundle` et `TestRunPublishDryRunIncludesSupplyChainOperations`.

---

# v6.6 — Publication Registry

* [x] Utiliser le client Registry OCI natif — `internal/registry.Client`, câblé directement par `runPublish`; aucun shell Docker/cosign dans ce chemin. Testé par `TestPushLayoutUploadsBlobsBeforeDigestAndTag` et les tests lifecycle.
* [x] Supporter Basic — `Client.newRequest` applique Basic avant challenge; vérifié par `TestAuthenticatedRequestIsReplayedAndRetryFailuresSurface`. Nuance (réaudit du 13 août 2026) : ce test couvre la requête d'échange de token, pas la requête Registry elle-même, et un challenge `WWW-Authenticate: Basic` renvoyé par le Registry est explicitement rejeté (`TestBearerAuthenticationFailsClosed`) — Basic n'est donc supporté que préemptivement, jamais sur challenge.
* [x] Supporter Bearer — challenge RFC, échange de token, cache et replay dans `authorize`/`doURL`; tests positifs et fail-closed (`TestClientCompletesBearerAuthenticationChallenge`, `TestBearerAuthenticationFailsClosed`).
* [x] Reprendre les uploads — session atomique persistée par digest et reprise par Range, y compris entre deux instances de client (`TestUploadBlobResumesAcrossClientProcesses`).
* [x] Réconcilier l’offset avec le Registry — GET de session après PATCH ambigu, validation de l'intervalle et refus des Range impossibles; tests `TestUploadBlobReconcilesPartialPatchAndRejectsImpossibleOffsets` et `TestUploadOffsetRejectsMalformedOrUnprovenState`.
* [x] Supporter le montage cross-repository — `mount`/`from` validés, succès 201 et fallback upload sur 202, tests dédiés `TestUploadBlobUsesCrossRepositoryMount`/`FallsBackToNormalUploadWhenMountIsNotHonored`.
* [x] Vérifier chaque blob distant — avant manifeste/tag, `pushLayout` re-hashe chaque blob local, puis relit chaque blob distant (déjà présent ou fraîchement uploadé) en streaming borné à la taille exacte et vérifie taille+SHA-256 ; troncature/altération bloquent tout PUT de manifeste/tag, testé.
* [x] Publier par digest avant de déplacer les tags — API `PushLayoutByDigest` puis `TagLayout`, ordre asserté dans `TestPushLayoutUploadsBlobsBeforeDigestAndTag`.
* [x] Publier la SBOM comme artefact lié — `nativePublicationArtifacts` + `PushArtifact` OCI 1.1 avec `subject` digesté, testé dans lifecycle et client Registry.
* [x] Publier la provenance comme artefact lié — provenance brute ou SLSA depuis journal, liée au même sujet par `PushArtifact`; tests `TestNativePublicationArtifactsJournalProvenance` et dry-run.
* [x] Publier les signatures comme artefacts liés — enveloppe DSSE/Ed25519 sur `{digest,reference}`, artifact OCI lié, vérifiée par les tests lifecycle/verify-release.
* [ ] Publier les attestations comme artefacts liés — la provenance signée DSSE/in-toto est liée, mais il manque encore une surface générique pour une collection d'attestations externes validées.
* [x] Vérifier le digest installé — après le PUT par digest, `pushLayout` exécute désormais un GET par digest, re-hashe la réponse et compare les octets avant tout tag; `TestPushLayoutRefusesUnverifiableInstalledManifestBeforeTag` prouve qu'une réponse altérée bloque le tag.
* [x] Nettoyer les sessions persistées — succès et sessions invalides sont supprimés, et `Client.CleanupSessions` balaie maintenant avant publication les checkpoints propriétaires abandonnés depuis 7 jours, sans suivre de symlink ni toucher les fichiers étrangers; testé par `TestCleanupSessionsRemovesOnlyAbandonedOwnedCheckpoints`.
* [ ] Reprendre correctement après crash — reprise inter-process du blob prouvée, mais l'opération globale publish marquée `Failed` n'a pas encore de protocole de réconciliation transactionnelle complet.
* [x] Refuser toute mise à jour de tag si une preuve échoue — policy preflight avant upload, puis toutes les preuves avant `TagLayout`; tests de refus de politique et d'échec artifact avec tag interdit.

## Compatibilité Registry

* [ ] Tester OCI Distribution standard.
* [ ] Tester GHCR.
* [ ] Tester Harbor.
* [ ] Tester Artifactory.
* [ ] Tester ECR.
* [x] Tester les Registries limitant le montage cross-repository — `TestUploadBlobFallsBackToNormalUploadWhenMountIsNotHonored` (`internal/registry/client_test.go`) couvre explicitement un Registry qui accepte `mount`/`from` sans erreur mais ne monte pas réellement le blob (202 + Location au lieu de 201), et vérifie le repli sur un upload normal.
* [x] Tester les réponses Range incohérentes — syntaxe malformée, offset hors chunk, recul et dépassement couverts par les tests `security_boundaries_test.go` et `TestUploadBlobRejectsInconsistentRangeDuringReconciliation`.
* [x] Tester les interruptions réseau — `TestManifestAndBlobTransportFailuresRemainFailures` (erreurs de transport sur GET manifeste/blob et propagation `context.Canceled`), `TestClientTransportAndTokenFailuresAreActionable`, `TestUploadBlobDoesNotHideSourceOrReconciliationErrors` (`internal/registry`).
* [x] Tester les blobs déjà présents — le test Registry réutilise le même layout après un premier push, prouve `Blobs: 0` et compte les événements pour garantir qu'aucun POST/PATCH/PUT de blob supplémentaire n'a lieu ; seul le manifeste par digest est réinstallé/vérifié.
* [ ] Documenter les extensions propres aux fournisseurs.

---

# v6.7 — Déploiement Podman

## Conteneur standard

* [x] Importer silencieusement le layout si nécessaire — `--layout`/détection automatique d'un layout local, `prepareContainerImage` (`cmd/platform-factory/main.go:530-537`).
* [x] Déployer avec le runtime standard par défaut — `--runtime` par défaut `docker` (`main.go:454`), aucun runtime spécial requis pour un conteneur ordinaire.
* [x] Supporter plusieurs ports — `--publish`/`--port`/`-p` répétables (`main.go:462-465`).
* [x] Supporter volumes et environnement — `--volume`/`-v` (`HOST:CONTAINER[:OPTIONS]`) et `--env`/`-e` (`NAME=VALUE` ou `NAME` nu) ajoutés à `runContainer` (`cmd/platform-factory/main.go`), répétables, validés (`validVolumeSpec`/`validEnvSpec`), transmis tels quels au moteur choisi (la même sémantique que `docker run -v/-e`) ; hérité automatiquement par `platform-factory launch --isolation=container`, qui délègue à `runContainer`. Testé (`TestRunContainerVolumesAndEnv`, cas rejetés dans `TestRunContainerRejectsUnsafeOrInvalidOptions`).
* [x] Relayer stdin, stdout et stderr — `execute(*runtimeName, runtimeArgs, os.Stdin, stdout, stderr)` (`main.go:558`), relais direct.
* [x] Relayer les signaux — `--init` (`main.go:539`) plus le comportement standard de `docker run`/`podman run` au premier plan.
* [x] Propager le code de sortie — `exitErr.ExitCode()` (`main.go:561-562`).
* [x] Permettre `ps`, `logs`, `inspect`, `stop` et `rm` — conteneur standard non enveloppé, géré nativement par le moteur choisi ; aucune implémentation supplémentaire requise.

## MicroVM secure-oci

* [x] Installer `secure-oci-runtime` — `scripts/microvm/install-podman-runtime.sh` construit `platform-factory-runtime` et l'enregistre comme runtime Podman nommé via un drop-in `containers.conf.d`.
* [x] Sélectionner le runtime par workload — le drop-in enregistre `platform-factory`/`platform-factory-runtime` comme runtimes nommés ; sélection explicite par conteneur via `podman run --runtime=platform-factory`, jamais un remplacement global du runtime par défaut.
* [x] Faire représenter la vraie MicroVM dans `podman ps` — prouvé par le cycle E2E réel : `tests/microvm/test-podman-kvm.sh` interroge `podman ps --filter ... --format json` et `podman inspect --format '{{.State.Status}}'`, et vérifie l'état réel (`running` puis `exited`) du vrai superviseur MicroVM.
* [x] Utiliser le superviseur VMM unique — un seul processus superviseur par conteneur (`internal/ociruntime.LaunchSupervisor`), partagé entre `create`/`start`/`kill`/`delete`/`wait` via le socket de contrôle ; aucune duplication.
* [x] Ne créer aucun conteneur proxy — le superviseur est le processus de premier niveau que Podman/conmon suit directement ; rien ne l'encapsule dans un second conteneur.
* [x] Finaliser les flags Podman et conmon — `--bundle`/`--root`/`--log`/`--log-format`/`--pid-file`/`--force` acceptés (`cmd/platform-factory-runtime/main.go`), exercés pour de vrai par le cycle E2E via un vrai Podman/conmon.
* [x] Implémenter `create` — `cmd/platform-factory-runtime/main.go:136`, exercé par le cycle E2E réel `tests/microvm/test-podman-kvm.sh`.
* [x] Implémenter `start` — `cmd/platform-factory-runtime/main.go:162`, idem.
* [x] Implémenter `state` — `cmd/platform-factory-runtime/main.go:149`, idem (inspect).
* [x] Implémenter `kill` — `cmd/platform-factory-runtime/main.go:165`, idem (stop).
* [x] Implémenter `delete` — `cmd/platform-factory-runtime/main.go:159`, idem (rm).
* [x] Implémenter `wait` — `cmd/platform-factory-runtime/main.go:175-176,256-274`, testé (`TestRunWaitRejectsMissingContainer`, `TestRunWaitReportsExitAfterCrashReconciliation`).
* [x] Implémenter les logs persistants — `--log`/`--log-format` sont acceptés mais délibérément ignorés (`cmd/platform-factory-runtime/main.go:185-186`) : la sortie série du guest est déjà relayée sur le stdout hérité du superviseur (`internal/ociruntime/supervisor_linux.go:96,440`), donc capturée par le fichier de log persistant que conmon possède déjà pour tout runtime OCI — c'est le contrat standard (aucun runtime OCI, y compris runc, ne réimplémente son propre stockage de logs ; Podman/conmon en sont propriétaires). Prouvé pour de vrai par le cycle E2E : `tests/microvm/test-podman-kvm.sh:66-67,74` exécute `podman logs` et vérifie le contenu réel du workload invité. Réimplémenter un stockage de logs propre au projet dupliquerait ce que conmon fait déjà correctement — non fait, par simplicité.
* [ ] Relayer exactement stdin, stdout et stderr.
* [ ] Relayer les signaux jusqu’au guest.
* [ ] Propager exactement le code de sortie invité.
* [x] Remplacer le PID réutilisable par pidfd — `internal/ociruntime/runtime.go`: `State.PIDStartTicks` + `openVerifiedPidfd`/`processStartTicks` lient chaque vérification et chaque signal (y compris le kill forcé de `Delete`, via `unix.PidfdSendSignal`) à l'instance de processus exacte plutôt qu'au seul numéro de PID. Testé pour de vrai sur Linux réel (non émulé, arm64) : `TestProcessAliveRejectsReusedPID` simule un PID réutilisé et `TestDeleteForceNeverSignalsMismatchedStartTicksProcess` prouve qu'un processus non correspondant n'est jamais signalé.
* [x] Remplacer le marqueur `.start` par un socket Unix READY/ACK — déjà fait avant ce passage : poignée de main pipe-based `"READY\n"` plus un socket de contrôle Unix authentifié pour start/signal (`internal/ociruntime/supervisor_linux.go`).
* [ ] Nettoyer les ressources après crash — partiellement couvert : `TestDeadSupervisorCleansCommandSocket` (socket de contrôle), tests pidfd ci-dessus (jamais signaler le mauvais processus) ; pas de test dédié couvrant les trois items suivants explicitement.
* [ ] Vérifier l’absence de PID orphelin — pas de test dédié.
* [ ] Vérifier l’absence de descripteur KVM orphelin — pas de test dédié.
* [ ] Vérifier l’absence d’état runtime orphelin — pas de test dédié.

---

# v6.8 — Déploiement Docker et containerd

## Shim containerd

* [x] Implémenter un shim containerd v2 — Sandbox+Task TTRPC réels et testés (`plugins/containerd/cmd/platform-factory-shim/{sandbox_service.go,task_service.go,manager.go,plugin.go}`), documenté dans `docs/containerd-kubernetes.md`.
* [ ] Partager le superviseur MicroVM existant.
* [ ] Partager l’identité du workload.
* [ ] Partager le state store.
* [ ] Ne pas créer une seconde source de vérité.
* [ ] Implémenter create/start/state/kill/delete.
* [ ] Implémenter exec lorsque pris en charge.
* [ ] Relayer stdin, stdout et stderr.
* [ ] Relayer les signaux.
* [ ] Propager le code de sortie.
* [ ] Gérer les événements containerd.
* [ ] Gérer la reconnexion après redémarrage du daemon.
* [ ] Nettoyer après crash du shim.
* [ ] Nettoyer après crash du guest.
* [ ] Nettoyer après crash du VMM.

## Docker

**Nouveau ce passage** : `scripts/microvm/install-docker-runtime.sh` (fusionne `platform-factory`/`platform-factory-runtime` dans `.runtimes` de `/etc/docker/daemon.json` via `jq`, sans jamais toucher `default-runtime` ni le reste du fichier - sauvegarde horodatée créée avant modification, échec fermé si le fichier existant n'est pas un JSON valide). Testé pour de vrai (conteneur Linux/amd64 réel) sur trois cas : premier install (aucun `daemon.json` préexistant), fusion avec un `daemon.json` portant déjà d'autres réglages et un autre runtime (préservés), et refus propre d'un `daemon.json` corrompu. `tests/microvm/test-docker-kvm.sh` écrit, miroir de `test-podman-kvm.sh`, prêt pour CI - mais **non exécuté pour de vrai** : cela nécessite `/dev/kvm` réel, absent de ce bac à sable, comme pour la preuve Podman qui ne tourne que sur le matériel CI dédié. Ni le script ni le test n'ont été câblés dans un workflow CI par cette session - décision volontairement laissée à qui possède `ci-microvm.yml`.

* [x] Installer la configuration du runtime sans remplacer le runtime par défaut — `install-docker-runtime.sh`, testé (fusion préserve les réglages existants).
* [x] Permettre une sélection explicite du runtime — runtime nommé (`--runtime=platform-factory`), jamais `default-runtime`.
* [ ] Afficher la vraie charge MicroVM dans Docker — mécanisme attendu identique à Podman (même contrat CLI OCI), non prouvé en E2E réel (pas de `/dev/kvm` disponible ici).
* [ ] Faire fonctionner `docker ps`.
* [ ] Faire fonctionner `docker logs`.
* [ ] Faire fonctionner `docker inspect`.
* [ ] Faire fonctionner `docker stop`.
* [ ] Faire fonctionner `docker rm`.
* [ ] Faire fonctionner `docker wait`.
* [ ] Documenter les limites de sélection runtime selon la version de Docker — amorcé : `test-docker-kvm.sh` note explicitement que `--annotation` sur `docker run` n'est pas vérifié contre une matrice de versions Docker réelle.
* [ ] Tester le cycle complet sur un daemon réel — script prêt (`test-docker-kvm.sh`), jamais exécuté contre un vrai daemon/KVM.

## Nerdctl

* [ ] Supporter nerdctl via containerd.
* [ ] Faire fonctionner `nerdctl ps`.
* [ ] Faire fonctionner `nerdctl logs`.
* [ ] Faire fonctionner `nerdctl stop`.
* [ ] Faire fonctionner `nerdctl rm`.
* [ ] Tester le cycle de vie complet.

---

# v6.9 — Déploiement Kubernetes

## Runtime

* [x] Fournir une `RuntimeClass` secure-oci — `platform-factory-containerd runtimeclass` génère le manifeste, testé (`plugins/containerd/cmd/platform-factory-containerd/main_test.go`), documenté dans `docs/containerd-kubernetes.md`.
* [ ] Installer le shim containerd sur les nœuds compatibles.
* [ ] Détecter les capacités KVM, Hyper-V ou Virtualization.framework — le
  primitif existe et est réel : `internal/hypervisor.ProbeNative` détecte
  KVM (Linux, `kvm.ProbeNative`), Virtualization.framework (macOS,
  `hvf.ProbeNative`) et WHPX/Hyper-V (Windows, `whpx.ProbeNative`), câblé
  dans `pf doctor` (`internal/app/doctor/doctor.go`) et le chemin de
  lancement MicroVM (`cmd/platform-factory/microvm.go`,
  `microvm_native.go`). Mais c'est une détection **locale**, sur la
  machine qui exécute `pf` — aucun DaemonSet ni contrôleur ne l'exécute
  par nœud dans un cluster Kubernetes pour alimenter des labels, ce que
  cet item (sous "installer le shim sur les nœuds compatibles") suppose.
  Pas coché : le chemin produit pour la détection *par nœud de cluster*
  n'existe pas encore, seul le primitif qu'il réutiliserait existe.
* [x] Ajouter des labels de nœuds — `install-containerd-runtime.sh install --node NAME` ne pose `platform-factory.dev/runtime-platform-factory=ready` qu'après preuve que `/dev/kvm` est un périphérique caractère lisible/inscriptible; suppression symétrique au rollback.
* [x] Ajouter les tolérances nécessaires — `pf deploy --runtime-class platform-factory` ajoute ensemble le sélecteur du label compatible et la tolérance `NoSchedule` exacte; le chemin sans RuntimeClass reste inchangé. Générateur partagé et CLI testés.
* [ ] Fournir un installateur idempotent.
* [x] Fournir une procédure de rollback — `install-containerd-runtime.sh uninstall [--node NAME]` retire seulement les fichiers marqués comme possédés, restaure les originaux sauvegardés une seule fois, enlève label/taint et fonctionne même depuis un hôte devenu incompatible; procédure documentée.

## Génération des manifests

* [x] Générer un `Deployment` — `deploymentManifest` (`cmd/platform-factory/lifecycle.go`), workload par défaut de `pf deploy`.
* [x] Générer un `StatefulSet` — `pf deploy --workload statefulset`, service headless-identifiable par `serviceName`, replicas/sélecteur/pod durci et rollout status dédié; générateur déterministe partagé et CLI testés.
* [x] Générer un `DaemonSet` — `pf deploy --workload daemonset`, sélecteur/pod durci, Service associé et rollout status dédié; générateur déterministe partagé et CLI testés.
* [x] Générer un `Job` — `jobManifest`, sélectionné automatiquement quand le projet ne déclare aucun port.
* [x] Générer un `CronJob` — `pf deploy --workload cronjob --schedule '*/5 * * * *'`, `concurrencyPolicy: Forbid`, historiques bornés, Job/pod durci; horaire obligatoire, cinq champs numériques bornés, entrées injectées/multilignes refusées et tests CLI/générateur.
* [x] Générer un `Service` — `serviceManifest`, généré et appliqué avec le `Deployment` (jamais avec un `Job`) via `combinedManifest` (`List` Kubernetes standard), sélecteur assorti au label du pod. Testé (`TestRunDeployServiceWorkloadIncludesAMatchingService`).
* [x] Générer un `Ingress` — `pf deploy --ingress-host HOST [--ingress-path /PREFIX]`, API `networking.k8s.io/v1`, backend Service/port assorti; DNS/path stricts, incompatible avec Job/CronJob, rendu déterministe et entrées injectées refusées par tests CLI/générateur.
* [x] Générer les `PersistentVolumeClaim` — `--volume /MOUNT=SIZE` répétable crée un PVC `ReadWriteOnce`, le volume Pod et son mount pour tous les contrôleurs; chemins absolus sans traversée, tailles bornées syntaxiquement et doublons refusés.
* [x] Générer les `ConfigMap` — `--config KEY=VALUE` répétable crée une ConfigMap dédiée et des `configMapKeyRef`; aucune promotion implicite de `pf.yaml env` susceptible d'exposer un secret, clés dupliquées/hostiles refusées.
* [x] Générer les références aux `Secret` sans en copier les valeurs — `--secret-env ENV=SECRET/KEY` ne construit qu'un `secretKeyRef`; aucune valeur acceptée/lue/loguée/persistée, collision avec ConfigMap refusée et absence de valeur prouvée dans le manifeste CLI.
* [x] Générer la `RuntimeClass` — `pf deploy --runtime-class NAME` câble explicitement `runtimeClassName`, le node selector compatible et sa tolérance dans les `Deployment` et `Job`; nom hostile refusé, rendu CLI réel et générateur partagé testés. La ressource cluster `RuntimeClass` reste générée/installée par `platform-factory-containerd runtimeclass` afin de conserver la séparation opérateur/application.
* [x] Déployer uniquement par digest — `validDigestReference` refuse toute image non épinglée par `sha256` (`cmd/platform-factory/lifecycle.go`).
* [x] Ajouter les probes compatibles avec le guest — `readinessProbe`/`livenessProbe` en `tcpSocket` sur le port du conteneur (`tcpProbe`, `cmd/platform-factory/lifecycle.go`) : aucune hypothèse sur un endpoint HTTP, seulement que le port écoute. Testé (`TestRunDeployDeploymentHasTCPProbesOnTheContainerPort`).
* [x] Ajouter les ressources demandées — `--cpu-request`/`--memory-request` (défauts `100m`/`128Mi`), `resourceRequests` sur `Deployment` et `Job` (`cmd/platform-factory/lifecycle.go`). Testé (`TestRunDeployResourceRequests`).
* [x] Ajouter les politiques de sécurité — `runAsNonRoot`, `seccompProfile: RuntimeDefault`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, capacités Linux réduites à zéro, déjà présents dans `Deployment`/`Job`/`Service`.
* [x] Produire des manifests déterministes — `map[string]any` + `encoding/json` (ordre de clés stable), mêmes entrées → mêmes octets.

## Cycle de vie

* [ ] Faire représenter le vrai workload MicroVM dans Kubernetes.
* [ ] Relayer les logs.
* [ ] Relayer les signaux de terminaison.
* [ ] Propager le code de sortie.
* [ ] Supporter les redémarrages.
* [ ] Supporter la suppression forcée.
* [ ] Supporter le drainage de nœud.
* [ ] Supporter les timeouts de terminaison.
* [ ] Ne laisser aucune MicroVM après suppression du Pod.
* [ ] Ne laisser aucun port ou volume orphelin.

## Déploiements progressifs

* [x] Supporter rollout — `kubectl rollout status` après `apply` (`runDeploy`, `cmd/platform-factory/lifecycle.go`), testé.
* [x] Supporter rollback — `kubectl rollout undo` (`runRollback`), testé.
* [ ] Supporter blue/green.
* [ ] Supporter canary.
* [x] Vérifier les preuves avant admission — `--policy`/`--evidence` sur `pf deploy` (`evaluateDeploymentPolicy`, réutilise le même mécanisme que `pf publish`), refuse le déploiement avant tout `kubectl apply` si la politique le refuse. Testé (`TestRunDeployAppliesPolicyDecision`).
* [x] Bloquer le déploiement après refus de politique — même mécanisme, testé (aucun appel `kubectl` lorsque la politique refuse).
* [x] Relier le statut du déploiement au digest exact — `IMAGE` doit être épinglé par digest (`validDigestReference`), jamais un tag mutable ; c'est cet exact digest qui est écrit dans le manifeste appliqué.

---

# v6.10 — Réseau et stockage MicroVM

**Audité le 13 août 2026 : palier jamais audité, 0 case cochée sur 22 alors
que le dépôt contient de vrais pilotes virtio (`internal/hypervisor/kvm`)
et un relais TCP (`internal/microvm/forward`) bien testés. Preuve directe
fichier:ligne et nom de test pour chaque case. Nuance importante : la
plupart des tests des pilotes virtio réels sont protégés par des
build-tags Linux/KVM réels (`linux_virtio_*_kvm_test.go`, variables
d'environnement `PLATFORM_FACTORY_TEST_BZIMAGE`/`_INITRD`) et ne
s'exécutent ni sur macOS ni dans ce bac à sable — DONE signifie ici
"code réel et testé sur la plateforme cible", pas "vérifié dans cette
session".**

## Réseau

* [x] Implémenter un périphérique réseau natif minimal — pilote virtio-net MMIO complet, TX/RX sur un fd TAP déjà ouvert, sans QEMU/SLIRP (`internal/hypervisor/kvm/linux_virtio_net.go:57-292`; chemin natif équivalent côté HVF Apple dans `internal/hypervisor/hvf/vmm_darwin.go`), testé (`TestVirtioNetTransmitReachesTAP`, `TestVirtioNetReceiveDeliversFromTAP`, `TestVirtioNetConfigSpaceReportsMACAndLinkUp`, build-tag `linux && amd64`; réel noyau/KVM via `TestRunLinuxWithRealKVMVirtioNet`).
* [x] Supporter TAP lorsque disponible — `OpenTAP`/`AssignTAPAddress`/`ProbeTAPSupport` (sonde CAP_NET_ADMIN avant tentative, `internal/hypervisor/kvm/linux_tap_linux.go:98-213`) — mais aucun test n'exerce le vrai chemin `/dev/net/tun` : les tests unitaires substituent une paire de sockets `SOCK_DGRAM`, seul `TestMicroVMRunNativeKVMRealBoot` (`cmd/platform-factory/microvm_native_kvm_test.go:37`) touche le vrai TAP, et il exige root + KVM réel (`t.Skip` sinon).
* [ ] Supporter un mode rootless — `OpenTAP`/`ProbeTAPSupport` exigent `CAP_NET_ADMIN` sans condition; aucun backend réseau non privilégié (slirp/netstack userspace) n'existe.
* [x] Supporter TCP — `internal/microvm/forward/forward.go:34-115` (`Relay`, accept/dial/splice TCP), câblé dans `cmd/platform-factory/microvm_native_linux_amd64.go:141-155` et `microvm_native_darwin.go:120-144`; testé (`TestRelayEchoesBothDirections`, `TestRelayHTTPRoundTrip`) plus e2e réel `TestMicroVMRunNativeKVMRealBoot`.
* [ ] Supporter UDP — `microvm.Forward.Protocol` accepte `"udp"` en syntaxe (`internal/microvm/spec.go:69-70`) mais `cmd/platform-factory/microvm_native.go:48-52` rejette explicitement tout forward non-TCP avant de lancer le backend natif ("native backend only relays TCP forwards") — échec fermé, mais aucun relais UDP réel n'existe.
* [x] Supporter plusieurs ports — les deux implémentations `runNativeKVM` bouclent sur `forwards []networking.Forward`, une goroutine de relais par entrée (`microvm_native_linux_amd64.go:141-155`, `microvm_native_darwin.go:128-142`), testé (`TestNativeRunArgsAreStableAndPreserveForwards`, 2 forwards).
* [x] Supporter les redirections entrantes — même mécanisme que TCP/plusieurs ports (`forward.Relay` est un relais hôte→invité entrant).
* [ ] Supporter les connexions sortantes selon la politique — aucune politique configurable : sur Linux/KVM le lien TAP point-à-point n'a ni NAT ni route sortante (absence totale, pas de contrôle); sur macOS/HVF, `VZNATNetworkDeviceAttachment` est toujours attaché dès qu'un MAC est fourni (`internal/hypervisor/hvf/vmm_darwin.go:58-59`, toujours généré par `microvm_native_darwin.go:108-118`) — accès sortant complet et inconditionnel, sans moteur de politique.
* [ ] Fournir un DNS détenu par le projet — `internal/networking/dns.go:28-256` est un relais DNS réel, échec fermé, bien testé (`TestDNSForwarderRelaysMatchingQuery` etc.), mais son unique appelant est le bac à sable de `pf build` (`internal/executor/sandboxed.go`), jamais le réseau des invités MicroVM; `ProbeNative` HVF rapporte même `"dns": false` (`vmm_darwin.go:193`), et la ligne de commande de boot KVM ne fixe aucun serveur DNS.
* [ ] Isoler le réseau hôte par défaut — vrai sur Linux/KVM (lien TAP point-à-point isolé par construction, `169.254.100.0/30`), faux sur macOS/HVF où chaque invité obtient un accès Internet sortant via NAT inconditionnellement, que le réseau ait été demandé ou non (`microvm_native_darwin.go:108-118`).
* [ ] Nettoyer les interfaces après crash — propriété émergente (pas de code dédié) : `OpenTAP` n'appelle jamais `TUNSETPERSIST`, donc l'interface est non persistante par défaut et disparaît avec la table de fd du processus, y compris en cas de crash — mais rien ne le teste explicitement.
* [ ] Nettoyer les règles de redirection après crash — rien n'est persistant à nettoyer (`forward.Relay` est purement des sockets Go en mémoire, aucune règle iptables/pf) ; la récupération se fait via le teardown normal des fd à la mort du processus, mais aucun test ne simule un crash réel (`TestRelayDialFailureClosesConnectionWithoutCrashing` ne couvre qu'un échec de dial, pas un crash).

## Stockage

* [x] Implémenter le disque virtio minimal — pilote virtio-blk MMIO complet (IN/OUT/FLUSH/GET_ID, fonctionnalités RO/BLK_SIZE/FLUSH, `internal/hypervisor/kvm/linux_virtio_blk.go:43-204`), testé (`TestVirtioBlkReadWriteRoundTrip`, `TestVirtioBlkReadOnlyRejectsWrites`, `TestVirtioBlkRejectsBadCapacity`; réel noyau/KVM via `TestRunLinuxWithRealKVMVirtioBlk`).
* [ ] Supporter un rootfs en lecture seule — le flag `ReadOnly` du virtio-blk est réel et appliqué (`linux_virtio_blk.go:169-173`, renvoie `VIRTIO_BLK_S_IOERR` en écriture), mais le pipeline de boot MicroVM n'utilise jamais un rootfs porté par virtio-blk : les deux `runNativeKVM` construisent un rootfs cpio/initramfs inscriptible (`microvm_native_linux_amd64.go:81-97`); le disque RO n'est atteignable que comme disque générique unique via une annotation `ociruntime`, sans rapport avec le rootfs.
* [ ] Supporter les volumes en lecture-écriture — `internal/ociruntime/supervisor_linux.go:592-616` attache un unique périphérique bloc RW arbitraire via annotation, mais aucune abstraction "volume" (pas de correspondance source/cible) n'existe, et `cmd/microvm-init` ne monte jamais `/dev/vda` nulle part; `MachineSpec.Volumes` est inutilisé côté Linux et explicitement rejeté côté Darwin (`internal/hypervisor/hvf/vmm_darwin.go:359-361`, `"volumes": false` dans `ProbeNative`).
* [ ] Supporter les volumes temporaires — aucune abstraction tmpfs/éphémère liée à `MachineSpec.Volumes`; seuls des montages d'infrastructure fixes existent (`/dev/shm`, `/dev/mqueue`, `cmd/microvm-init/console_linux.go:62-77`), sans rapport avec un volume temporaire demandé par l'utilisateur.
* [ ] Vérifier les digests des volumes immuables — la vérification de digest existe uniquement pour les couches/config/manifeste OCI pendant la *construction* du rootfs (`internal/rootfs/rootfs.go:393-397`), jamais pour un "volume" monté/attaché.
* [x] Empêcher les traversées de chemins — `safeArchivePath`/`validateSymlinkTarget` (`internal/rootfs/rootfs.go:402-420`), appliqués pendant l'extraction dans un `os.Root` confiné (`:155-167`), testé (`TestConvertRejectsTraversalWithoutInstallingOutput`, `TestConvertSupportsSafeLinksAndRejectsEscapes`, `TestConvertRejectsBlobSymlink`).
* [x] Gérer les limites de taille — `extractionBudget`/`budgetReader` (`MaxBytes`, `MaxFiles`, `MaxFileBytes`, `internal/rootfs/rootfs.go:202-256`), testé (`TestConvertEnforcesExtractionBudgetsWithoutInstallingOutput`, `TestBudgetReaderEnforcesMaxBytes`, `TestBudgetReaderRejectsFurtherReadsOnceExhausted`).
* [ ] Gérer le flush et l’arrêt propre — `VIRTIO_BLK_T_FLUSH` → `backend.Sync()` est implémenté (`linux_virtio_blk.go:182-185`) et l'arrêt propre du périphérique réseau ferme le fd TAP et attend `rxDone` (`linux_virtio_net.go:107-112`), mais aucun test n'exerce spécifiquement le chemin FLUSH (absent de `linux_virtio_blk_test.go`); l'arrêt propre réseau n'est vérifié qu'implicitement par les tests qui se terminent sans erreur.
* [ ] Nettoyer les snapshots temporaires — aucun concept de COW/snapshot n'existe; `internal/vmdisk` (qcow2/vhd/vhdx/vmdk) identifie seulement des formats de disque legacy par inspection d'en-tête, sans jamais monter ni interpréter leur contenu (portée v6.2, pas v6.10).
* [ ] Tester les corruptions et interruptions d’entrée/sortie — bonne couverture côté construction de rootfs OCI (`TestConvertRejectsCorruptedLayerDigest`, `TestBudgetReaderPropagatesUnderlyingEOFOnceExhausted`), mais aucun test n'injecte d'erreur d'E/S ou de corruption sur le vrai chemin virtio-blk, même si `handleRequest` gère déjà les erreurs de backend (`linux_virtio_blk.go:161-181`, renvoie `VIRTIO_BLK_S_IOERR`).

---

# v6.11 — Agent invité

* [x] Implémenter un agent invité minimal détenu par le projet — `internal/guesttransport` + `cmd/microvm-init/guest_agent.go`.
* [x] Définir un protocole versionné — `Version = 1`, vérifié à la lecture.
* [x] Authentifier le canal hôte-invité — enveloppes HMAC-SHA256 authentifiées.
* [x] Transporter les commandes — `OpExec` (args/stdin), testé ; non le chemin d'exécution réel en production (voir note ci-dessus).
* [x] Transporter les signaux — `OpSignal`, câblé en production (`serveSignalCommands` → `agent.Signal`).
* [x] Transporter l’état — `OpState` (`agent.State`), désormais aussi utilisé en production par le heartbeat (voir ci-dessous).
* [x] Transporter stdout — `Response.Stdout`, testé ; la sortie réelle en production transite par la console série (COM1) capturée par conmon, pas par ce champ.
* [x] Transporter stderr — `Response.Stderr`, même nuance que stdout.
* [x] Transporter le code de sortie — `Response.ExitCode`, testé ; le code de sortie réel en production est capturé via la ligne de log COM1 de microvm-init, pas via ce champ.
* [x] Supporter l’arrêt propre — `OpShutdown`, testé ; non câblé en production (l'arrêt réel passe par le relais de signal + la détection COM1).
* [x] Supporter les heartbeats — `guesttransport.RunHeartbeat` (nouveau), sonde `OpState` périodiquement, câblé dans `internal/ociruntime/supervisor_linux.go` (goroutine liée au cycle de vie du superviseur). Testé avec `-race` sur Linux réel non émulé (détection et récupération, jamais un événement par sonde manquée).
* [x] Détecter un guest bloqué — même mécanisme : un seuil de sondes consécutives manquées (pas une seule, cf. « observé ≠ confirmé ») déclenche un log structuré (`observability.Warn`), jamais une action automatique (pas de kill/redémarrage forcé — observabilité seule, comme demandé).
* [x] Borner les messages — `MaxFrameSize` (1 MiB), `MaxArguments`, `MaxIOBytes` (768 KiB), appliqués.
* [x] Refuser les versions incompatibles — vérification de version à la lecture, testée.
* [x] Tester les messages malformés — `TestCodecRejectsTamperingReplayAndOversizedFrames`, `TestCodecRejectsWeakKeysAndUnknownEnvelopeFields`.
* [x] Tester les replays — numéros de séquence strictement croissants, rejet testé.
* [x] Tester la perte du canal — `TestAgentDeadlineAndCloseLifecycle` (fermeture, idempotence, échec propre des appels après fermeture).

---

# v6.12 — Observabilité

## Commandes

* [x] Ajouter `pf status` — tableau de bord projet non-mutant en texte ou JSON : initialisation, layout vérifié/digest, complétude des preuves, référence immuable publiée et prochaine action unique. Testé depuis un répertoire réellement vide (zéro écriture) et un projet initialisé (`status_test.go`).
* [x] Ajouter `pf logs` — consomme l'identité de déploiement persistée, sélectionne `job/` ou `deployment/`, borne `--tail` et supporte `--follow`, sans demander de nom Kubernetes brut; tests positifs et erreur guidée dans `observe_test.go`.
* [x] Ajouter `pf inspect` — sans argument, inspecte désormais le projet courant via le modèle JSON stable de `pf status` (build, preuves, publication, déploiement, prochaine action); avec un LAYOUT, conserve l'inspection OCI experte. Test top-level depuis un projet propre dans `status_test.go`.
* [x] Ajouter `pf events` — interroge uniquement les événements du workload persisté avec namespace, field-selector et ordre temporel; même test black-box d'arguments kubectl dans `observe_test.go`.
* [x] Ajouter `pf doctor` — service applicatif testable, sorties texte/JSON, scopes `build|publish|deploy`, et aucune correction appliquée implicitement (`internal/app/doctor`, `cmd/platform-factory/doctor.go`).
* [x] Ajouter `pf explain` — dérive le même état non-mutant que `status`, puis affiche exactement une prochaine commande et une justification adaptée (vide, initialisé, build incomplet/complet, publié, déployé). Testé depuis un répertoire vide dans `status_test.go`.
* [x] Ajouter `pf rollback` — la commande existante accepte désormais zéro argument dans un projet, charge l'identité de Deployment persistée, prévisualise puis exécute undo+wait; elle refuse explicitement les Jobs sans historique au lieu de simuler un rollback. Testé par `TestRollbackUsesPersistedServiceAndRejectsJob` et les tests lifecycle existants.

## Données observables

* [x] Journaux structurés — logger JSON natif (`internal/observability`) et événements OCI structurés via `cliObserver`; schéma et sortie JSON testés, notamment logs MicroVM et deploy.
* [x] Identifiant de trace de bout en bout — `commandContext` crée ou reprend `PLATFORM_FACTORY_TRACE_ID`, puis le propage aux builds, stages/plugins, publish/deploy et journaux; tests de conservation et génération.
* [x] Métriques de build — les builds expert (`--reports`) et projet écrivent atomiquement `reports/metrics.json` v1 après revérification du layout : trace ID, durée, plateformes, manifestes, blobs et verdict de succès ; tests sur les deux parcours réels.
* [x] Métriques de publication — `pf publish --reports DIR` (ou `.platform-factory/publication` automatiquement en projet) écrit atomiquement `metrics.json` v1 après succès : trace, durée, digest/référence immuables, nombre d'artefacts et confirmation du déplacement de tag ; dry-run sans écriture, testé.
* [x] Métriques de déploiement — `pf deploy --reports DIR` (ou `.platform-factory/deployment` en projet) écrit atomiquement `metrics.json` v1 après apply+rollout/wait réussis : trace, durée, digest, identité Kubernetes, workload et nombre d'opérations ; dry-run sans écriture, testé.
* [ ] Métriques VMM.
* [x] Événements de cycle de vie — `oci.Event` versionné par champs (phase, operation, composant, durée, trace) émis jusqu'à l'installation atomique; événements Kubernetes accessibles via l'identité persistée de `pf events`.
* [x] Codes de sortie — contrat CLI stabilisé et testé : 0 succès, 1 échec opérationnel, 2 usage/validation, y compris les nouveaux flags globaux et scopes doctor.
* [x] Raisons de décision de politique — `policy.Decision.Reasons` triées, persistées dans les rapports et affichées par publish/deploy en cas de refus.
* [x] Raisons de sélection container/MicroVM — modèle d'initialisation exige des raisons non vides, les sérialise et les affiche; deploy explique également la sélection Job/Service.
* [x] Diagnostics actionnables — erreurs principales portent une prochaine commande/correction; `pf doctor` structure détail et suggestion sans mutation, avec tests d'absence et d'indisponibilité runtime.
* [x] Redaction automatique des secrets — le logger central copie et nettoie avant hooks **et** JSON les champs directs/persistants/imbriqués dont les clés sont sensibles (password/token/secret/auth/credential/private key/cookie), ainsi que userinfo et paramètres sensibles d'URL, sans muter les valeurs de l'appelant ; test sentinelle de non-fuite. Les valeurs arbitraires sans contexte restent couvertes séparément par la redaction exacte de l'executor lorsqu'elles proviennent du secret resolver.

## `pf doctor`

* [x] Vérifier Git — résolution réelle sur `PATH`, avec chemin trouvé ou correction actionnable.
* [x] Vérifier l’accès Registry — `pf doctor publish --registry HOST` appelle réellement `/v2/` avec TLS, timeout, redirections refusées et credentials d'environnement optionnels ; sans cible, `registry-configured` reste explicitement un contrôle de configuration, pas une preuve d'accès.
* [x] Vérifier Docker — présence puis `docker info` borné par timeout ; daemon indisponible distingué du binaire absent.
* [x] Vérifier Podman — présence puis `podman info` borné, avec correction Podman machine proposée.
* [x] Vérifier containerd — présence de containerd et du client `ctr`, puis `ctr version` réel ; le précédent faux appel à `containerd version` est corrigé et testé.
* [x] Vérifier Kubernetes — présence de kubectl puis `cluster-info --request-timeout=3s`, limité au scope deploy.
* [x] Vérifier `/dev/kvm` — le probe Linux ouvre réellement `/dev/kvm`, négocie l'API KVM et rapporte séparément l'échec d'accès.
* [x] Vérifier les extensions KVM — succès uniquement après négociation des extensions requises ; détail et tests de backend explicites.
* [x] Vérifier Hyper-V — probe WHPX natif sous Windows ; ailleurs le diagnostic est explicitement `skipped`, jamais un faux échec.
* [x] Vérifier Virtualization.framework — `VZVirtualMachine.isSupported` réel sous macOS ; ailleurs diagnostic `skipped`.
* [x] Vérifier les permissions — le probe de capability bounding-set expose la capacité effective et sa correction sans mutation.
* [x] Vérifier les cgroups — probe réel du sandbox, raison d'indisponibilité conservée.
* [x] Vérifier les namespaces — probe réel du sandbox, raison d'indisponibilité conservée.
* [x] Vérifier les politiques — `--policy FILE` effectue un décodage JSON strict (champs inconnus et valeurs multiples refusés) puis appelle le moteur natif pour valider `api_version`; tests positifs et négatifs injectés.
* [x] Produire des corrections proposées sans les appliquer silencieusement — chaque échec applicable porte `suggestion`; `pf doctor` reste strictement non mutant et les plateformes non concernées sont marquées `skipped`.

---

# v6.13 — Déploiement distribué

* [ ] Relier `pf build` au control plane distribué.
* [ ] Relier les vrais stages pipeline aux leases.
* [ ] Persister l’état du scheduler.
* [ ] Séparer scheduler et control plane.
* [ ] Authentifier chaque rôle.
* [ ] Ajouter le fencing par incarnation.
* [ ] Ajouter l’annulation distante.
* [ ] Reprendre un build après perte d’un worker.
* [ ] Planifier selon plateforme.
* [ ] Planifier selon capacités.
* [ ] Planifier selon charge.
* [ ] Planifier selon localité du cache.
* [ ] Exécuter amd64 et arm64 en parallèle.
* [ ] Ajouter quotas.
* [ ] Ajouter priorités.
* [ ] Ajouter fairness.
* [ ] Ajouter limites par tenant.
* [ ] Répliquer le CAS.
* [ ] Vérifier chaque blob répliqué.
* [ ] Signer les résultats avec l’identité du worker.
* [ ] Rendre le journal append-only.
* [ ] Tester partitions, replay, duplication et corruption.

---

# v6.14 — Sécurité et stabilisation

## VMM

* [ ] Appliquer seccomp au VMM.
* [ ] Appliquer les namespaces.
* [ ] Appliquer les cgroups.
* [ ] Abandonner les privilèges.
* [x] Borner vCPU et mémoire — surfaces MicroVM alignées sur 64..65536 MiB et 1..256 vCPU ; backend KVM interne refuse toute valeur autre que 1 vCPU, parse/overflow refusés avant allocation. Tests hôte + test Linux de parsing.
* [x] Borner les périphériques — le superviseur expose au maximum un virtio-blk et un virtio-net explicitement demandés ; capacité bloc positive/multiple de 512 et TAP disponible exigés, aucune énumération arbitraire de périphériques hôte. Les chaînes/descripteurs virtio ont leurs propres bornes testées.
* [x] Protéger le state store — racine réelle 0700 ouverte via `os.Root`, IDs stricts, fichiers/locks 0600, taille ≤1 MiB, JSON strict sans champs/trailing, flock par ID, écriture temp+fsync+rename+fsync répertoire, sockets adressés sous le fd confiné ; corruptions testées sur Linux réel en conteneur.
* [x] Tester le crash du VMM — `TestDeadSupervisorCleansCommandSocket` et `TestPersistedReadDoesNotReconcileHostPID` exécutés sur Linux : PID mort réconcilié en `stopped`, code inconnu 255 horodaté, socket stale supprimé ; les tests pidfd anti-réutilisation existent mais `pidfd_open` reste indisponible sous l'émulation AppleHV utilisée ici.
* [ ] Tester le crash du guest.
* [x] Tester le timeout de boot — `LaunchSupervisor` borne READY à 5 s, tue l'enfant silencieux puis la lecture réconcilie l'état `stopped`; horloge injectable testée sur Linux réel à 50 ms (retour en ~80 ms, aucun PID vivant conservé).
* [x] Tester la récupération d’état — lecture hôte réconcilie un superviseur mort et persiste l'état terminal ; lecture interne au namespace conserve correctement le PID hôte invisible. Tests Linux réels ciblés passés.
* [x] Tester les noyaux et initramfs hostiles — kernel ≤256 MiB et `microvm-init` ≤64 MiB, Lstat régulier/non-symlink avant allocation, lecture limitée contre croissance concurrente et SHA-256 obligatoire ; surdimensionnement, digest altéré et symlink testés sur Linux réel.

## CLI et API

* [x] Stabiliser le schéma `platform-factory.yaml` — nom canonique produit `pf.yaml` (alias long toujours lu), version 1 publiée dans `schemas/pf-v1.schema.json`, fermée (`additionalProperties:false`), propriétés alignées automatiquement aux tags Go, empreinte gelée et fixtures produit positives/négatives.
* [x] Stabiliser le schéma `platform-factory.lock` — nom canonique produit `pf.lock`, v1 publiée dans `schemas/pf-lock-v1.schema.json`, champs stricts `version`/`git_commit`, taille et token bornés, empreinte gelée, versions future/ancienne/champs inconnus refusés par le vrai lecteur.
* [x] Publier une politique de compatibilité — `docs/api-compatibility.md` définit contrats versionnés, règles additive/enum/sécurité, fixtures gelées, versions projet et comportement face aux versions futures; relié au guide CLI et aux tests de compatibilité historiques.
* [x] Publier une politique de dépréciation — même politique : release note et au moins deux versions mineures de recouvrement, rupture stable uniquement via nouveau major; alias CLI dépréciés avertissent et restent fonctionnels, tests dispatch.
* [x] Fournir les migrations automatisées — `platform-factory project migrate [--write]` exécute le registre versionné `project.Migrate`, v0→v1 aujourd'hui, préserve commentaires/champs, explique chaque changement, est idempotent, valide avant remplacement atomique et refuse documents futurs/malformés/multiples/surdimensionnés; testé.
* [x] Fournir une suite de conformance publique — binaire autonome `platform-factory-conformance vectors [DIR]`, corpus embarqué positif/négatif et exécution depuis `/private/tmp` sans arbre source : 6/6 vert.
* [x] Fournir une suite de conformance des backends — `platform-factory-conformance backend [DIR]`, corpus embarqué vérifiant environnement isolé, code de sortie, refus réseau et capture stdout; exécuté de l'extérieur : 4/4 vert.
* [x] Fournir une suite de conformance des cibles de publication — `platform-factory-conformance publication [DIR]` embarque six vecteurs OCI Registry/Kubernetes positifs et hostiles; Registry normalise/refuse via le parseur produit, Kubernetes partage exactement le générateur CLI et fige les SHA-256 de manifests Service/Job digest-pinned et durcis. Exécuté hors dépôt 6/6; obligatoire dans `ci-quality.yml`. Les tests live Registry/Kind restent complémentaires.
* [ ] Garantir la compatibilité des formats de sortie machine — tests transversaux stricts empêchent désormais l'absence de l'enveloppe v1 et des clés historiques sur les parcours centraux; neuf fixtures historiques gelées couvrent build, detect, diff, doctor, pipeline-plan, publish, registry, status et verify; `pipeline plan` distingue explicitement `api_version` d'enveloppe et `pipeline_api_version` du document. La garantie reste ouverte jusqu'aux fixtures plugin/marketplace, deploy et chaque dernière sortie JSON publique.

## Audit externe

* [ ] Obtenir une revue sécurité indépendante.
* [ ] Auditer les parseurs de disque.
* [ ] Auditer le Registry.
* [ ] Auditer les plugins.
* [ ] Auditer le VMM.
* [ ] Auditer l’agent invité.
* [ ] Exécuter des tests de pénétration.
* [ ] Publier les risques résiduels.
* [ ] Publier les procédures de réponse aux incidents.

## Exploitation

* [ ] Publier des SLO.
* [ ] Publier les runbooks.
* [ ] Publier les procédures de rollback.
* [ ] Publier les procédures de récupération.
* [ ] Tester l’installation par un opérateur indépendant.
* [ ] Tester le rollback par un opérateur indépendant.
* [ ] Tester une montée de version sans perte d’état.
* [ ] Tester une montée de version sans perte de cache.
* [ ] Tester la compatibilité avec des workloads existants.

---

# Critères de sortie du Graal

## Parcours projet moderne

Le scénario suivant doit fonctionner sans édition manuelle :

```bash
pf init ./application
pf build
pf publish kubernetes
```

Le système doit :

* [ ] détecter l’écosystème ;
* [ ] produire un plan explicable ;
* [ ] construire un OCI reproductible ;
* [ ] produire SBOM, provenance et signatures ;
* [ ] publier par digest ;
* [ ] générer les manifests ;
* [ ] déployer la charge ;
* [ ] exposer logs, état et code de sortie ;
* [ ] permettre rollout et rollback.

## Parcours legacy

Le scénario suivant doit fonctionner sans modification du disque source :

```bash
pf init ./legacy-server.qcow2
pf build
pf publish kubernetes
```

Le système doit :

* [ ] identifier le format de disque ;
* [ ] analyser partitions et filesystems ;
* [ ] identifier le système d’exploitation ;
* [ ] inventorier services et dépendances ;
* [ ] séparer application et données ;
* [ ] choisir container, MicroVM ou encapsulation ;
* [ ] justifier cette décision ;
* [ ] produire un artefact reproductible ;
* [ ] publier les preuves ;
* [ ] déployer avec le runtime approprié ;
* [ ] administrer honnêtement le véritable workload.

## Parcours multi-runtime

Le même artefact doit pouvoir être utilisé selon la cible :

```bash
pf publish podman
pf publish docker
pf publish kubernetes
```

Pour une charge MicroVM :

* [ ] chaque moteur doit afficher la vraie MicroVM ;
* [ ] chaque moteur doit utiliser la même identité ;
* [ ] chaque moteur doit utiliser le même superviseur ;
* [ ] aucun moteur ne doit utiliser de conteneur proxy ;
* [ ] `ps`, `logs`, `inspect`, `stop`, `wait` et `rm` doivent fonctionner ;
* [ ] signaux et codes de sortie doivent être exacts ;
* [ ] aucune ressource ne doit rester après suppression.

## Résilience

* [ ] Un crash du builder ne laisse aucun blob partiel installé.
* [ ] Un crash du Registry ne déplace aucun tag prématurément.
* [ ] Un crash du runtime ne laisse aucune MicroVM orpheline.
* [ ] Un crash du guest est visible par la plateforme.
* [ ] Un crash du worker permet la reprise du build.
* [ ] Une partition réseau ne provoque ni double publication ni double completion.
* [ ] Une image altérée est refusée.
* [ ] Une preuve ne correspondant pas au digest est refusée.
* [ ] Une source legacy malformée ne compromet pas l’hôte.

---

# Définition de « terminé »

Une case Graal ne peut être cochée que si :

* [ ] l’implémentation existe dans le dépôt ;
* [ ] le chemin est accessible via `platform-factory` ou `pf` ;
* [ ] les entrées non fiables sont validées ;
* [ ] des tests positifs existent ;
* [ ] des tests négatifs existent ;
* [ ] les limites sont documentées ;
* [ ] les risques résiduels sont documentés ;
* [ ] la CI exécute le chemin réel ;
* [ ] aucune commande externe interdite ne fournit la capacité ;
* [ ] les preuves sont liées au SHA testé ;
* [ ] le comportement est couvert par la conformance publique ;
* [ ] le rollback ou nettoyage est testé lorsqu’une mutation est impliquée.

---

# Ordre d’exécution recommandé

## Priorité 0 — Fermer v4

* [x] Finaliser Podman E2E — cycle create→start→log→stop→rm réel sur KVM (`tests/microvm/test-podman-kvm.sh`), CI sur matériel réel (`.github/workflows/ci-microvm.yml`).
* [x] Remplacer PID et marqueur `.start` — marqueur déjà remplacé par une poignée de main socket Unix READY/ACK (`internal/ociruntime/supervisor_linux.go`); PID réutilisable désormais lié à l'instance exacte du processus via pidfd + ticks de démarrage `/proc/<pid>/stat` (`internal/ociruntime/runtime.go`: `State.PIDStartTicks`, `openVerifiedPidfd`, `processStartTicks`), y compris pour le kill forcé de `Delete` (`unix.PidfdSendSignal`, jamais un `kill(pid,…)` brut). Testé pour de vrai (non émulé) sur Linux/arm64 réel : `TestSetSupervisorRecordsRealStartTicks`, `TestProcessAliveRejectsReusedPID`, `TestDeleteForceNeverSignalsMismatchedStartTicksProcess`.
* [x] Implémenter l'agent invité — protocole versionné, authentifié HMAC, anti-rejeu et testé, câblé (`internal/guesttransport`, `cmd/microvm-init/guest_agent.go`), désormais avec heartbeat + détection de guest bloqué (`RunHeartbeat`, câblé dans `internal/ociruntime/supervisor_linux.go`) ; `Exec`/`Shutdown` restent des capacités du protocole testées mais non le chemin réel en production (le workload est injecté dans le PID 1 de l'initramfs, l'arrêt passe par le relais de signal + détection COM1) — voir notes v6.11.
* [ ] Implémenter réseau et stockage virtio minimaux — TAP, DNS projet, épinglage de digests et confinement de chemins réels et testés (`internal/ociruntime/supervisor_linux.go`, `internal/networking/dns.go`); mais un seul volume virtio-blk par conteneur (pas de volumes multiples) et redirections TCP uniquement (pas UDP) — voir notes v6.10.
* [ ] Relayer exactement entrées, sorties, signaux et codes de sortie — sorties, signaux et code de sortie relayés réellement et testés; **stdin non relayé** (COM1 est documenté comme sortie-diagnostic uniquement, COM2/guest-transport ne porte que des signaux en production) — voir notes v6.7/v6.11.
* [x] Remplacer le chemin QEMU de production sur Linux — déjà vrai pour le chemin de production réel (Podman/containerd/Kubernetes passent tous par `internal/ociruntime`, qui n'invoque jamais QEMU); le fallback automatique de l'outil autonome `platform-factory microvm run/start` vers QEMU, lui, se faisait silencieusement selon la seule éligibilité KVM — corrigé par `--require-native` (`cmd/platform-factory/microvm.go`), qui refuse explicitement ce fallback plutôt que de le déclencher sans confirmation, conformément au principe non négociable correspondant. Testé : `TestRunMicroVMRequireNativeRefusesQEMUFallback`.
* [x] Ajouter le shim containerd v2 — Sandbox+Task TTRPC réels et testés (`plugins/containerd/cmd/platform-factory-shim`).
* [x] Ajouter la RuntimeClass Kubernetes — `platform-factory-containerd runtimeclass`, testé (`plugins/containerd/cmd/platform-factory-containerd`).

## Priorité 1 — Façade Platform Factory

* [x] Créer `platform-factory` — `cmd/platform-factory/main.go`, dispatcher complet (init/build/project/plan/freeze/publish/deploy/rollback/run/import/microvm/launch).
* [x] Créer l'alias `pf` — symlink/copie créé par les deux installateurs (`cmd/platform-factory-installer/main.go`, `scripts/local/install.sh`), testé.
* [x] Implémenter `pf init` pour les projets modernes — `cmd/platform-factory/init.go` (`runInit`) : détection via plugins langage (`internal/detect`), plan/exécution/rollback via `internal/app/projectinit`, écrit `pf.yaml`/`pf.lock`, migre les configs legacy. `go test ./cmd/platform-factory/... ./internal/detect/... ./internal/app/projectinit/...` passe intégralement (vérifié directement le 12 août 2026, y compris `cmd/platform-factory-plugin-languages` qui échouait lors d'un passage précédent de ce même jour — corrigé entre-temps par le travail en cours sur cette zone).
* [x] Relier `pf build` au moteur existant — dispatch vers `internal/oci.Build` via `cmd/platform-factory/project.go` (projet configuré) et `cmd/platform-factory/main.go` (build direct).
* [x] Relier `pf publish` au Registry et aux runtimes existants — `cmd/platform-factory/lifecycle.go`'s `runPublish` : `internal/registry`, `internal/signing`, `internal/attestation`, `internal/provenance`, `internal/policy`, journal d'opérations natif.
* [x] Stabiliser `platform-factory.yaml` — le fichier canonique est `pf.yaml` (`platform-factory.yaml` reste un alias lisible) : décodage YAML strict et borné, version v1, rejet des versions futures et migration automatisée dans `internal/project/config.go`/`migrate.go`. Politique de compatibilité et de changement de version publiée dans `docs/api-compatibility.md`, avec tests positifs et négatifs.
* [x] Stabiliser `platform-factory.lock` — le fichier canonique est `pf.lock`. Son contrat v1 public est dans `internal/project/lock.go` : lecture JSON stricte et bornée, rejet des champs inconnus/contenu multiple/version future/pin invalide/symlink ; `project.Discover` valide tout lock adjacent avant consommation du projet. `projectinit` écrit ce même type/version. Tests : `TestLoadLockStrictlyLoadsCurrentSchema`, `TestLoadLockRejectsUntrustedInput`, `TestDiscoverValidatesAdjacentLock`.

## Priorité 2 — Import legacy en inventaire

**Contrairement à Priorité 0/1, ce n'est pas une simple correction de cases
obsolètes : ce palier est réellement peu avancé.** `internal/vmdisk` est
réel, borné et lecture-seule, mais explicitement limité à l'identification
de format et à la sélection du disque de boot — il ne monte, ne parse et
n'interprète jamais un système de fichiers ("It never mounts, loop-attaches,
or interprets partition/filesystem content.", `internal/vmdisk/vmdisk.go`).
Aucun lecteur ext2/3/4, XFS, Btrfs, FAT ou NTFS n'existe dans le dépôt
(recherche exhaustive, zéro résultat) ; aucun code n'inventorie un OS, des
services, des utilisateurs ou des ports depuis un disque analysé. Écrire ces
lecteurs pour de vrai (bornés, testés contre des images tronquées/
cycliques/malformées, contre des entrées adverses) est un chantier
pluri-session à part entière, pas quelque chose à improviser en une passe
autonome — non entamé ici, volontairement.

* [x] Détecter les formats de disques — `vmdisk.Detect` identifie RAW, QCOW2, VMDK (binaire + descripteur texte), VHD (header et footer), VHDX et ISO9660 par inspection bornée d'en-tête/pied, échec fermé sur format non reconnu (`internal/vmdisk/vmdisk.go`).
* [ ] Lire partitions et filesystems en lecture seule — partitions : MBR et GPT réellement parsés en lecture seule et bornée (`internal/vmdisk/bootdisk.go`, `ScanBootPartition`/`scanGPT`), mais sans LVM, volumes chiffrés, partitions étendues ni cartographie stable des volumes. Systèmes de fichiers : aucun code (ext2/3/4/XFS/Btrfs/FAT/NTFS tous absents).
* [ ] Inventorier OS, services, utilisateurs, ports et données — non entamé (dépend de la lecture de systèmes de fichiers ci-dessus).
* [x] Produire un rapport de compatibilité — `platform-factory microvm inspect-legacy-disk` écrit `reports/discovery.json` et `discovery.txt` via `internal/vmdisk.BuildDiscoveryReport`, lie chaque disque à son SHA-256, expose ambiguïtés, limites et revue humaine. Les champs OS/services/données restent explicitement inconnus tant que la lecture filesystem n'existe pas ; tests positifs, ambigus et négatifs dans `internal/vmdisk/discovery_test.go` et `cmd/platform-factory/main_test.go`.
* [x] Ne réaliser aucune conversion automatique à ce stade — respecté : `run-legacy-disk` boote le disque via BIOS/OVMF sur un overlay qcow2 jetable sans jamais convertir ni réécrire le disque source (`docs/legacy-vm-disk-boot.md`).

## Priorité 3 — Conversion legacy vers OCI

* [ ] Extraire une application simple.
* [ ] Convertir son service principal.
* [ ] Construire un OCI reproductible.
* [ ] Vérifier son exécution en conteneur.
* [ ] Basculer vers MicroVM lorsque nécessaire.
* [ ] Ajouter un corpus public de VM de test.

## Priorité 4 — Déploiement multi-cible

**Contrairement à Priorité 0/1, ce palier n'est pas majoritairement des
cases obsolètes — chaque item ci-dessous reste réellement partiel ou non
entamé** (audité en détail le 12 août 2026, voir v6.7/v6.8/v6.9 pour le
détail ligne par ligne).

* [ ] Stabiliser Podman — create/start/state/kill/delete/wait réels et testés (voir v6.7 ci-dessus), mais logs persistants non implémentés (délégués à conmon) et les garanties anti-orphelin (PID/descripteur KVM/état runtime) ne sont que partiellement couvertes par des tests.
* [ ] Stabiliser Docker — seul un `docker run` générique existe pour des conteneurs ordinaires (`cmd/platform-factory/main.go`) ; aucun chemin spécifique ne fait apparaître une MicroVM dans `docker ps/logs/inspect/stop/rm/wait` (v6.8 "Docker", non entamé).
* [ ] Stabiliser containerd — le shim v2 lui-même est réel et testé (`plugins/containerd/cmd/platform-factory-shim`), mais le partage explicite de superviseur/identité/state-store avec les autres moteurs, `exec`, la gestion d'événements containerd et la reconnexion après redémarrage du daemon ne sont pas implémentés.
* [ ] Stabiliser Kubernetes — `kubectl apply`/`rollout status`/`rollout undo` réels avec idempotence par journal (`cmd/platform-factory/lifecycle.go`) ; `Deployment`+`Service`+`Job` générés (`StatefulSet`/`DaemonSet`/`CronJob`/`Ingress`/`PVC`/`ConfigMap`/référence `Secret`/`RuntimeClass` toujours non câblés dans `deploy`), et le cycle de vie MicroVM-spécifique (drainage de nœud, timeouts de terminaison, absence de MicroVM/port/volume orphelin) n'est pas implémenté.
* [ ] Ajouter rollout et rollback — rollout/rollback réels et testés, `--policy`/`--evidence` avant admission désormais câblés sur `pf deploy` ; seuls blue/green et canary restent non entamés.
* [x] Ajouter les suites de conformance multi-moteur — `.github/workflows/ci-launch.yml` applique une matrice unique Docker/Podman au même projet : plan sans mutation, launch réel, sortie applicative, freeze, OCI verify, reconstruction reproductible et multi-architecture. `.github/workflows/ci-pf-init-experience.yml` ajoute le parcours dossier vide `init→launch` obligatoire sur les deux moteurs (`PF_REQUIRE_REAL_RUNTIME=1`) ; `demo/validate.sh` porte les mêmes assertions localement. Kubernetes/containerd conservent leurs suites réelles dédiées (`tests/kind`, `tests/microvm/test-containerd-kvm.sh`) plutôt qu'une simulation commune.

## Priorité 5 — Production distribuée

**Audité en détail le 12 août 2026 : un stack de control plane distribué
réel existe déjà (`internal/control`, `cmd/platform-factory-control-plane`,
`cmd/platform-factory-worker`, `internal/quota`, `internal/cache`), avec
~90 tests couvrant baux, reap, redémarrage, partition réseau, rejeu,
corruption, et priorité multi-tenant. Un seul des 5 items ci-dessous est
entièrement fait ; les 4 autres restent réellement partiels, chacun
bloqué par une vraie décision d'architecture plutôt qu'un simple oubli.**

* [x] Persister le control plane — `internal/control/persistence.go` :
  `ControlPlane.Save`/`LoadControlPlane`, écriture atomique
  (`internal/atomicfile`), rejet fermé des instantanés corrompus/
  incohérents, migration du format v1→v3 testée
  (`TestLoadMigratesVersionOneCompletionIdentity`). Câblé pour de vrai,
  pas seulement testé en isolation : `cmd/platform-factory-control-plane/main.go:70-77`
  charge l'instantané au démarrage, `server.go:148,508` sauvegarde à
  chaque mutation et dans la boucle de reap périodique
  (`TestHTTPMutationPersistsLeaseForRestartRecovery`). Les enregistrements
  de workers sont délibérément non persistés (doc en commentaire) : après
  redémarrage, chaque worker se réenregistre, ce que `RegisterWorker`
  traite déjà comme une reprise de bail idempotente — pas un gap.
* [x] Relier les vrais builds aux workers — `cmd/platform-factory-worker/pipeline_executor.go` définit l'enveloppe stricte versionnée `platform-factory.dev/worker-pipeline/v1` (pipeline inline + workdir relatif confiné) et exécute ses vrais stages via `internal/pipeline.Scheduler` et `internal/executor`. Le worker exige désormais `-execution-root`; l'ancien simulateur n'est accessible qu'avec `-demo-simulate`. Payload borné, champs/version stricts, chemins absolus/traversants et workspace préexistant/symlink refusés. Tests réel+hostiles : `pipeline_executor_test.go`; contrat et limite des inputs worker-local documentés dans `docs/distributed-builds.md`.
* [x] Répliquer le CAS — topologie hub explicite : `platform-factory-control-plane -cas-dir` expose `/cas/blobs/{digest}` sur son listener mTLS (`internal/cache.BlobHandler`). PUT vérifie digest/taille dans un temporaire avant mutation ; GET refuse un blob local non vérifié. Les payloads worker v1 déclarent leurs blobs `{digest,size,target}` ; `cache.PullBlob` les stream, borne et revérifie dans le CAS local, puis le worker les matérialise exclusivement sous son nouveau workspace avant d'exécuter le DAG. Test E2E `TestPipelineLeaseExecutorPullsVerifiedCASInput` et tests négatifs HTTP (corruption, dépassement, aucune mutation sur mismatch).
* [ ] Ajouter HA, quotas et audit — quotas et audit sont réels et câblés :
  `internal/quota.FairScheduler` (équité par tenant, priorité, isolation
  de ressources) branché dans `cmd/platform-factory-control-plane/server.go`
  (`Scheduler`, `main.go:95`), testé y compris en priorité concurrente
  (`TestLeaseAssignmentPrefersHigherPriorityTenantOverHTTP`) ; audit via
  `internal/control/audit.go` (`AuditJournal`, journal à chaîne de hachage
  infalsifiable, `VerifyAuditJournal` détecte toute altération/troncature),
  appelé depuis chaque gestionnaire mutateur (`server.go:155-160` et les
  5 points d'appel `s.audit(...)`). **HA reste entièrement absente** :
  aucun mécanisme de consensus/élection de leader (`raft`, verrou
  distribué) n'existe nulle part dans le dépôt — un seul processus
  control plane est un point de défaillance unique. Laissé ouvert
  délibérément, comme le déploiement blue/green de Priorité 4 : un vrai
  choix d'architecture distribuée, pas un remplissage de fin de session.
* [ ] Valider les mises à niveau et récupérations — récupération :
  largement prouvée (perte de worker et réassignation idempotente via
  `Reap`/`TestReapReassignsALostWorkersLeaseIdempotently`, redémarrage du
  control plane via persistance ci-dessus, partition réseau côté worker
  `TestClientFailsClosedDuringPartitionThenRecovers`, rejeu/duplication/
  corruption de requêtes HTTP dans `network_fault_test.go`). Mise à
  niveau : seule la migration de schéma d'instantané est testée
  (v1→v3, ci-dessus) — aucun test ne prouve une mise à niveau à chaud
  d'une flotte de workers/control-plane vivante (cohérence de protocole
  entre versions différentes en fonctionnement simultané), ce qui
  rejoint directement l'absence de HA ci-dessus : sans plusieurs
  instances, "rolling upgrade" n'a pas de sens à prouver.

---

# Démonstration finale

Le Graal est atteint lorsque cette séquence fonctionne réellement :

```bash
pf init legacy-server.qcow2
pf build
pf publish kubernetes
```

et que Platform Factory :

1. analyse la source sans la modifier ;
2. identifie le workload et ses dépendances ;
3. choisit entre conteneur, MicroVM OCI ou encapsulation ;
4. produit un artefact déterministe ;
5. génère SBOM, provenance, attestations et signatures ;
6. applique les politiques ;
7. publie l’artefact par digest ;
8. déploie le véritable workload ;
9. expose son cycle de vie complet ;
10. garantit qu’aucune ressource n’est laissée orpheline.

À ce stade, Platform Factory n’est plus une façade cosmétique posée sur secure-oci. Elle devient le produit qui orchestre proprement les capacités construites de v1 à v5.
