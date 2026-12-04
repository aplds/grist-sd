
## 2026-11-17 — Doublon des noms dans la colonne « Intervenants » (onglet Commission)

- Symptôme (Arno, production) : dans Affaires puis Commission, colonne Intervenants, deux champs superposés avec la même valeur.
- Cause : DSFR pose "display: block" sur la classe fr-select (spécificité 0,1,0) ; l'attribut hidden posé par select-recherche.js perd contre toute règle d'auteur : le select natif restait peint sous la combobox. Doublon générique, pas propre à la colonne Intervenants : tout select comptant au moins 12 options.
- Correction : styles.css — règle select.fr-select[hidden] avec display:none (0,1,1), commit 3a42fef.
- Vérifications : page dédiée headless mesurant le display calculé avec DSFR et styles.css réels (none) ; 60/60 invariants (tests/index.html) ; 25/25 écrans (runner reconstruit depuis index.html, fumerEcrans attente 500 ms, virtual-time-budget 250000).
- Le blocage précédent du rendu headless venait du mode virtual-time-budget : les imports CDN ne se terminent pas en temps virtuel ; en temps réel l'app rend.
- Le runner écrans a été supprimé après usage ; recette : copier index.html, injecter avant la fermeture du body un script classique (écouteur window load, poll du div app, fumerEcrans attente 500, rapport dans un div), lancer avec virtual-time-budget=250000.

## 2026-11-17 — Ronds moulinants en permanence sur les blocs d'export

- Symptôme (Arno) : plein de petits ronds qui moulinent indéfiniment, sans action en cours.
- Cause : même famille que le doublon des Intervenants — l'attribut hidden perd contre toute règle d'auteur. L'indicateur d'export (app-spinner, display inline-block) et la barre d'état (app-export__status, display flex) sont posés avec hidden dans les gabarits et restaient peints en permanence, tout comme le select masqué par la recherche.
- Correction : règle générale [hidden] { display: none !important } dans styles.css (commit 14f794f), qui remplace et généralise la règle select-only 3a42fef.
- Vérifications : display calculé none sur cinq cas types (select fr-select, span app-spinner, p app-export__status, bouton fr-btn, p fr-error-text) ; 60/60 invariants ; 25/25 écrans.
- Recette écrans robustifiée : le CDN jsdelivr est erratique depuis Argon (les boots headless échouent par intermittence). Rapatrier DSFR (dsfr.min.css, dsfr.module.min.js, icons.min.css) en local le temps du test, runner reconstruit depuis index.html avec liens locaux et sans integrity, puis --virtual-time-budget=120000 avec fumerEcrans attente 500 : parcours complet en une passe fiable. Le dump --timeout=N en temps réel capture la page trop tôt (avant la fin de fumerEcrans).

## 2026-12-03 — Export anonymisé pour toute décision (2.3.0)

- Demande (Arno) : tout document de type « Décision » doit offrir un bouton « Export anonymisé » ; les prénom et nom des personnes (table Personnes) remplacés par des lettres uniques par personne ; on ne cache que la variable rendue, jamais le texte saisi.
- Réalisation : le mécanisme existait déjà (anonymat.js) mais était restreint aux décisions définitives. Levée de la restriction : decisionAnonymisable accepte désormais toute décision (avant dire droit comprise) ; une ordonnance (autre format) ne l'offre pas. Libellé « Export anonyme » → « Export anonymisé » (case, toast, suffixe de fichier). Personnes couvertes : mis en cause + implications (victimes, témoins, défenseurs, représentants), affaires jointes comprises ; membres de la formation et secrétaire exclus.
- Documentation : SPEC § 8.18, EXIGENCES EX-024 et R-05, aide en ligne, CHANGELOG, version 2.3.0 du 2026-12-03.
- Vérifications : verifier.mjs (exit 0) ; 63/63 invariants dont 3 nouveaux cas (interlocutoire anonymisable, autre format refusé, texte d'origine et base intacts) ; 25/25 écrans (recette DSFR local). Commit 909b44d.
- N'existe pas encore : couverture des courriels des personnes dans le document rendu (seuls les noms et leurs écritures sont remplacés). À demander si un courriel peut figurer dans une décision.

## 2026-12-04 — « Nouveau document » : formulaire de création, bouton au-dessus de la liste (2.3.1)

- Signalement (Arno) : dans l'onglet Documents d'une affaire, le bouton « Nouveau document » est en bas de la liste, et le document créé s'ouvre « sans trame, sans possibilité d'en choisir une ».
- Cause : `add-document` créait directement une ligne Generateur sans Template et sautait à l'éditeur ; or `submitDocument` refuse une pièce sans trame, et l'éditeur ne propose que les trames du public, de la tutelle et du type de la section. Sur la démo le sélecteur offre 30 trames ; si aucune trame ne matche (production), l'éditeur restait muet devant un choix vide.
- Correction : le bouton ouvre le **formulaire de création** (`openModal("document")`), l'affaire préremplie, comme la page « Documents » ; les actions de `documentsList` se lisent désormais avant la liste ; le formulaire (`docTrame-desc`) et l'éditeur (`docTemplate-desc`) disent, le cas échéant, qu'aucune trame ne correspond au public, à la tutelle ni au type de la section, en disant où regarder (fiche de la section, filtres des trames).
- Vérifications : verifier.mjs (exit 0) ; 63/63 invariants ; 25/25 écrans + 1/1 modales (recette DSFR local, virtual-time-budget 180000) ; parcours headless dédié (bouton au-dessus de la liste, modal ouvert, affaire 8 préremplie, 30 options de trame, annulation ferme) ; live aplds.github.io vérifié (2.3.1). Commit 1e2e78b.
- Le rendu headless était de nouveau en panne : cause réelle cette fois, un backtick orphelin laissé par mon édition du paragraphe `docTemplate-desc` (node --check ne l'a pas vu ; le navigateur, lui, casse tout le graphe de modules). Diagnostic par --enable-logging=stderr. Leçon : node --check ne suffit pas pour des gabarits, le parcours navigateur reste le vrai garde-fou.
- Recette transport : les commandes atelier longues avec heredoc échouent silencieusement ; encoder le script python en base64 (`echo <b64> | base64 -d | python3 -`) passe à tous les coups. Autre piège : l'import dynamique tardif de tests/ecrans.test.js bloque sous virtual-time-budget ; importer le module tôt (script module statique posé sur window).
