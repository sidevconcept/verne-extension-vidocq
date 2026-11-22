# Verne — Reste à faire

État au 20 octobre 2026, après fusion des PR nº 12 à 18 dans `main` et correction locale des constats de la revue de code. L'ordre ci-dessous est conseillé ; chaque capacité suit le cycle contrat documenté, test observé en échec, implémentation minimale et vérification des régressions.

Ce document sert au suivi. Les contrats de référence restent dans [docs/fr](docs/fr/modules/ROOT/pages/index.adoc), notamment la [matrice fonctionnelle](docs/fr/modules/ROOT/pages/matrice-fonctionnelle.adoc) et le [contrat du compilateur](docs/fr/modules/ROOT/pages/compilateur-minimal.adoc).

## État acquis

- Le sous-ensemble texte est implémenté : paramètres typés, interpolations, navigation dans les records publics, commentaires et échappement des délimiteurs.
- Les contrôles de ressources, les budgets du compilateur et l'optimisation des grands documents sont intégrés.
- Les PR nº 10 et nº 11 sont fusionnées dans `main` ; leur vérification sur Mac comptait **106 tests réussis**, sans échec, erreur ni test ignoré.
- La découverte automatique du processeur est intégrée par la PR nº 12. Avec cette tranche, **115 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- L'application Maven autonome est intégrée par la PR nº 13, après la nº 12. Avec cette tranche, **119 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- La coexistence avec un processeur générant des modèles Java est intégrée par la PR nº 14, après la nº 13. Avec cette tranche, **129 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- Le chargement conjoint dans Maven et par modules est intégré par la PR nº 15, avec huit nouveaux tests. La vérification complète atteint **137 tests réussis sur Mac**, sans échec, erreur ni test ignoré.
- Les reconstructions des exemples Maven sont intégrées par la PR nº 15 et fiabilisées par nettoyage automatique des sorties, avec trois nouveaux scénarios : **140 tests réussissent sur Mac**. La recompilation sélective reste à développer.
- Après les quatre fusions, `main` (`d63e20a`) a été vérifié depuis une archive Git indépendante : `./mvnw -ntp clean verify`, **140 tests réussis sur Mac**, sans échec, erreur ni test ignoré.
- Les origines Java sont intégrées par la PR nº 16 : **146 tests réussissent sur Mac**, sans échec, erreur ni test ignoré. Cette tranche ne désactive pas le nettoyage Maven.
- Le calcul d’invalidation est intégré par la PR nº 17 : **157 tests réussissent sur Mac**, sans échec, erreur ni test ignoré. Les empreintes sont encore fournies par l’appelant ; le raccordement aux entrées et sorties Maven reste à réaliser.
- Les corrections de la revue de code sont intégrées par la PR nº 19, et la version alignée sur Vidocq `0.4.0-SNAPSHOT` par la PR nº 20 : paquet généré obligatoire, visibilité des modules, chaînes annotées, erreurs de parcours et de `Filer`, interruption des tours, noms NFC, version source, compilation Maven des tests et hygiène de construction. **181 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- Le rendu des grands documents en assemblage unique est intégré par la PR nº 21 : **183 tests réussissent sur Mac**.
- Les profils de sortie HTML et XML sont intégrés par la PR nº 22 : **236 tests réussissent sur Mac**.
- Le tampon dimensionné et le choix du profil par gabarit sont intégrés par la PR nº 23 : **244 tests réussissent sur Mac**.
- Le profil JSON est intégré par la PR nº 24 : **259 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- Le banc de micro-mesures versionné (ticket VERNE-001) ajoute le module `verne-mesures` et 39 tests d'oracle : **298 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- Les échappeurs HTML, XML et JSON par table constante (ticket VERNE-003) conservent exactement les sorties, vérifiées sur 261 unités par profil, et accélèrent le rendu échappé jusqu'à 25 %, sans perte au-delà de la marge de +3 % décidée par l'utilisateur sur les documents sans caractère spécial : **304 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- Les conditions booléennes avec branche alternative et les boucles sur tableaux et collections (ticket VERNE-008) ajoutent 64 tests : **368 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- Les expressions typées des interpolations et des conditions (ticket VERNE-009) ajoutent 91 tests : **459 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- La qualification des positions des diagnostics (ticket VERNE-004) ajoute 6 tests : **465 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- Les racines multiples et le refus des noms réservés de Windows (ticket VERNE-010) ajoutent 10 tests : **475 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- La qualification du budget de génération face aux limites de javac (ticket VERNE-011) ajoute 4 tests : **479 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- La correction de la pondération des boucles, qui laissait passer des méthodes refusées par javac au-delà de 255 variables locales, ajoute 2 tests : **481 tests réussissent sur Mac**, sans échec, erreur ni test ignoré.
- Depuis le ticket VERNE-005, l'intégration continue de la forge exécute la suite complète sur Linux, Windows et macOS : 479 tests, zéro échec et zéro erreur sur chacun ; le seul test ignoré, sous Windows, exige des permissions POSIX.
- Le banc indépendant dispose de mesures de performances ; elles ne qualifient pas les fonctionnalités restant à développer.

## 1. Publier la découverte automatique du processeur

- [x] Créer le commit signé GPG avec DCO pour la tranche locale : `b26f4c8`.
- [x] Pousser la branche et créer la pull request nº 12 vers `main`.
- [x] Fusionner la PR nº 12 dans `main`.

## 2. Finaliser l'intégration à la construction Java

- [x] Vérifier une véritable application Maven consommatrice, distincte du banc interne : `exemples/application-maven`.
- [x] Qualifier la configuration et le chargement du processeur depuis son artefact installé localement.
- [x] Publier la tranche d'application Maven : commit signé avec DCO `e116f91` et PR nº 13.
- [x] Intégrer la tranche d’application Maven dans `main`, après sa dépendance.
- [x] Tester avec javac la coexistence avec un processeur Java contrôlé et les types générés pendant les tours suivants.
- [x] Publier la coexistence : commit signé avec DCO `412acd2` et PR nº 14.
- [x] Intégrer la tranche de coexistence dans `main`, après ses dépendances.
- [x] Qualifier le chargement conjoint dans Maven et sur le chemin des modules avec le voisin contrôlé.
- [x] Publier le chargement conjoint et les reconstructions Maven : commit signé avec DCO `79c78d5`, PR nº 15, dépendante de la nº 14.
- [x] Intégrer la PR nº 15 dans `main`, après ses dépendances.
- [ ] Qualifier des bibliothèques de processeurs tierces.

## 3. Fiabiliser les reconstructions et les diagnostics

- [x] Couvrir l’ajout, la modification et la suppression de gabarits ainsi que leurs dépendants dans les exemples Maven, par reconstruction complète automatique.
- [x] Transmettre au Filer les types Java à l’origine de chaque gabarit généré, avec isolation des tentatives et des compilations.
- [x] Calculer un plan déterministe des gabarits à recompiler, supprimer ou conserver, à partir des empreintes de contenu, du contexte et des dépendances Java.
- [x] Raccorder l’inventaire réel des fichiers et la collecte des empreintes au calcul : évalué par l'étude VERNE-012, non retenu (décision D-012). Maven recompile le module entier à chaque changement ; le nettoyage automatique reste la stratégie, le calcul d'invalidation reste disponible pour un futur outil de construction.
- [ ] Qualifier l’intégration aux IDE.
- [ ] Rattacher les erreurs du Java généré aux identifiants et positions des gabarits.
- [x] Diagnostics de gabarit pendant la construction : format relatif `identifiant.verne:ligne:colonne` conservé par la décision D-002 (VERNE-002) et positions qualifiées (VERNE-004) ; le chemin absolu cliquable et l'extrait de ligne sont reportés en évolution future, non planifiée.
- [ ] Étudier puis, si faisable, créer un greffon IntelliJ pour les fichiers `.verne` : type de fichier et coloration, erreurs soulignées à leur position, navigation vers les types et membres Java référencés, complétion. Vérifier d'abord la réutilisation de l'analyse de `verne-compilation` hors de javac sans dupliquer la grammaire, l'isolement des dépendances du SDK IntelliJ hors du moteur, ainsi que le mode de distribution.
- [x] Compléter la qualification du budget de génération et des limites restantes de javac : pire cas à 57 229 octets sur 65 535 avec sauts longs et accès élargis, après correction de la pondération des boucles ; pool de constantes et variables locales mesurés (VERNE-011).
- [ ] Compléter les règles de nommage portable, les racines multiples et les collisions entre fournisseurs. Racines multiples et noms réservés de Windows livrés (VERNE-010) ; les sous-répertoires restent hors du paquet (D-010b) ; restent les collisions entre fournisseurs, qui attendent les fournisseurs de gabarits (F-21).

## 4. Compléter le langage

- [ ] Ajouter les expressions, opérateurs, littéraux, parenthèses et accès indexés avec un typage vérifié. Expressions, opérateurs, littéraux et parenthèses livrés (VERNE-009) ; restent les accès indexés.
- [ ] Définir la navigation optionnelle et les valeurs de remplacement, en distinguant absence, nullité et chaîne vide.
- [ ] Ajouter les conditions, branches alternatives et choix multiples. Conditions booléennes avec branche `{#else}` (VERNE-008) et opérateurs (VERNE-009) livrés ; restent `else if` et les choix multiples.
- [ ] Ajouter les boucles, variables locales, portées et métadonnées d'itération. Boucles sur tableaux et `Iterable` avec variable à portée vérifiée livrées (VERNE-008) ; restent les métadonnées d'itération, les tables associatives et les variables locales hors boucle.
- [ ] Prendre en charge les tableaux, collections et tables typées nécessaires à ces capacités.
- [ ] Ajouter les fonctions et espaces de noms explicitement déclarés, ainsi que les blocs littéraux.

## 5. Ajouter la composition de documents

- [ ] Ajouter les inclusions avec chemins logiques et paramètres vérifiés.
- [ ] Ajouter les gabarits parents, emplacements nommés et substitutions.
- [ ] Ajouter les fragments et composants réutilisables avec leurs portées explicites.
- [ ] Vérifier les cycles, profondeurs et dépendances de composition.

## 6. Étendre les sorties et leur sécurité

- [x] Livrer les profils HTML et XML : échappement des valeurs, refus des contextes non pris en charge et des caractères interdits en XML.
- [x] Choisir le profil par gabarit, par suffixe de nom, avec un profil par défaut configuré.
- [x] Ajouter le profil JSON : échappement des chaînes dans les littéraux, refus des chaînes hors littéral et des nombres non finis.
- [ ] Définir les types de média et les encodages de sortie.
- [ ] Ajouter la validation des URL dynamiques, aujourd'hui refusées en HTML.
- [ ] Définir les types de contenus déclarés fiables et les encodeurs personnalisés.
- [ ] Ajouter les sections personnalisées avec validation à la construction.

## 7. Ajouter le rendu en flux et l'asynchronisme

- [ ] Permettre le rendu vers une sortie fournie par l'appelant avec un contrat de propriété et de fermeture des ressources.
- [ ] Définir les limites de sortie et de mémoire hors matérialisation explicite.
- [ ] Ajouter les données différées et le rendu asynchrone en conservant l'ordre textuel.
- [ ] Propager les erreurs d'entrée-sortie, échecs partiels et annulations.

## 8. Ajouter l'internationalisation

- [ ] Ajouter les catalogues typés de messages, langues, replis, pluriels et paramètres.
- [ ] Formater les nombres, dates et heures avec une langue et un fuseau explicites.
- [ ] Sélectionner les variantes de documents de façon déterministe et refuser les ambiguïtés.

## 9. Créer l'extension Vidocq sur CodeFloe

- [ ] Développer l'extension dans le dépôt Vidocq, sur sa propre branche.
- [ ] Intégrer CDI et les réponses REST avec leurs contrats de portée, de média et d'erreur.
- [ ] Intégrer configuration, enregistrement et arrêt dans le cycle de vie Vidocq.
- [ ] Ajouter le rechargement en développement avec remplacement atomique et diagnostics visibles.
- [ ] Conserver la séparation entre le moteur autonome et l'extension.

## 10. Qualifier la livraison

- [x] Exécuter la suite complète sur Windows et Linux, notamment les cas de liens symboliques, d'encodage et de nommage : intégration continue de la forge sur les trois systèmes (ticket VERNE-005).
- [ ] Compléter les vérifications de concurrence, d'isolation, de résilience et de ressources.
- [x] Versionner le banc de micro-mesures du rendu préparé, avec oracle d'égalité au témoin Java : module `verne-mesures`.
- [ ] Étendre les campagnes de performances aux nouvelles capacités, avec sorties équivalentes et résultats bruts conservés.
- [ ] Vérifier les archives, leur reproductibilité et l'absence des outils de compilation, de test et de mesure dans le livrable d'exécution. L'horodatage fixe rend déjà l'archive du compilateur identique entre deux constructions sur Mac.
- [ ] Compléter les exemples, contrats, diagnostics, limites et instructions de migration.
- [ ] Vérifier la couverture de la matrice fonctionnelle ; le nombre de tests actuel ne prouve pas à lui seul la réalisation de tous ses scénarios.

## Prochaine priorité

Poursuivre la section 3 : qualification des IDE et étude d'un greffon IntelliJ. Le rattachement des erreurs du Java généré (T-DIA-02) est reporté sur décision de l'utilisateur. Les bibliothèques de processeurs tierces restent une qualification distincte.
