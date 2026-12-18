---
title: Medistock
mission: Améliorer le flux de gestion des stocks de médicaments pour éviter les ruptures
incubator: dinum
contact: joelle.chong@beta.gouv.fr
sponsors:
  - /organisations/ansm
phases:
  - name: investigation
    start: 2024-02-01
  - name: construction
    start: 2024-07-01
  - name: consolidation
    start: 2026-07-01
  - name: transfere
    start: 2026-12-18
thematiques:
  - Santé
usertypes:
  - etat
techno:
  - Talend
  - Mendix
  - java
  - docker
events:
  - name: committee
    date: 2025-01-17
  - name: committee
    date: 2025-04-09
  - name: committee
    date: 2025-11-14
  - name: committee
    date: 2026-07-01
    comment: Comité de lancement de la phase de pérennisation
  - name: committee
    date: 2026-12-18
    comment: Validation du scénario de pérennisation
budget_url: https://docs.numerique.gouv.fr/docs/761fbf86-721e-41eb-b20c-16b04fb0b96d/
impact_url: https://docs.numerique.gouv.fr/docs/a523b157-8f0a-430e-878b-1965b8dec3a4/
link: ''
---
## 1. Les pénuries de médicaments, un problème de santé publique

En 2023, près de 5000 déclarations de ruptures de stock ou de risques de rupture ont été déposées auprès de l'ANSM. Ces pénuries, souvent d'origine nationale ou mondiale (épidémies, conflits, surconsommation), perturbent l'accès aux soins. Dans les cas les plus graves, elles font perdre une chance au patient.

L'ANSM surveille les données de l'ensemble des acteurs de la chaîne du médicament pour certaines molécules stratégiques et décide des mesures : importer, contingenter, informer les professionnels de santé... Avant Medistock, ce travail de compilation de données se faisait à la main, et le temps manquait pour analyser.

**Objectif d'impact : limiter les risques de pénurie et/ou leurs effets pour le patient.**

Medistock agit à trois endroits de la chaîne :

* le suivi des stocks et des ventes, pour décider plus vite des mesures ;
* l'information sur les ruptures, mise à disposition des éditeurs de logiciels pour qu'ils informent médecins, pharmaciens et grossistes ;
* l'analyse du risque, pour agir avant que la rupture se voie sur le terrain.

## 2. Ce que Medistock a construit

### 🗺️ Module suivi des plans

**Le problème.** Pour surveiller les médicaments en tension, l'ANSM suit l'état des stocks de médicaments dans des plans : Plan hivernal, canicule, psychotropes, ventes directes, médicaments dérivés du sang... Leurs indicateurs étaient compilés à la main dans des tableurs, puis copiés dans des présentations. Ce travail occupait trois directions chaque semaine, pouvait contenir des erreurs de ressaisie et limitait le suivi à environ 300 présentations de médicaments.

**La solution.**

* L'automatisation des tableaux de bord, alimentés par les données des laboratoires, des grossistes et d'une sélection d'officines, d'abord pour le Plan hivernal en 2024.
* Des pages de rapport générées automatiquement, qui suppriment les copier-coller de graphiques dans les présentations.
* À partir de 2025, la même approche pour les autres plans.

**Premiers résultats.**

* Sur le seul Plan hivernal, 8 h gagnées chaque semaine par les trois directions, pour 1 h de maintenance.
* Note de confiance des utilisateurs dans les données : 7,3 sur 10 en janvier 2025, 8,3 sur 10 en avril 2025, 7,6 sur 10 en janvier 2026.
* Depuis octobre 2025, le Plan hivernal se pilote uniquement dans Medistock ; ses données sont diffusées à 30 à 50 personnes de l'ANSM.
* Le suivi des ventes directes donne à l'ANSM un moyen de contrôle qu'elle n'avait pas.
* Le suivi renforcé des psychotropes a conduit l'ANSM à prendre des mesures correctives.

**Vers l'impact.** Le module fait gagner du temps à l'ANSM, réemployé à l'analyse et aux situations d'urgence. Mais il porte sur le même périmètre de médicaments qu'avant.

Pour agir davantage sur les pénuries, il faudrait suivre les médicaments qui ne le sont pas. Cela demande d'accéder aux données des exploitants, des grossistes et des officines à bien plus grande échelle, ce qui n'était pas envisageable lors de la construction du module.

Ce frein doit être levé par le SI Dispo MITM, piloté par la DGS, qui couvre les médicaments d'intérêt thérapeutique majeur (MITM). Sa mise en production est prévue en 2028. Les stocks et les ventes d'environ 11 000 présentations de médicaments arriveront alors en continu, de toute la chaîne. Ces données rendront aussi inutile l'achat de données de vente d'officines, soit environ 60 000 € d'économie par an.

Avec ce passage à l'échelle, le module suivi des plans aidera l'ANSM à identifier les médicaments sur lesquels prendre des mesures de prévention des risques de rupture.

### 🏷️ Module Fiches RS

**Le problème.** Quand un médicament manque, l'ANSM publie une fiche de rupture de stock (fiche RS). La base de données publique des médicaments (BDPM) la reprend, puis les logiciels des grossistes, des médecins et des pharmaciens. Ces fiches étaient produites à la main dans un tableur puis un traitement de texte, avec des copier-coller entre trois directions. 5 à 7 % des fiches en ligne étaient en retard de remise à disposition, et certaines n'étaient jamais créées.

**La solution.** Un outil qui aide à la création, au suivi et à la mise à jour les fiches en reprenant les déclarations des laboratoires. Il rappelle les mises à jour à faire, alimente chaque jour la BDPM et met les données à disposition, dont les exportations interdites. Les éditeurs de logiciels peuvent les reprendre pour informer les médecins, les pharmaciens et les grossistes. Le module est en production depuis le 10 novembre 2026.

**Premiers résultats.**

* Les 7 évaluateurs concernés et 251 laboratoires passent par le module Fiches RS (soit 100% de la cible atteinte).
* Dans l'enquête de décembre 2026, les évaluateurs donnent au module une note moyenne de 8,6 sur 10 et estiment gagner 30 min à 1 h par semaine.
* Les fiches en retard de remise à disposition sont deux fois moins nombreuses : 3 % aujourd'hui, contre 5 à 7 % avant. Un nouveau fichier pour les grossistes, en recette, doit faire apparaître une rupture publiée dans leur logiciel en 1 jour au plus, contre 7 jours au plus aujourd'hui.
* Les fiches portent désormais le code du médicament et la cause de la rupture ; les éditeurs de logiciels ont commencé à reprendre ces données avant même la fin du pilote prévu avec eux.

**Vers l'impact.** Le module vient d'entrer en production : le recul manque pour mesurer son impact. L'objectif est qu'un médecin ou un pharmacien sache le plus tôt possible qu'un médicament est en rupture ou en risque de rupture, pour proposer une alternative au patient. En 2027, une enquête qualitative auprès des principaux éditeurs de logiciels d'aide à la prescription (LAP) et à la dispensation (LAD) mesurera l'impact. Elle dira comment les prescripteurs et les pharmaciens réutilisent ces données.

### 🔮 Module analyse du risque

**Le problème.** Quand un laboratoire déclare un risque de rupture, l'évaluateur de l'ANSM doit chercher les données dans plusieurs outils et calculer le risque à la main. Faute de temps, l'analyse est hétérogène, selon les pratiques de chaque évaluateur, parfois absente, et les dossiers sont traités dans l'ordre d'arrivée : un dossier urgent risque d'attendre plusieurs jours.

**La solution.** Un score de risque calculé à partir des déclarations des laboratoires, sur neuf critères pondérés selon les règles de la DI.

**Premiers résultats.** Les critères et leur pondération sont validés par le métier. Les premiers calculs de couverture des besoins sont en production. Depuis le 1er décembre 2026, le score est calculé sur chaque nouveau dossier déclaré par un laboratoire, en test, sans notifier les évaluateurs ; la pertinence du modèle reste à évaluer avec le métier.

**Vers l'impact.** Aujourd'hui, l'ANSM réagit quand le risque est déclaré. Le score doit l'aider à anticiper : repérer les dossiers les plus risqués dès leur arrivée. Les mesures (importation, contingentement, information des professionnels de santé...) peuvent alors venir avant que la rupture se voie dans les stocks. Le test sur des données réelles dira si le score repère bien les situations à risque ; chaque correction d'un évaluateur sert ensuite à l'améliorer.

## 3. Pérennisation et ambition 2027

Medistock a été accompagné par la DINUM de 2024 à 2026. Sa pérennisation est actée fin 2026 : l'équipe continue à faire vivre le service au sein de la DSI de l'ANSM.

Elle conserve l'approche produit et le pilotage par l'impact : tous les six mois, elle rend compte de ses résultats à un comité interne, qui fixe les objectifs et les moyens.

Ambition 2027 :

* **Suivi des plans : préparer le passage de 300 présentations suivies à une veille sur l'ensemble des MITM**, environ 11 000 présentations.
* **Fiches RS : améliorer les fiches et évaluer leur usage**.
* **Analyse du risque : évaluer la pertinence du score sur des données réelles**, d'abord sur les laboratoires, puis notifier les évaluateurs et améliorer le score par itérations.