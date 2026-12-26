# Cimes v0.54.0 · Horizons infinis

**Plan de développement** · Base étudiée [v0.53.1](https://github.com/redeagle76-afk/Cimes/tree/585e6dba5a2975788f8f69d1037692be033adcd9) · **PC uniquement, clavier et souris** · Un seul fichier HTML, utilisable hors ligne.

> **Bilan de la v0.54.0** — Les sept lots ont abouti à deux nouvelles entrées dans **Mes mondes**. « Horizons infinis » crée une partie à partir d’une graine. « La grande traversée » fournit un trajet prêt à jouer. Les mondes classiques gardent leurs limites. Les réglages retenus et les résultats des essais figurent ci-dessous.

## 1. Ce que tu pourras faire

Imagine une partie avec l’option chalet. Tu traverses une rivière et dépasses X = 127. La forêt continue. Tu peux marcher, voler ou prendre un train dans les quatre directions. À 1 000 blocs, tu poses un coffre, tu y ranges trois lingots et tu rentres. Même après avoir quitté le jeu, tu retrouveras le coffre, les trois lingots et le même paysage.

**Premier essai jouable** — Créer un monde « Horizons infinis », franchir les quatre anciennes limites, bâtir un pont qui relie X = 126 à X = 130 puis revenir après déchargement. Ce premier essai valide le terrain, les collisions et la sauvegarde avant d’ajouter les systèmes plus complexes.

### Choix proposés pour la première version

| Sujet | Comportement |
|---|---|
| Étendue | Génération à la demande en X et Z, sans bord de carte imposé. On conserve les 136 niveaux des mondes profonds, de Y = 0 à 135, et la mer à Y = 68. |
| Création | Ajouter **Horizons infinis** dans **Mes mondes → Créer un monde**. Par défaut, tirer une graine au hasard et choisir un départ naturel sur la terre ferme. Proposer une graine facultative, les modes Survie et Créatif, ainsi que les départs avec chalet ou prairie plane. Conserver les ateliers actuels. |
| Biomes | Générer aléatoirement la répartition, la forme, la taille et la fréquence locale des 11 milieux actuels. Conserver leurs ressources, leur météo et leurs animaux. Aucun ordre imposé, aucune direction réservée à un biome. |
| Carte M | Afficher les alentours, les coordonnées mondiales, le départ et les lieux découverts. Déplacer la carte à la souris ou avec les flèches et régler le zoom à la molette. Garder une miniature par zone visitée. Parcourir la carte ne doit ni construire le monde entier, ni créer de butin. |
| Simulation | Les alentours restent actifs dans les menus comme en v0.53.1. Les mécanismes lointains se figent et reprennent au retour. Un train que tu conduis emmène la zone active avec lui. |
| Sauvegardes | Les anciens mondes restent jouables dans leur format d’origine. Réserver leur extension à une action explicite sur une copie, après validation des raccords. |

L’exploration n’impose aucune taille de carte au départ. Les modifications et découvertes occupent de la place sur le disque. La précision numérique et l’espace disponible dans le navigateur restent des limites techniques.

## 2. Pourquoi le moteur doit évoluer

Les repères ci-dessous correspondent au fichier [Cimes.html du commit 585e6db](https://github.com/redeagle76-afk/Cimes/blob/585e6dba5a2975788f8f69d1037692be033adcd9/Cimes.html).

| Lignes | Constat dans la v0.53.1 | Travail à prévoir |
|---|---|---|
| 811–860, 8816–8825 | Grille de 256 × 256 blocs. Les collisions bloquent le joueur aux bords. Une case extérieure se lit comme de l’air. | Séparer l’adresse mondiale, la présence en mémoire et la matière du bloc. |
| 864–992, 1790–1942 | Les climats entourent une prairie centrale et le relief descend vers l’océan en périphérie. Certaines générations dépendent de l’ordre des tirages. | Calculer le terrain à partir de la graine et de la position absolue. |
| 1340–1450, 1928–1940 | La création des profondeurs décale la vallée de 56 niveaux. Un seul hameau se trouve en X = 0, Z = 72. | Construire les nouvelles strates directement à leur altitude finale et identifier chaque village. |
| 5242–5245, 5340–5445, 6295–6365, 6844–6899 | Le rendu est déjà découpé en carrés de 16 × 16. Les 256 maillages sont construits ensemble. Lumière et ombres dépendent de la carte entière. | Conserver la taille des carrés, reconstruire et libérer chaque zone séparément. |
| 7987–8239, 14536–14576 | Tous les mondes sont sérialisés ensemble dans `localStorage`. L’import JSON actuel est limité à 32 Mio. | Enregistrer progressivement les changements avec un format distinct pour les mondes extensibles. |
| 12507–12663, 14412–14535 | La carte couvre toute la grille. Plusieurs terrains dépendent du numéro de l’option dans la liste. | Donner un identifiant stable à chaque type de monde avant de modifier le sélecteur. |

**Mesures de départ.** Dans Chrome 159 en mode hors ligne, sur la Vallée des sapins, graine 73952, les quatre tableaux `cells`, `baseline`, `flow` et `glow` occupent 51 Mio. Les tampons de sommets des 256 maillages représentent à eux seuls 92,55 Mio supplémentaires. Ces chiffres ne couvrent ni les textures, ni les entités, ni le reste du navigateur. Doubler les deux côtés de la grille multiplierait par quatre la taille des tableaux.

## 3. Faire suivre le terrain au joueur

Un **chunk** est une colonne de 16 × 16 blocs sur toute la hauteur du monde. Sa position reste fixe. C’est l’ensemble des chunks en mémoire qui se déplace.

| Distance au chunk du joueur, sur chaque axe | Rôle retenu | Nombre cumulé |
|---|---|---:|
| 0 à 3 | Simulation complète, collisions, créatures, machines | 7 × 7 = 49 |
| 4 | Voisins disponibles pour la lumière, les circuits et les mécanismes en bordure | 9 × 9 = 81 |
| 5 | Préparation de la faune et du terrain proche | 11 × 11 = 121 |
| Jusqu’aux bords de la fenêtre locale | Terrain détaillé et collisions, avec préparation de la prochaine bande pendant le déplacement | 16 × 16 = 256 |
| Au-delà | Relief lointain simplifié jusqu’à la portée choisie, puis brouillard | Budget séparé |

La distance est le maximum des écarts en X et Z. Le rayon actif couvre les apparitions à 30–42 blocs. La couronne voisine permet de consulter une source lumineuse à 8 blocs ou de vérifier la poussée d’un piston. La simulation peut garder une rame entière en mouvement tant qu’une partie de celle-ci est à proximité.

Le prototype prévoyait 13 × 13 chunks. La version livrée déplace une fenêtre de **16 × 16 chunks** pour réutiliser les indices locaux des machines, des rails et des collisions. Un décalage d’un chunk vers l’est fait entrer 16 chunks et en retire 16. Un décalage diagonal en renouvelle 31. Le moteur prépare le prochain volume en mémoire avant de changer de repère. Les maillages communs sont réutilisés et les bandes nouvelles sont reconstruites progressivement. L’atlas et les données des lieux visités grandissent avec l’exploration.

### Adresses et accès au terrain

- Conserver les positions absolues des joueurs et des objets. Pour un bloc entier, calculer `cx = Math.floor(x / 16)`, puis `lx = x - 16 * cx`. Même opération en Z. À X = −1, le chunk est −1 et la case locale 15. À X = −17, c’est le chunk −2 et la case 15.
- Identifier un bloc par son monde, son chunk signé et son indice local `lx + 16 * lz + 256 * y`. Ne jamais sérialiser un emplacement de cache. Décomposer toute coordonnée lointaine avant un calcul en 32 bits pour éviter les répétitions par troncature.
- Introduire une interface commune de lecture, modification, voisinage, altitude et biome. La brancher d’abord sur la grille actuelle. Remplacer progressivement les accès directs à `cells[k]`, les masques `&255` et les voisins obtenus avec `k±1`, `k±N` ou `k±L`. Auditer aussi la visée, les collisions, les animaux et l’annulation en Créatif.
- Distinguer **bloc disponible**, **zone en attente** et **hors hauteur**. Si le prochain sol manque, donner la priorité à son chargement et retenir le déplacement à la dernière position sûre. Appliquer la même règle à la réapparition et au retour au départ.

### Chargement et affichage

1. Préparer en premier le sol et les voisins immédiats, puis les zones dans le sens du mouvement, y compris derrière le joueur en cas de demi-tour.
2. Générer les données dans un Web Worker embarqué dans le HTML. Transférer les tableaux. En cas d’indisponibilité, fractionner le même travail sur plusieurs images. Réserver WebGL au fil principal.
3. Associer chaque demande à la session du monde, aux coordonnées et à une révision. Ignorer les réponses périmées après changement de monde, départ ou modification.
4. Appliquer les changements sauvegardés avant de construire les faces. Lire une bordure d’un bloc, coins compris, pour l’eau, les faces cachées et les ombres de contact. Invalider les voisins concernés à chaque modification.
5. Envoyer au GPU des positions relatives à une origine voisine de la caméra. Déplacer aussi les références des ombres, de la lumière, des nuages et des effets. Remplacer les coordonnées fixes du shader par les dimensions et l’origine de la zone éclairée. Conserver le noir complet dans les souterrains sans lumière.
6. Détailler d’abord le voisinage. Pour l’horizon, utiliser les mêmes hauteurs et les modifications visibles, raccorder les bords aux maillages proches. Adapter le lointain si le rendu ralentit. Réutiliser ou libérer explicitement tampons, objets WebGL et données CPU.

## 4. Générer des biomes aléatoires et continus

**Un monde tiré au hasard, une géographie durable.** En partant vers l’est, tu pourrais longer un marais puis traverser une grande forêt. Dans une autre partie, le même trajet pourrait mener à une côte découpée ou à des canyons. Un biome peut se répéter plusieurs fois ou rester absent sur une longue distance.

### Où intervient le hasard ?

- **À la création**, si le champ Graine est vide, tirer la graine une seule fois et l’enregistrer avant la génération du premier chunk. La rendre visible et copiable dans les informations du monde. Une graine saisie, y compris 0, doit être respectée.
- **Pendant l’exploration**, calculer chaque tirage à partir de la graine, de la version du générateur, du type de tirage et des coordonnées mondiales de la région. Deux chunks voisins doivent pouvoir retrouver indépendamment les mêmes valeurs à leur frontière. Aucun tirage lié à l’heure, à l’ordre des visites ou à la vitesse du joueur.
- **À la réouverture**, reprendre la graine, la version et les options de départ sauvegardées. Une zone déjà visitée garde son paysage et les modifications du joueur. Recréer un monde avec ces mêmes paramètres reproduit son terrain initial, sans copier les constructions.

### Formation du paysage

1. **Climat et continents.** Remplacer l’anneau fixe de la v0.53.1 par des champs de bruit continus à plusieurs échelles. Les grandes variations déterminent mers, reliefs, température et humidité. Les variations plus fines déforment les frontières. Pondérer les biomes compatibles avec le climat et départager les candidats par une variation aléatoire continue propre à chaque biome. Mélanger les hauteurs dans les transitions. Les régions traversent librement les limites des chunks.
2. **Eau et sols.** Dessiner les vallées fluviales avec un champ continu indépendant des chunks. Partager les niveaux d’eau, modeler les berges et appliquer plage, glace ou marécage selon le climat. Pour le départ naturel, chercher le terrain sûr le plus proche de l’origine sans imposer la prairie. Pour les deux départs aménagés, limiter le terrassement à la zone choisie et raccorder ses bords au terrain tiré au hasard.
3. **Sous-sol.** Produire cavernes, filons, anciennes mines puis donjons profonds en conservant la rareté des ressources par strate. Donner à chaque galerie qui traverse plusieurs chunks une origine et une étendue déterministes.
4. **Structures.** Par secteur, choisir des emplacements candidats à partir de la graine, du type et des coordonnées. Chaque chunk examine aussi les secteurs voisins dont une structure peut le toucher. Résoudre les conflits dans un ordre stable, réserver les emprises puis construire uniquement la partie concernée. Appliquer la même règle aux arbres qui débordent.
5. **Vie et butin.** Créer les animaux selon le biome. Identifier les habitants, coffres, trésors et wagons initiaux par structure et emplacement. Mémoriser les ressources prélevées et objets détruits pour éviter leur réapparition à chaque visite.

Conserver les 11 milieux de Cimes — prairie, forêt, taïga, cimes enneigées, désert, canyons, savane, marais, plage, lacs et rivières, océan. Donner à chaque étape son propre flux de tirages pour qu’un changement de végétation ne déplace ni les montagnes ni les donjons.

### Comment vérifier la diversité ?

- Comparer les cartes de 32 graines fixes sur une même grille, puis à grande distance de l’origine. Relever les biomes traversés dans les quatre directions, leurs surfaces et la longueur des traversées. Vérifier la diversité sur l’ensemble de l’échantillon, sans exiger les 11 milieux autour de chaque départ.
- Contrôler que les paysages ne se répètent pas tous les 256 blocs et qu’aucune rupture régulière n’apparaît tous les 16 blocs. Vérifier des sections entières de part et d’autre de X = 0 et Z = 0.
- Refaire la même zone dans l’ordre inverse, en spirale et avec plusieurs tâches en parallèle. Comparer les cartes bloc par bloc. Répéter après déchargement, export puis import, y compris avec la graine 0.

## 5. Traverser une frontière sans perdre ni dupliquer

| Système | Règle de fonctionnement |
|---|---|
| Eau, lave, feu, explosions | Traiter les voisins des deux côtés pendant le même pas. En cas de voisin absent, différer la propagation avec son délai restant. Au retour, réexaminer les deux bords ensemble. |
| Circuits, pièges, pistons | Conserver puissance, état précédent et temporisations. À la limite active, garder le dernier signal connu et recalculer à la reprise sans créer de fausse impulsion. Terminer un mouvement engagé avant de libérer ses blocs. |
| Rails et wagons | Une rame garde un seul identifiant. Retenir ses segments occupés et anticiper la voie. Si une rame autonome sort de la zone active, la suspendre en entier, sans consommer de charbon, la démonter ou inverser son sens. |
| Entonnoirs, coffres, fours | Un transfert et ses deux inventaires forment une seule opération. Si une partie manque, attendre. Suspendre les cuissons au loin et conserver la chaleur et le temps restants. |
| Habitants et créatures | Un état par village pour la colère, les échanges et les maisons. À la reprise, traiter l’aube manquée une seule fois. Recalculer l’éclairage avant les apparitions. Un objet ou animal qui change de chunk n’a qu’un propriétaire à la fois. |
| Jeu et menus | Garder les règles de la v0.53.1. L’horloge avance dans les menus de jeu. Aucun rattrapage massif des machines éloignées. Les délais locaux ne dépendent pas du temps passé hors zone. |

## 6. Protéger les mondes

- **Format v1.** Conserver la lecture des mondes de 80 et 136 niveaux, leur générateur et les exports `{cimes:1, world}`. Aucune conversion silencieuse. Ne jamais décaler une seconde fois les profondeurs d’un monde existant.
- **Format v2.** Utiliser IndexedDB pour les mondes extensibles. Séparer identifiant de monde, version de format, version de générateur, graine, options et position de départ, joueur, horloge et index des régions. Par chunk, enregistrer les différences de blocs, états des machines, inventaires, entités persistantes et découvertes. Régénérer les données naturelles intactes.
- **Écriture.** Valider ensemble les chunks concernés et le joueur après un pas complet. Conserver la révision modifiée en mémoire jusqu’à confirmation de l’écriture. Si elle a changé entre-temps, la remettre en attente. Sauvegarder en continu et avant éviction. Ne jamais annoncer une sauvegarde réussie avant confirmation.
- **Reprise.** Reconstituer le terrain, appliquer les différences puis restaurer les entités. Valider un wagon contre les rails et un inventaire contre son bloc dans le terrain reconstitué. Les rails générés naturellement ne figurent pas toujours dans les différences.
- **Import et export.** Prévoir un fichier v2 découpé en enregistrements, incluant les zones déchargées et les dernières modifications. Lire par lots et importer dans un espace temporaire. Afficher le monde après validation complète. Supprimer un monde par son identifiant unique.
- **Stockage refusé ou plein.** Tester la lecture et l’écriture à l’ouverture. Prévenir clairement, conserver les modifications non écrites, proposer leur export et suspendre les nouvelles explorations si le cache ne peut plus être libéré. Garder les mondes classiques accessibles.

**Essai réalisé pour ce plan.** Dans une session Chrome isolée et hors réseau, depuis le fichier local, un Worker embarqué a traité un tableau de 69 632 octets, soit un chunk profond en 16 bits. Deux enregistrements voisins, aux coordonnées (−1, 0) et (0, 0), ont été écrits dans une transaction IndexedDB puis relus après rechargement. Vérifier également la réouverture après fermeture complète du navigateur sur PC, avec le même profil et le même chemin de fichier.

## 7. Ordre de réalisation et critères de passage

| Lot | Résultat à essayer | Condition pour passer au lot suivant |
|---|---|---|
| 1 · Référence et coordonnées | Jeux d’essai v0.53.1, interface terrain et conversions signées | Rejouer les scénarios PC de la v0.53.1, dont les ateliers, le marché et les menus en Survie. Les conversions aller-retour sont exactes sur les deux axes. |
| 2 · Première traversée | Nouveau terrain simple, chargement progressif, déplacement et stockage v2 minimal | Aller à ±1 024 en X et Z, bâtir, revenir, fermer puis rouvrir. Aucun trou, bloc déplacé ou perte. |
| 3 · Paysages | Climat, relief, eaux, végétation, horizon et carte défilante | Sur plusieurs graines, générer dans trois ordres différents. Les mêmes blocs, altitudes et biomes apparaissent, y compris aux quatre coins. |
| 4 · Exploration | Strates, mines, villages, monstres et animaux | Traverser une structure en diagonale, vider le trésor et revenir. Aucune coupure, aucun double butin. |
| 5 · Machines et simulation | Redstone, liquides, feu, trains et logistique sur plusieurs chunks | Même résultat au centre, sur un bord et à la jonction de quatre chunks. Contrôler les quantités avant et après sauvegarde. |
| 6 · Sauvegardes et endurance | Import, export, erreurs de stockage, performances sur PC en fenêtre et plein écran | Reprendre un monde exporté ailleurs. Parcourir 10 000 blocs avec un nombre borné de chunks résidents, sans accumulation de ressources WebGL. |
| 7 · Livraison | Monde d’essai « La grande traversée », guide en jeu, vidéo, notes et HTML | Vérifier le fichier hors ligne, le retour aux mondes classiques et la cohérence des sauvegardes avant publication. |

### Parcours de validation « La grande traversée »

1. Placer un repère près de X = 127. Traverser X = 128 puis revenir par X = −129. Refaire le trajet en Z, en vol et en train. Faire demi-tour pendant le chargement.
2. Installer un circuit, une source d’eau et un quai autour de l’intersection X = 16, Z = 16. Refaire le test à X = −16, Z = −16. Vérifier la lumière d’une torche posée de l’autre côté du bord.
3. Envoyer trois wagons-coffres sur l’aiguillage, ouvrir le menu, s’éloigner puis revenir. Compter chaque objet dans les coffres, les entonnoirs, les wagons et le sac. Vérifier aussi qu’un piège déjà déclenché ne tire pas une seconde fois au chargement.
4. Sauvegarder loin du point de départ, rouvrir, exporter et importer dans un profil vierge. Simuler un stockage plein, une écriture interrompue et un changement de monde pendant une génération.
5. Tester des positions éloignées à ±1 000 000 de blocs, la précision des collisions, le rendu des ombres et la carte. Refaire le parcours avec le Worker désactivé.

### Performances sur PC

Viser **60 images/s** sur le PC de référence, soit environ 16,7 ms par image. Commencer en 1 920 × 1 080 avec la portée actuelle de 188 blocs. Consigner le processeur, la carte graphique, le navigateur, la résolution et les réglages. Essayer aussi les portées de 64 et 220 blocs. Comparer le premier trajet et le retour, puis refaire le même parcours avec le terrain déjà prêt.

Mesurer le temps avant le premier déplacement, la durée des images au 95ᵉ percentile, les arrêts de plus de 50 ms, les files d’attente, la mémoire et le poids des sauvegardes. Donner la priorité à la fluidité de la souris, au sol sous le joueur et à la voie devant le train. Ajuster d’abord le détail lointain et le nombre de maillages envoyés par image. Ces objectifs restent à vérifier sur le nouveau moteur.

### Résultats des essais de la v0.54.0

| Essai | Résultat observé |
|---|---|
| Générateur | 32 graines différentes, 11 milieux observés. Reproduction à ordre de génération inversé. Vérification des galeries sur 64 graines. |
| Voyage accéléré | 625 déplacements de fenêtre sur 10 000 blocs, graine 92669959. Le cache actif est resté à 256 chunks. L’export en fin de parcours pesait environ 2,5 Mo. Les huit objets du coffre de départ étaient toujours présents au retour. |
| Quatre chunks adjacents | Aux jonctions (+16, +16) et (−16, −16), les lampes, l’eau, la lave et les chaînes de trois entonnoirs ont gardé leur état après un trajet à un million de blocs et retour. |
| Transport | En Survie, dépôt de trois lingots à l’arrivée puis récupération de trois lingots. Le trajet complet en wagon a franchi 23 décalages de terrain à l’aller et au retour. |
| Persistance | Import v1 et v2, changement de monde, renommage, suppression, réouverture et contrôle des villages, wagons démontés et trésors. Essais de stockage refusé et de quota simulé. |
| Affichage | Chrome 159 hors ligne, 1 920 × 1 080, Radeon RX 7800 XT, trajet en vol sur la ligne de la graine 6349. Sur quatre séquences de 4,6 s aux portées 188, 188, 64 et 220, la cadence mesurée par le navigateur était de 60 images/s, avec un 95ᵉ percentile de 17 ms et aucun intervalle supérieur à 50 ms. |

Le parcours d’endurance a fait avancer la fenêtre de façon accélérée. Les mesures de fluidité correspondent aux séquences en temps réel sur le PC d’essai. Elles varieront selon la machine, les constructions et la quantité de mécanismes actifs.
