# Changelog — genecrew

Projet applicatif (CLI + orchestration) qui consomme la bibliothèque `crewai_custom_tools`.
Non publié / non versionné (`0.1.0`) : entrées **datées par livraison**. La logique généalogie
(client Gramps, règles, inférence, outils d'écriture) vit dans `crewai_custom_tools` — voir son
`CHANGELOG.md` ; ici on documente la CLI, l'orchestration et la structure du projet.

---

## 2026-12-25

### Security

- Rafraîchissement complet `uv lock --upgrade`, `crewai-custom-tools` v0.32.0 → v0.33.2.
- `osv-scanner.toml` supprimé : crewai 1.15.54 n'installe plus `chromadb`, les quatre levées sont sans objet.
- Plus aucun override ni contrainte uv : `filelock`, `mcp` et `json-repair` suivent les parents
  (`litellm>=1.115.1`, qui fonctionne de nouveau avec `mcp` 1.x).

## 2026-10-24

### Security

- **`make vuln` et le workflow Security analysent enfin vraiment.** `uvx osv-scanner` ne se
  résolvait jamais (osv-scanner est un binaire Go, absent de PyPI) et `|| true` masquait l'échec :
  aucun run CI n'avait jamais analysé `uv.lock`. `make vuln` lance désormais
  `osv-scanner scan source --recursive .` et échoue sur une vulnérabilité ; fjacquet/ci v1.6.0
  installe un binaire épinglé et vérifié par checksum en CI.
- `chromadb` 1.5.9 : les quatre avis serveur (GHSA-f4j7-r4q5-qw2c, GHSA-36p7-vc44-83pf,
  GHSA-2wm9-hf6c-p5cr, GHSA-xph7-9rjv-w5fr) sont désormais levés explicitement dans
  `osv-scanner.toml` jusqu'au 2026-12-01 : genecrew ne démarre ni n'expose jamais de serveur ChromaDB.
- Rafraîchissement complet `uv lock --upgrade` : `certifi` → 2026.10.23 (GHSA-6q48-6c7w-9gw2) et `uv`
  0.11.33 → 0.13.5 (GHSA-hq85-5cpj-mr62). `pillow` était déjà en 13.0.0.
- Reste ouvert, sans correctif disponible : `chromadb` 1.5.9 (dernière version publiée, quatre
  advisories serveur, tirée par crewai).
- `filelock` 3.32.7 → 4.2.4 (GHSA-v4x8-3wr5-3wq8 High, GHSA-9vhv-jxww-xfm5, GHSA-567q-5qvw-pf92) via
  `override-dependencies` `filelock>=4.2.1,<5` : litellm le plafonne sous 4.0. Ses dépendants
  n'utilisent que `FileLock`, `SoftFileLock`, `BaseFileLock` et `Timeout`. À retirer dès que litellm
  accepte filelock 4.2.1.

## 2026-10-18

### Security

- `mcp` passe de 1.28.1 à 2.3.0 pour corriger GHSA-84m7-p3x7-pcfv (corrigé en 1.30.0).
  crewai fixe `mcp~=1.28.1`, d'où un `override-dependencies` uv dans `pyproject.toml`.
  genecrew n'importe pas `mcp` directement.

### Changed

- `crewai_custom_tools` épinglé sur `v0.32.0` (au lieu de `v0.31.2`), la release qui migre
  son serveur MCP vers l'API mcp 2.
- Workflow `security` planifié chaque lundi (`23 4 * * 1`), pour qu'une nouvelle advisory
  remonte même sans push.

## 2026-10-02

### Changed

- Dépendances — rafraîchissement complet du `uv.lock` (`uv lock --upgrade`) ; tests et lint
  verts. `chromadb` reste bloqué : les avis GitHub sur ce paquet n'ont toujours **aucun
  correctif amont** (même analyse que le 2026-08-01 : dépendance transitive de `crewai`,
  jamais importée, serveur ChromaDB non lancé).

## 2026-09-26

### Changed

- `crewai-custom-tools` épinglé sur son dépôt git (tag `v0.31.2`) au lieu d'un chemin éditable
  `../crewai_custom_tools`, introuvable dans le runner CI. Pour le développement local, réinstaller
  par-dessus avec `uv pip install -e ../crewai_custom_tools`.

## 2026-09-25

### Added

- CI : workflow `security.yml` et cibles Makefile `security` / `vuln`.

## 2026-09-20

### Changed

- `crewai-custom-tools` 0.31.1 → 0.31.2 (User-Agent du `GrampsClient`).

## 2026-08-16

### Added

- **`names` — validation des surnames tout-capitales** : `valider_noms_famille_majuscules()`
  (rapport seul, aucune écriture) signale les surnames écrits en MAJUSCULES. La convention
  GEDCOM 5.5.1 recommande le Title Case ; les MAJUSCULES sont une convention française, pas un
  standard international. Le sens d'écriture existant (`JACQUET` → `Jacquet`) reste donc correct.
  Documenté dans les deux `CLAUDE.md` (genecrew et gramps-mcp).
- **`places-apply` — complète le GPS des lieux déjà typés, sans les retyper.** Un lieu portant déjà
  un `place_type` autre que `Unknown` était ignoré même sans coordonnées (ex. Rymanów-Zdrój, type
  `Town` posé ; Brésil, type `Country` posé). Seul le GPS est écrit, et seulement à certitude
  totale : score 1,0 non ambigu, pas le `min_score` configurable. Nom, type et hiérarchie restent
  tels quels.

### Changed

- `crewai-custom-tools` 0.31.0 → 0.31.1 : `parse_pname` déplie la parenthèse hiérarchique.

### Fixed

- **`lieux_wiki` — suffixe non latin tronqué avant la recherche Wikipédia.** Un nom comme
  `Annaba ⵄⴻⵍⵍⴰⴲⴰ عنابة` faisait échouer `resolve_article` aux deux étages : le titre exact tombait sur
  un article sans coordonnées, puis la similarité retombait sous le seuil. `nom_recherche()` isole
  le préfixe latin.
- **`lieux_wiki` — suffixe pays retiré du nom brut avant la requête.** Un nom Gramps importé garde
  souvent son pays (`Rymanów-Zdrój, Pologne`) et la requête cherchait une page titrée avec la
  virgule et le pays, qui n'existe jamais. `parse_pname` isole la commune ; un nom à segment unique
  reste inchangé.

## 2026-08-01

### Added

- **`docs/archives-online.md` — le protocole du portail suisse, relevé et vérifié.**
  [Archives Online](https://www.archives-online.org/) fédère une cinquantaine d'archives suisses
  (dont les Archives d'État de Genève) et **n'expose aucune API** : ni REST, ni OAI-PMH, ni rien
  d'annoncé. Son formulaire reste pilotable sans navigateur — protocole SignalR relevé de bout en
  bout le 2026-07-28, sans authentification ni jeton anti-CSRF, `robots.txt` en `Allow: /`. La
  note documente la séquence complète et **ses limites**, pour qu'un futur `propose <base>` parte
  d'un protocole vérifié plutôt que d'un tâtonnement.

### Changed

- `CLAUDE.md` — prose compressée (articles, tournures redondantes) ; chemins, symboles,
  commandes, seuils et avertissements inchangés.
- Dépendances (`uv sync -U`) — 16 paquets, dont `crewai` 1.15.8 → 1.15.10, `cryptography`
  49 → 50, `openai` 2.50 → 2.52, `ruff` 0.16.0 → 0.16.1. 664 tests verts, ruff propre.
  `chromadb` reste en 1.1.1 : la plage vulnérable de l'alerte critique GitHub
  (`>= 1.0.0, <= 1.5.9`) couvre la dernière version publiée, **aucun correctif amont n'existe**.
  Sans effet ici — dépendance transitive de `crewai`, jamais importée, et la faille vise le
  *serveur* ChromaDB que genecrew ne lance pas (ni `memory=True`, ni `knowledge_sources`).
  À réexaminer si l'un des deux est activé.

## 2026-07-29

### Added

- **`import releve` pose le lieu-dit que l'acte nomme, plus seulement la commune.** Un import
  avait créé l'événement E0332 **sans lieu** alors que l'acte dit « décédé aux Roches » et que
  le hameau P0661 « Les Roches » existait déjà dans l'arbre, correctement rattaché. Trois
  défauts superposés : un contrat de champ violé (`_raw_lieu()` promet une commune, le LLM y
  écrivait parfois un lieu-dit), l'arbre jamais consulté (`resoudre_ou_creer_lieu` déléguait
  tout aux résolveurs `geo/`, donc au réseau — P0661 était invisible), et un rapport imprimant
  le `handle` interne au lieu du `gramps_id`.

  **La garde est géométrique, pas un seuil.** Mesuré : `Les Roches, Saint-Martin-d'Auxigny,
  Cher, France` non borné rend un lieu **en Ardèche** avec un score de **1.0** ; `La Rose`
  rend **Marseille**, score **1.0** — la commune est à 47.21 / 2.35. Le score mesure une
  ressemblance de chaîne, pas une plausibilité géographique : abaisser un seuil n'aurait rien
  changé. Bornée à l'emprise de la commune, la même requête rend le bon hameau. Cascade
  `lieux_dits.py` : arbre d'abord, puis OSM borné à la bbox de la commune, puis création sous
  la commune. Une panne de lecture n'est jamais traitée comme une absence — créer sur une
  ignorance produirait un doublon.

### Fixed

- **Un `RuntimeError` pouvait tuer l'import à mi-écriture**, après la personne, la note et le
  tag, laissant une fiche orpheline invisible et sans rapport : un refactoring avait déplacé
  l'appel hors de son `try/except` **et supprimé le paragraphe qui l'expliquait**.
- `_id_lisible` construisait l'URL par pluriel naïf — correct pour `event`/`place`, faux pour
  une personne (Gramps Web expose `/api/people/`), et le repli sur exception aurait avalé le
  404 en silence. `chercher_dans_arbre` ne paginait pas, seul du dépôt : une lecture tronquée
  se présente comme une absence, donc comme un doublon à créer. Le test gardant l'invariant du
  veto visait la mauvaise fonction.
- **Plancher de version sur deux dépendances transitives vulnérables** (4 avis HAUTS, aucune
  déclarée dans `pyproject.toml`, toutes deux tirées par `crewai`) : `mcp` 1.26.0 → **1.28.1**
  (GHSA-hvrp-rf83-w775, GHSA-jpw9-pfvf-9f58, GHSA-vj7q-gjh5-988w), `json-repair` 0.25.3 →
  **0.60.1** (GHSA-xf7x-x43h-rpqh, déni de service par `$ref` circulaire).

  `crewai` déclare ces paquets **sans contrainte de version**, donc `uv lock --upgrade-package`
  ne bougeait rien : rien dans le graphe ne demandait mieux. `[tool.uv] constraint-dependencies`
  relève le plancher **sans en faire des dépendances directes** — on ne les importe pas, on
  refuse seulement d'en installer une version vulnérable. À retirer quand `crewai` relèvera les
  siennes : une contrainte devenue inutile finit par bloquer une résolution légitime.

  **Non corrigé** : `chromadb` porte GHSA-f4j7-r4q5-qw2c, **CRITIQUE** (injection de code
  pré-authentification), et aucune version corrigée n'est publiée — non traitable par montée de
  version. Alertes établies via **OSV.dev** sur les 179 paquets installés, l'API Dependabot
  rendant `totalCount: 0` faute du périmètre `security_events` sur le jeton.

## 2026-07-28

### Fixed

- **Un run n'efface plus le compte rendu du précédent.** Tous les rapports sont datés au
  **jour** (`<date>_<verbe>_<portée>.md`) : deux passages du même verbe, le même jour, sur le
  même périmètre visaient le même fichier — et le second gagnait en silence. Mesuré : un
  `enrich wiki` complet a tourné 1 h 25 et posé **591 images sans une seule erreur** ; un
  second passage de 34 secondes, ne traitant que les 15 lieux restants, a écrasé son compte
  rendu. Le rapport survivant annonçait « Images importées : 0 ».

  **Le dégât ne se limite pas au récit** : les YAML de propositions suivent la même règle de
  nommage et sont **relus par un humain avant d'être consommés par `apply`** — les écraser fait
  disparaître l'arbitrage qui autorisait l'écriture. C'est le cas le plus grave, et il n'avait
  simplement pas encore mordu.

  `chemins.chemin_libre()` rend le chemin **inchangé** tant qu'il est libre (le premier run de
  la journée ne gagne aucun bruit dans son nom) et n'insère l'heure que lorsque le fichier
  existe déjà ; repli sur compteur si deux runs bornés finissent dans la même seconde. Les
  **31 chemins des 18 modules** qui écrivent un rapport y passent, YAML de propositions
  compris — le piège était partout, corriger le seul `enrich wiki` aurait laissé les autres.

## 2026-07-22

### Added

- **`merge places --scope` — détection des doublons de lieux.** `apply places` ne traite que les
  lieux de type `Unknown` (garde d'idempotence) et ne compose son YAML de fusions que pour ceux
  qu'il vient de résoudre : **un doublon déjà typé n'entrait dans le champ d'aucune commande**.
  Onze groupes de communes homonymes de l'arbre avaient dû être fusionnés à la main. `merge places`
  n'avait qu'un mode `--yaml`, là où `merge people` en a deux depuis l'ADR 0013 — il manquait un
  producteur, pas un exécutant. Deuxième mode sur une feuille existante, pas de nouveau verbe
  (ADR 0012). Détection **pure** dans `crewai_custom_tools` 0.24.0 ; ici l'orchestration, le
  rapport et le YAML d'arbitrage. Voir ADR 0015.
  - **Le veto protège Paris.** Deux codes officiels renseignés et différents interdisent la
    fusion : `Department` 75 et `Municipality` 75056 sont deux entités administratives réelles.
    La paire est **retirée du lot** — ni fusion, ni arbitrage : la proposer reviendrait à
    suggérer à un humain un rapprochement que l'algorithme sait faux, dans un fichier qu'une
    commande irréversible exécute sans relire le verdict.
  - **`--limit` et `--scope place:<ID>` désactivent les écritures.** Le veto raisonne sur le
    groupe entier d'homonymes ; borner la lecture tronque les groupes et ferait tomber la garde.
    Ces deux options forcent donc la simulation, quel que soit `--dry-run`, avec un avertissement
    en console et dans le rapport — le réflexe qui borne ailleurs (`merge people --limit 200`)
    produirait ici une simulation silencieuse.
  - **Le survivant est le plus riche, pas le plus référencé.** La fusion Gramps unionne les
    listes mais conserve les **champs simples** du survivant : garder une coquille vide effacerait
    définitivement son code et ses coordonnées. Le rapport nomme ce que l'ordre inverse aurait
    perdu, pour que la règle se vérifie au lieu de se croire.
  - **Une fusion automatique ne détruit jamais d'information** — un attribut simple absent du
    survivant, ou une valeur concurrente, fait basculer la paire en relecture humaine.
  - **Le YAML d'arbitrage porte de quoi décider** : type, code, coordonnées, contenant et
    rétroliens des deux lieux, pour que la relecture soit possible sans ouvrir Gramps. Il reste
    consommable tel quel par `merge places --yaml`, et porte un en-tête rappelant qu'il doit être
    élagué avant exécution.

### Changed

- `merge places` : `--yaml` passe de requis à **facultatif** — présent, il exécute un fichier
  relu ; absent, il détecte. Symétrie avec `merge people`.
- `render_merge_report` neutralise désormais les barres verticales et les sauts de ligne des
  données de l'arbre : un nom de lieu issu d'un import bancal cassait la structure du tableau
  Markdown, et un relecteur pouvait associer la mauvaise preuve au mauvais couple de lieux.

---

## 2026-07-21

### Added

- **`import releve` — import d'un relevé collé, avec smart match.** On colle un relevé de
  dépouillement (un acte indexé par un cercle généalogique, trouvé en ligne) ; la commande
  l'interprète, l'apparie à une personne de l'arbre, et écrit ce qui est certain. `stdin` par
  défaut, ou `--file`. Feuille sous le verbe `import` existant — pas de nouveau verbe (ADR 0012).
  Pourquoi coller et pas une source automatique : Geneanet n'expose aucune API de lecture et ses
  CGU interdisent l'extraction (« robots »), l'accès partenaire étant réservé aux associations ;
  le collage est la seule entrée légitime.
  - **Le LLM lit, il ne décide pas.** Un seul appel interprète le texte libre en champs
    structurés — seule étape non déterministe, seule étape payante. L'appariement, la
    pondération et le verdict sont du code pur, testé hors ligne. Le texte collé est recopié
    **intégralement** dans la note, pour que la source reste vérifiable quoi qu'il advienne de
    l'interprétation.
  - **Verdict motivé `net` / `gris` / `aucun`.** Règle pondérée : deux parents nommés (distinct
    d'un seul), date complète, lieu, patronyme rare *mesuré sur l'arbre*, prénom, année
    approximative. La divergence est un **veto**, pas un malus ; un facteur faible ne fait jamais
    un `net` ; `gris` (plusieurs candidats) est un verdict explicite, pas un effet de seuil.
    Les dates *approximatives ou calculées* (âge au décès) ne comptent pas comme dates exactes.
  - **Écriture sûre.** Simulation par défaut (`GENECREW_DRY_RUN`) ; note + tag `ia-releve`
    append-only ; citation de confiance **Normal**, jamais High — un relevé est un dépouillement,
    pas l'acte ; idempotence par marqueur porté par la référence du relevé. Le rapport affiche le
    mode **effectif**, jamais le mode demandé.
  - **`--person <ID>`** tranche un `gris` en forçant la personne visée, sans contourner les
    gardes (existence, type d'événement géré, idempotence, simulation) : il force *qui*, jamais
    *le droit d'écrire*. La note d'un rattachement forcé l'affirme, pour la distinguer plus tard
    d'un appariement mesuré.
  - **Veto sur les lieux** par comparaison de codes commune **préfixés par pays** (`FR:`, `DE:`,
    `US:`…), résolus via les résolveurs géographiques du projet : deux communes de codes
    différents se contredisent ; une graphie divergente non résolue ne bloque pas (asymétrie
    assumée — une absence de mesure ne vaut jamais contradiction). Les lieux suisses, sans code
    commune, retombent sur la comparaison de graphies. La logique d'appariement vit dans genecrew
    (`releves.py` moteur pur, `releves_import.py` orchestration).
  - **L'import CRÉE ce qui manque, il ne se contente plus de rapporter.** Un sujet absent
    (`aucun`) est **créé** — nom en casse canonique, genre inféré du prénom (table INSEE+OFS,
    Inconnu si douteux) — avec son décès et sa citation ; **jamais un parent** (fiche orpheline
    supprimable vs filiation contaminante — les parents restent dans le texte recopié). Un décès
    absent d'un `net` est créé (date + lieu + citation) au lieu d'être rapporté. La naissance
    estimée (« âge 73 » → *about 1821*) est posée **seulement si l'arbre n'a aucune naissance**.
    Le lieu de l'événement est résolu et **créé en cascade** (hiérarchie + géocodage) s'il manque ;
    une résolution ambiguë pose l'événement sans lieu (jamais un lieu faux). La simulation par
    défaut annonce ces créations sans les écrire. **Requiert `crewai_custom_tools` ≥ 0.23.0**
    (`GrampsCreatePersonTool`, `GrampsCreateEventTool`).

- **Fusion des doublons de personnes en API** — nouvelle feuille CLI `merge people` (pas de verbe
  neuf : la grammaire de l'ADR 0012 tient). Objectif : quand un doublon est prouvé, la fusion se
  fait par l'API Gramps, plus à la main dans l'interface.
  - `people_merge.py` — le **seul** code réseau du chantier : détecte les doublons (via la
    bibliothèque), exécute l'étage **auto**, dépose le reste dans un **YAML relu**, et boucle
    jusqu'à convergence — la déduplication est transitive : fusionner des parents dupliqués
    débloque la règle « mêmes parents » à la passe suivante.
  - `merge people --scope … --limit … --yaml … --max-passes … --dry-run` : détection+fusion, ou
    exécution d'un YAML d'arbitrage relu.

### Changed

- **Amendement borné de la règle fondatrice** (`document-de-travail.md`). L'interdiction « toute
  fusion reste en proposition pour revue humaine » est levée **uniquement** pour la fusion de
  personnes adossée à une **preuve structurelle vérifiable** (date de naissance exacte identique
  + mêmes parents ; ou date exacte identique seule ; ou conjoint + enfant commun). Aucun seuil
  numérique ; toute preuve partielle repasse par un YAML relu ; suppression et autres fusions
  restent interdites aux agents. La garantie d'isolation est reformulée : l'outil de fusion existe
  désormais dans la bibliothèque mais **n'est câblé à aucun agent** — il n'est appelé que par
  l'orchestration déterministe.

### Limites connues

- **Jamais un parent, jamais une filiation** : les parents nommés ne sont ni créés ni rattachés,
  même existants — le rattachement d'un sujet créé à ses parents reste un geste manuel, relu.
- Les **poids** de l'appariement sont un point de départ, à calibrer sur le premier lot réel.

### Notes

- Une fusion est **irréversible** (le titanic est supprimé). Filet : le patch de genre précède la
  fusion et son échec — ou une contradiction de genres entre titanics — **abandonne** la grappe ;
  le chemin YAML relu préserve le genre au même titre que l'auto ; le dry-run **effectif**
  (`GENECREW_DRY_RUN` inclus) gouverne boucle, exécution et rapport ; le rapport liste chaque
  fusion « Gardé | Supprimé » nominativement.
- Consomme `crewai_custom_tools` **0.23.0** (voir son `CHANGELOG.md`) — cette version inclut les
  outils de création de l'import de relevés **et** l'outil de fusion des doublons.

## 2026-07-20

### Changed

- **⚠ La CLI passe de 16 sous-commandes plates à 7 verbes — changement cassant, sans alias.**
  Le nom encodait l'outil, pas le geste, et chaque nouveau domaine ajoutait une entrée : la
  surface grandissait linéairement avec les sources de données. Tous les domaines suivent
  pourtant le même cycle — proposer (lecture seule) → relire (humain) → appliquer (écriture) —
  appliqué partout dans le code et nulle part dans la CLI. La nouvelle grammaire :
  `stats`, `propose {audit|places|deaths|military|gender}`,
  `apply {case|gender|places|citations|all}`, `merge places`, `enrich wiki`, `import place`,
  `crew audit`. Ajouter une base devient une feuille sous `propose`, jamais un verbe.
  `deces-apply` et `militaires-apply` **fusionnent** en `apply citations` : elles pointaient
  déjà sur la même fonction, le registre étant déduit du YAML relu et non du nom de la
  commande. `stats` est le seul nom inchangé ; les 15 autres disparaissent — l'échec est
  bruyant, immédiat, et n'écrit rien. Deux flags renommés : `--merges`/`--propositions` →
  `--yaml`, `--sans-images` → `--no-images`. Le parseur sort de `main.py` dans un `cli.py`
  testable (`build_parser()`), et les flags partagés — redéclarés 10 fois à l'identique —
  sont factorisés. **Table de correspondance complète dans l'ADR 0012.**

### Added

- **CI sur chaque PR** (`.github/workflows/ci.yml`). `crewai-custom-tools` n'étant pas sur PyPI
  et `uv.lock` verrouillant le chemin relatif `../crewai_custom_tools`, le runner clone les
  **deux dépôts côte à côte** — ni `pyproject.toml` ni `uv.lock` n'ont eu à changer. Le clone du
  voisin est **épinglé sur le tag `v<version du lock>`**, donc une PR verte le reste. Une
  sentinelle non bloquante compare en parallèle le lock au `main` du voisin et émet un
  avertissement s'il a avancé : on garde la visibilité de la dérive sans qu'elle rougisse une PR
  qui n'y est pour rien. Jobs bloquants : `tests et lint`, `construction de la doc`. Job
  `sécurité` **informatif** (semgrep, rulesets explicites sans télémétrie) tant que les alertes
  Dependabot préexistantes ne sont pas traitées — ses constats partent en SARIF vers l'onglet
  Security, pour qu'un job vert ne puisse pas taire une détection.
- **Documentation publiée sur GitHub Pages** — <https://fjacquet.github.io/genecrew/>
  (`.github/workflows/docs.yml`, `mkdocs.yml`, `scripts/build-docs.sh`). MkDocs Material, en
  français. Sont publiés le README (page d'accueil), le guide, le PRD, le backlog et les 12 ADR.
  Sont **exclus** les plans et specs datés (`docs/superpowers/`), le document de travail et les
  specs d'API : un plan daté décrit ce qui était vrai à sa date, le publier comme documentation
  courante induirait en erreur. Le build tourne aussi en PR, bloquant, pour qu'un lien cassé
  soit arrêté avant merge et non découvert par un déploiement silencieusement raté.
- `test_cmd_bodies.py` — aucun test n'exécutait le corps des fonctions `*_cmd`, là où vivent
  précisément les lectures d'attributs renommées. Une faute de frappe y passait les 152 tests et
  échouait au premier vrai run.

### Fixed

- **`apply citations` n'attribue plus à l'INSEE un registre qu'il ne connaît pas.**
  `source_title_for` reconnaissait Mémoire des hommes et Gallica, puis **retombait
  silencieusement sur INSEE**. En ajoutant une base (Léonore, presse suisse), chaque citation
  aurait été écrite dans Gramps attribuée à tort à l'INSEE — sur un chemin d'écriture, sans
  bruit. Chaque registre est désormais détecté **positivement** et un `preuve_detail` non
  reconnu lève.
- **`enrich wiki` : `--limit` borne enfin le trafic, et les échecs d'image ne sont plus avalés.**
  La pagination lisait l'arbre entier avant d'appliquer la borne. Et lorsqu'un import ou un
  attachement d'image échouait, la boucle passait au suivant sans rien consigner : lien posé,
  image perdue, rapport muet. Les deux échecs alimentent maintenant la section « Erreurs ».
  Corrigé aussi `dist == 0` traité comme une distance manquante (`0 or 1e9` vaut `1e9`) —
  sans effet observable aujourd'hui, la garde d'ambiguïté masquant le cas, mais le piège
  mordrait si le seuil bougeait.
- **Documentation qui sous-décrivait des écritures** : `apply all` était présenté comme
  « casse puis genre » alors qu'il écrit aussi les lieux (le volet décès, lui, ne fait que
  proposer) ; `CLAUDE.md` rangeait `facts.py` parmi les modules genecrew alors qu'il vit dans
  `crewai_custom_tools`.

## 2026-07-19

### Changed

- **Aplatissement du layout** : projet unique à la racine. Les métadonnées (`.env`, `.env.example`,
  `.gitignore`, `README.md`, `pyproject.toml`, `uv.lock`) vivent **à la racine** ; le code CrewAI
  garde son layout standard sous `genecrew/src/genecrew/` (avec `genecrew/tests/` et
  `genecrew/knowledge/`). Suppression du workspace uv à deux niveaux ; `pyproject.toml` pointe
  hatchling vers le paquet via `[tool.hatch.build.targets.wheel] packages = ["genecrew/src/genecrew"]`
  et corrige le chemin de la dépendance éditable (`../crewai_custom_tools`). **Les commandes se
  lancent désormais depuis la racine** (plus de `cd genecrew`).

### Added

- **Standardisateur de lieux** — trois commandes. `lieux` (lecture seule) parse les lieux importés à plat, les résout via une **chaîne de résolveurs routée par pays** (FR = code INSEE → `geo.api.gouv.fr` ; CH = swisstopo ; monde = Nominatim/OSM), et émet des propositions (rapport Markdown + YAML). `lieux-apply` **écrit** la hiérarchie (`Pays > Région > Département > Commune`, parents créés une fois — idempotent) + les coordonnées WGS84 au-dessus d'un score (`--min-score`, défaut 0.90), et **propose** les fusions de doublons sans les exécuter. `lieux-merge` exécute ces fusions depuis un YAML **relu par un humain** (jamais automatique). Nom moderne canonique en principal + nom d'époque daté en variante ; transitions temporelles (changements de souveraineté) pilotées par données. La logique généalogie vit dans `crewai_custom_tools` 0.12.0. Voir ADR 0010.
- `docs/BACKLOG.md` — idées d'amélioration différées (progression/logs des runs longs, borner
  `gender` en `Literal`, liens `base_url`, types `Literal` sur `Proposition`, retry 429…).

### Fixed

- **Dry-run sûr et honnête** (double correctif). (1) La ligne « Mode » des rapports (casse et
  genre) reflète désormais le dry-run **effectif** — override `GENECREW_DRY_RUN` inclus, plus
  seulement le flag CLI `--dry-run` : un run ne peut plus annoncer « écritures appliquées » alors
  que rien n'est écrit. (2) Défaut **sûr** : quand `GENECREW_DRY_RUN` est *absente*, on **simule**
  (helper `effective_dry_run` côté `crewai_custom_tools` 0.11.1) au lieu d'écrire. Mettre
  `GENECREW_DRY_RUN=false` pour écrire pour de vrai.

## 2026-07-18

### Added

- **`apply-all`** — commande parapluie : applique la casse des noms puis les genres à haute
  confiance en un passage (`run_names` + `run_gender_apply`), garde-fous partagés.
- **`gender-apply`** — écrit les corrections de genre à haute confiance (re-inférence live sur un
  périmètre, `ratio ≥ 0.98`, genres inconnus remplis + contradictions corrigées), réversible,
  gated par le double interrupteur dry-run. ADR 0009.
- **`gender`** — inférence de genre en **lecture seule** : propositions (rapport Markdown + YAML)
  à partir de la table prénom→sexe INSEE+OFS. ADR 0008. Modèle `Proposition`.
- **`names`** — standardisateur de la **casse** des noms (premier writer, écriture directe encadrée
  par invariant casse-seulement). ADR 0007 (+ raffinement de l'ADR 0001, forme vs fait).

## 2026-07-17

### Added

- **Phase 1a** — audit déterministe (`audit`) : règles de cohérence R1–R10 + complétude D1–D3,
  rapport Markdown, aucun LLM. `facts.py`/`scope.py`/`report.py`/`batching.py`/`audit.py`. ADR 0006.
- **Phase 0** — plomberie : client Gramps en lecture seule, CLI `stats`, dépendance éditable à
  `crewai_custom_tools`, spec-first (OpenAPI vendorées dans `docs/swagger/`). ADR 0001–0005.
