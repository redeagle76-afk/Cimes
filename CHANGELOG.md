# Notes de version de Cimes

## v0.54.1 — Lumière et vie au village

### Exploration

- **Nuages.** Ils gardent leur altitude et dérivent horizontalement. En vol, tu peux les traverser et les survoler.
- **Lave et feu.** Les quatre variétés de fleurs brûlent. Une coulée de lave les détruit définitivement. La neige fond en eau au contact du feu ou de la lave, comme la glace.
- **Grottes.** La lumière du jour diminue sur dix blocs depuis les ouvertures. Creuser un puits ou murer une galerie modifie son éclairage. Les profondeurs sans source lumineuse restent noires.
- **Pentes.** Les faces verticales de neige, de terre et de roche conservent leurs textures même sous un angle rasant.

### Vie au hameau

Un villageois tombé au combat réapparaît chez lui après 30 secondes si un de ses lits est intact et qu’une place est libre. Sans lit, il reste absent, même après rechargement. Les maisons à étage disposent de deux lits.

Vise un lit pour lire le nom de son propriétaire, le délai de retour ou le bloc manquant. Pour le réparer, replace les tuiles rouges et le crépi blanc aux emplacements d’origine.

### Mise à jour sur PC

Exporte tes mondes depuis **Mes mondes** avant de remplacer le fichier. Ouvre le nouveau **Cimes.html** au même emplacement et dans le même navigateur pour retrouver tes parties.

## v0.54.0 — Horizons infinis

### Partir à l’aventure

Choisis **Mes mondes → Horizons infinis** sur PC. À pied, en vol ou en wagon, tu peux désormais dépasser les anciennes limites de la vallée. Le relief apparaît au fil de ton trajet en X et Z. Le monde garde 136 niveaux de hauteur.

- **Graine aléatoire.** Le champ vide crée une nouvelle géographie. Une graine saisie reproduit le même terrain de départ avec le même générateur et les mêmes options. Tu peux la copier depuis la carte.
- **Onze milieux.** Les reliefs, les côtes, les forêts et les cours d’eau changent de forme et de taille selon la graine. Les animaux suivent leur habitat. Le départ naturel cherche la terre ferme. Le chalet et la prairie plane restent disponibles.
- **Exploration.** De nouveaux hameaux, galeries, anciens rails et donjons apparaissent loin du départ. Le monde conserve les constructions, les coffres pillés, les wagons démontés et les relations avec les habitants.
- **Carte M.** Explore les régions découvertes avec la souris, la molette ou les flèches. Retrouve ta position, le départ et les lieux repérés. **Échap → Guide d’exploration** rappelle les commandes en jeu.

### Ce qui se passe quand tu t’éloignes

Les trains accompagnent le joueur et les mécanismes proches fonctionnent dans les menus. Les machines lointaines se mettent en attente. Quand tu reviens, les cuissons et transferts reprennent sans produire rétroactivement des objets pendant ton absence.

### Monde d’essai · La grande traversée

Dans **Mes mondes → La grande traversée**, garde la graine proposée par défaut (6349) et choisis **Créer et jouer**. Fais un clic droit sur le wagon puis maintiens **Z** pour rouler vers l’est. Passe sous l’arche de l’ancienne frontière à **X 128**. Freine avec **Espace** et descends avec **Maj**.

Au terminus, range les trois lingots dans le coffre en **X 206, Z 29**. Retourne au départ depuis le menu du jeu et retrouve ton dépôt. La vidéo jointe présente le voyage en accéléré.

### Sauvegardes et compatibilité

- Les mondes classiques et les ateliers conservent leurs dimensions, leurs constructions et le format JSON v1. Aucune conversion automatique.
- Les mondes Horizons conservent la graine, les régions découvertes et les modifications dans IndexedDB. Le terrain intact se régénère à la demande. L’espace de stockage dépend de ton navigateur.
- Pour sauvegarder une copie ou changer de navigateur, choisis **Mes mondes → Exporter**. Le JSON v2 inclut les régions éloignées. **Importer** crée une partie indépendante dans la v0.54.0.
- Le jeu reste autonome dans **Cimes.html**. La génération fonctionne hors ligne avec un calcul en arrière-plan et un mode de secours si le navigateur le refuse.

## v0.53.1 — Le monde continue dans les menus

Dans **Mes mondes → Atelier des entonnoirs**, choisis **Créer et jouer**. Coupe le levier central, puis ouvre le coffre de destination. Regarde la pile de bois grandir sans fermer le coffre. Passe ensuite à l’onglet **Four** pour suivre la cuisson des lingots.

- Les trains roulent, les entonnoirs transfèrent les objets et les fours poursuivent la cuisson pendant que tu consultes l’inventaire, la carte ou le menu du jeu (Échap).
- Les quantités affichées dans les conteneurs se mettent à jour en direct. Si un wagon-coffre s’éloigne, tu reviens au sac.
- La sauvegarde automatique continue pendant que les menus sont ouverts.
- En Survie, les monstres peuvent toujours t’attaquer. L’heure et tes points de vie restent visibles dans les menus.
- La simulation s’arrête quand tu masques l’onglet, à l’écran de défaite ou quand tu quittes la partie.

Les sauvegardes de la v0.53.0 restent compatibles. Pour utiliser le monde d’essai joint à cette version, ouvre **Mes mondes → Importer** et sélectionne le fichier JSON.

## v0.53.0 — Les entonnoirs, du coffre au wagon

### Essayer les quatre montages

Choisis **Mes mondes → Atelier des entonnoirs → Créer et jouer**. La Survie est présélectionnée. Tu as déjà une pioche, du charbon et les matériaux pour fabriquer un entonnoir. Ouvre **Pause → Guide de l’atelier** pour retrouver les essais en jeu.

- **À gauche**, mine le bloc de minerai rouge avec la pioche de la case 1. Les quatre poudres tombent dans la cuve et rejoignent le coffre. Le coffre près de l’établi contient des blocs pour recommencer.
- **Au centre**, coupe le levier pour transférer le bois. Rallume-le pour interrompre le prélèvement.
- **À droite**, le four reçoit du minerai et du charbon. Récupère les lingots dans le coffre du bas.
- **Derrière les postes**, prends le charbon de la case 2 et utilise la locomotive verte. Les trois wagons-coffres chargent des lingots à droite et les livrent dans le coffre sous la voie à gauche.

Tu peux aussi passer par **Créer un monde → Terrain → Atelier des entonnoirs** pour choisir ta graine, ou par **Mes mondes → Importer** pour ouvrir la sauvegarde JSON jointe à cette version. Tes autres mondes restent inchangés.

### Fabriquer un entonnoir

Ouvre **Recettes → Ateliers** près d’un établi et cherche **Entonnoir**. Il te faut cinq lingots de fer et un coffre. Garde un second coffre pour recevoir le butin.

| Gauche | Centre | Droite |
|:---:|:---:|:---:|
| Lingot de fer | — | Lingot de fer |
| Lingot de fer | Coffre | Lingot de fer |
| — | Lingot de fer | — |

### Du butin au coffre

- En Survie, tiens l’entonnoir et vise le dessus ou un côté du coffre pour le poser. Sa sortie se tourne vers le coffre. Tu peux aussi relier plusieurs entonnoirs de cette façon.
- Les objets qui tombent dans la cuve sont aspirés, qu’ils proviennent d’un bloc cassé, d’un animal ou d’un monstre. Entre blocs fixes, un objet passe toutes les 0,4 seconde.
- Ouvre l’entonnoir **les mains vides** avec un clic droit ou **↔** sur écran tactile. Tu peux régler la sortie, retirer des objets ou en déposer. La réserve peut contenir cinq piles de 64 objets, une par type.
- Un signal de redstone fait passer le voyant au rouge et suspend la collecte et le transfert. Coupe le courant pour les relancer.
- La réserve est sauvegardée avec le monde. Mine l’entonnoir avec une pioche en bois ou mieux pour récupérer au sol le bloc et son contenu.

### Vider un coffre et alimenter un four

- Place un entonnoir **sous le coffre de départ**, puis dirige sa sortie vers le coffre d’arrivée. La redstone suspend aussi le prélèvement. Les réserves privées des villageois restent dans leur coffre.
- Sur un four, pose un entonnoir **au-dessus** pour la matière à cuire et un autre **sur le côté** pour le combustible. Place un coffre sur chaque entonnoir. Les objets incompatibles avec la face du four restent dans le coffre de départ.
- Place un troisième entonnoir **sous le four** et dirige sa sortie vers le coffre des produits finis. Tu peux aussi ouvrir le four pour compléter ses réserves depuis le sac ou récupérer la production à la main.
- Un charbon chauffe pendant 40 secondes, soit cinq minerais de fer à huit secondes chacun. Le four conserve la chaleur restante. Si la sortie est pleine, il attend qu’une place se libère avant de lancer une nouvelle cuisson.
- Les trois piles du four, de 64 objets chacune, et la cuisson en cours sont sauvegardées. La cuisson manuelle reste disponible et envoie ses produits dans le sac.

### Charger et décharger les wagons-coffres

- **Chargement** — En Survie, tiens un entonnoir et vise le dessus du rail. Le jeu laisse automatiquement un bloc libre pour la rame. Pose un coffre sur l’entonnoir et remplis-le. Tu peux aussi orienter un entonnoir depuis le côté vers le rail.
- **Déchargement** — Dirige un entonnoir vers le coffre d’arrivée, puis pose le rail sur cet entonnoir. Tu peux également l’orienter vers un autre entonnoir ou un four.
- Un wagon-coffre échange un premier objet dès son passage, même à pleine vitesse. S’il reste sur le même rail, l’échange se répète toutes les 0,4 seconde. Chaque wagon-coffre de la rame a son propre délai. Les locomotives et les wagons de passagers sont ignorés.
- La redstone suspend les échanges. Une réserve pleine laisse les objets à leur point de départ. Le contenu des wagons et le délai en cours sont sauvegardés.
- **Essai dans un nouvel Atelier ferroviaire** — En Survie, laisse le levier éteint. Monte au centre de la rame et démarre au charbon. Le train charge un bloc de roche à droite du quai, emprunte le viaduc puis le livre dans le coffre à gauche.

## v0.52.0 — Le Hameau du Moulin

### Rendez-vous au marché

Dans **Mes mondes → Créer un monde**, choisis **Hameau du Moulin**. Il est 11 h 30 et les six habitants sont sur la place. Traverse le pont et fais un **clic droit** sur un villageois ou touche **↔** sur écran tactile. Pour ton premier troc en Survie, Lise te propose un ragoût du trappeur contre trois des six épis de blé que tu emportes.

Le hameau se trouve aussi en **X 0, Z 72** dans les nouveaux mondes avec chalet, prairie ou expédition souterraine. Sur les cartes des biomes (**M**), sélectionne le hameau pour le repérer. Les anciens mondes et les terrains d’atelier conservent leur paysage.

### Du moulin à la forge

- Lise la fermière, Basile le forgeron, Alma l’herboriste, Noé le pêcheur, Inès la mineuse et Marcel le marchand ont chacun leur maison, leur tenue et leurs outils.
- La roue du moulin tourne au bord de l’eau. Les chemins relient le ponton, les champs, le verger et les ateliers à la fontaine du marché.
- Les habitants travaillent dès 6 h. Ils se retrouvent sur la place de 11 h à 14 h puis de 17 h à 19 h. À la nuit tombée, en cas d’incendie ou à l’approche d’un monstre hostile, ils se réfugient chez eux.
- Ils ouvrent et referment les portes en bois, actionnent les plaques de pression et déclenchent les détecteurs de présence. Les wagons s’arrêtent devant eux.

### Récoltes et échanges

- Chaque habitant propose trois échanges, soit **18 offres**. En Survie, les stocks sont limités et sauvegardés par monde. En Créatif, tu peux prendre les articles gratuitement.
- Fais un clic droit ou touche **↔** sur les épis mûrs ou les feuilles portant des pommes pour récolter sans casser le plant. Une pomme rend un cœur.
- Quand le cycle jour-nuit est actif, les récoltes laissées en place repoussent et les étals se remplissent à **6 h**.

### Les habitants se défendent

- En Survie, un villageois que tu frappes ou touches avec un projectile appelle les cinq autres à la rescousse. Ils te poursuivent dans le hameau. Si tu sors du village, ils se regroupent sur le lieu de l’attaque. Ils ne t’accusent ni d’un tir manqué ni des tirs d’un squelette ou d’un piège.
- **Lise** décoche une flèche à l’arc jusqu’à **14 blocs**. Elle inflige un cœur de dégâts sans armure. **Marcel** recharge son arbalète plus lentement, mais ses carreaux portent jusqu’à **18 blocs** et infligent deux cœurs.
- Les tireurs cherchent une ligne de tir dégagée. Si un voisin s’interpose, ils baissent leur arme et cherchent un autre angle. Tu peux esquiver leurs projectiles ou t’abriter derrière un mur. À moins de trois blocs, ils passent au corps à corps.
- Si tu casses un bloc d’origine d’une maison, son propriétaire te poursuit. La jauge de minage t’avertit avant la casse. Ouvrir une porte ou retirer un bloc que tu as posé reste sans conséquence.
- Chaque maison a un coffre privé. Les cases rouges contiennent les biens de l’habitant. Si tu y prends un objet, les villageois qui voient le vol t’attaquent. Ouvrir le coffre, y déposer tes affaires et les reprendre ne déclenche aucune hostilité.
- Un habitant en colère refuse de commercer et peut te frapper au corps à corps. Tu peux esquiver le coup ou refermer une porte. La colère dure **30 secondes de jeu** après la dernière infraction et cesse si tu es vaincu. Elle est sauvegardée avec le monde.
- Les échanges, le blé des champs et les pommes du verger restent accessibles sans risque. En Créatif, les habitants restent pacifiques.

### Le hameau face aux monstres

- En Survie, les monstres de surface peuvent prendre les habitants pour cibles. Une porte fermée arrête les coups et les flèches. Les araignées restent pacifiques en journée tant que tu ne les provoques pas.
- Quand **Hameau attaqué** apparaît, les villageois se portent secours. Lise et Marcel couvrent leurs voisins à distance et les autres combattent au contact. Tu peux détourner un monstre en le frappant. Les tirs de défense destinés aux monstres ne te blessent pas.
- Chaque habitant a **six cœurs**. Vise un combattant pour voir sa santé. Il récupère après le combat. À zéro cœur, il se repose chez lui sous une croix verte pendant **30 secondes de jeu**, puis reprend ses activités. Les échanges reprennent quand il est rétabli et hors de combat.
- La santé et le temps de repos sont sauvegardés.

### Butin au sol

- En Survie, les animaux et les monstres laissent leurs objets là où ils meurent. Tu peux aussi récupérer le butin après un combat entre villageois et monstres ou le déclenchement d’un piège.
- Passe à moins de **1,25 bloc** des objets pour les ramasser automatiquement. Un mur ou une porte fermée empêche le ramassage.
- Un animal qui meurt en feu laisse sa viande ou son poisson déjà grillé. La laine, le cuir et les autres ressources restent intacts.
- Quand tu casses un bloc, ses ressources tombent au sol. Les blocs pleins tournent sur place en miniature. Un minerai de redstone laisse **4 poudres**, et une porte donne un seul objet, quelle que soit la moitié visée.
- Les fixations se détachent de leur support. Un coffre cassé laisse son contenu, un piège ses flèches et un four les matières encore à cuire et le combustible intact. La récolte au clic droit et les seaux fonctionnent comme avant.
- Les objets tombent si tu retires le bloc qui les soutient. Ils activent les détecteurs de présence et restent disponibles **5 minutes de jeu en Survie**. Sauvegarder et quitter conserve le temps restant. Le monde garde les **512 lots** les plus récents.
- Quand tu ramasses plusieurs lots à la suite, une seule notification récapitule les quantités reçues.
- Le minerai de fer a retrouvé sa texture rocheuse veinée de beige. Il partageait par erreur la texture du piège à flèches.

## v0.51.0 — Sous les Cimes

### Expédition souterraine

Dans **Mes mondes → Créer un monde**, choisis **Expédition souterraine** pour commencer devant la mine de l’Œil. Tu disposes d’une épée, d’une pioche et de torches. En Survie, tu emportes aussi trois bandages.

Les nouveaux mondes avec chalet ou prairie contiennent également deux mines. Sur la carte des biomes (**M**), l’arche dorée indique la mine de l’Œil et l’arche claire la mine du Nord. Sur les terrains classiques sans carte, cherche la première entrée en **X 19, Z 13** avec chalet ou **X 48, Z 13** en prairie plane.

### Au fil des rails

- **Cavernes** — Prends le passage entre les lanternes extérieures. Les grottes, les mines, les puits et les cryptes sont plongés dans le noir, même à midi. Tiens une torche ou pose des sources de lumière pour explorer. Les yeux rouges des monstres restent visibles. Les monstres peuvent apparaître dans l’obscurité à partir de 30 blocs du joueur. En Créatif, ils restent pacifiques.
- **Mines abandonnées** — Monte dans le wagon et avance avec **Z**, **W** ou le stick. À l’aiguillage, le levier éteint laisse la voie principale ouverte. Active-le pour explorer la galerie du wagon-coffre. En Survie, tu peux y récupérer du charbon, des rails, des torches et du fer.
- **Grand puits** — Au terminus de chaque mine, quitte le wagon avec **Maj** ou **↓**. Passe entre les piliers bleus. Depuis la voie à Y 62, rejoins le puits à Y 58. Quatre volées de quatorze marches mènent au donjon à **Y 2**. À mi-chemin, un coffre contient du ravitaillement.

### Les six strates

La flèche ↓ indique la profondeur sous le sol naturel de la colonne. Cette profondeur varie avec le relief. La coordonnée Y indique la hauteur par rapport au fond du monde.

| Strate | Profondeur en blocs | Ressource | Pioche minimale |
|---|---:|---|---|
| Sol | 0 à 5 | Terre, sable ou roche | Bois pour la roche |
| Houillère | 6 à 14 | Charbon | Bois |
| Roche cuivrée | 15 à 26 | Cuivre | Pierre |
| Roche ferrugineuse | 27 à 39 | Fer | Pierre |
| Failles rouges | 40 à 51 | Redstone | Pierre |
| Abysses | 52 à 61 | Cristal | Cuivre |
| Abysses | 62 et plus | Obsidienne | Cristal |

### Les trois reliques

Dans une nouvelle vallée, prairie ou expédition souterraine, ouvre **Inventaire → Trésors** pour suivre ta collecte et retrouver les profondeurs des filons. Les ateliers et les anciens mondes conservent leur terrain et leur inventaire habituels.

1. La **Géode d’azur** repose dans le coffre de la niche bleue, dans la caverne avant les rails.
2. Le **Sceau des mineurs** se trouve dans le wagon-coffre sur la branche secondaire.
3. L’**Œil de la crypte** est gardé au fond de chaque donjon. Le coffre contient aussi une pioche ou une épée en cristal.

À l’établi, aligne la géode, l’œil et le sceau sur la rangée centrale. Place une corde au-dessus de l’œil et un lingot de cuivre en dessous. En Survie, le **Talisman des Cimes** améliore la vision dans le noir tant qu’il reste dans le sac. Il ne repousse pas les monstres.

### Pièges et détection

- Dans chaque crypte, une plaque arme un explosif et une autre déclenche un tir. Contourne les plaques ou démonte-les avant de marcher dessus. Les monstres peuvent aussi les déclencher.
- La **mèche** grésille pendant quatre secondes, sans jauge ni compte à rebours à l’écran. Le son indique la direction et la proximité de l’explosif. L’eau éteint la mèche. Les monstres explosifs conservent leur propre indicateur.
- Le **piège à flèches** tire une fois par impulsion de redstone. Sur un mur, il tire vers l’extérieur. Au sol, il suit la direction du regard à la pose. Si un ancien piège affiche « Sortie bloquée », dégage sa face ou repose-le. En Survie, utilise des flèches sur le piège pour le charger, jusqu’à 64. Les pièges des donjons commencent avec 12 flèches. À l’établi, entoure un arc de sept roches et place une poudre de redstone juste sous l’arc.
- Le **détecteur de présence** surveille les **4 cases devant sa lentille**, sur une seule rangée à sa hauteur. Un obstacle coupe le faisceau. Le joueur, les animaux, les monstres, les wagons, les projectiles en vol et les blocs en mouvement peuvent le déclencher.
- Pose-le au sol en regardant dans la direction à surveiller. Vise-le pour voir les cases couvertes, puis utilise le **clic droit** ou **↔** pour le tourner d’un quart de tour. L’orientation est sauvegardée. Les anciens détecteurs sont orientés vers l’est à la première ouverture.
- Les **six faces** alimentent simultanément les blocs conducteurs et les mécanismes au contact, même au-dessus et en dessous. Le signal de niveau 15 persiste pendant toute la présence et 0,6 seconde après le départ. Tu peux relier la poudre de redstone au détecteur ou à un bloc conducteur voisin, puis la faire courir jusqu’au piège de ton choix.
- Dans **Mes mondes → Créer un monde → Atelier des pièges**, la piste bleue déclenche une flèche et la rouge amorce un explosif. Chaque détecteur alimente un bloc de cuivre, une lampe au-dessus et un fil de redstone qui rejoint le piège.
- Dans les nouvelles cryptes, un détecteur surveille un côté de l’entrée. Coupe le fil de redstone pour désarmer le piège à flèches ou emprunte le passage central.
- Pour fabriquer le détecteur, place un éclat de cristal en haut au centre de l’établi, une poudre de redstone entre deux lingots de cuivre au milieu et trois roches en bas.

Les mondes déjà enregistrés et les terrains d’atelier conservent leur relief. Les wagons déplacés, les rails démontés et les coffres vidés restent dans leur dernier état après sauvegarde et réouverture.

## v0.50.0 — Un train pour les Cimes

### Premier départ

Dans **Mes mondes → Créer un monde**, choisis le terrain **Atelier ferroviaire**. Le levier du quai commande deux aiguillages. Laisse-le éteint pour parcourir les **104 rails du viaduc** ou active-le pour prendre la **boucle de 38 rails** derrière la gare.

Fais un clic droit sur le wagon central pour monter. Avec le charbon sélectionné, regarde devant toi et refais un clic droit pour démarrer. Tu peux aussi viser le levier depuis ton siège pour changer de circuit. Sur écran tactile, utilise **↔**.

### Construire une ligne

Pose les rails sur des blocs solides. Ils se raccordent dans les virages et montent d’un bloc quand le support voisin est plus haut. À une jonction en T, un rail ordinaire reste droit. À l’arrêt, pose les wagons sur des rails voisins pour les atteler. Retirer le wagon du milieu sépare le convoi.

- Le **wagon** transporte le joueur. Tu peux le faire rouler depuis le siège, sans moteur.
- Le **wagon automoteur** entraîne tout le convoi. Chaque charbon ou charbon de bois fournit **40 secondes** de marche. Un clic droit avec un autre objet arrête ou relance le moteur. En Créatif, tu peux démarrer sans combustible.
- Le **wagon-coffre** ouvre son propre stock en Survie. Clique sur les objets pour les transférer. Maj + clic déplace une pile. Si tu casses le wagon, son contenu revient dans ton sac.
- Le **rail de propulsion** accélère le convoi quand il reçoit un signal de redstone et le ralentit hors tension.
- Le **rail détecteur** émet un signal de niveau 15 tant qu’un wagon l’occupe. Essaie de poser une lampe de redstone à côté.

### Aiguillages

1. Pose un **aiguillage** au centre d’un T ou utilise un levier sur un rail ordinaire pour le transformer en aiguillage.
2. Fais un clic droit sur l’aiguillage pour choisir l’entrée commune, marquée en turquoise. Le tracé jaune indique la voie ouverte et la barre rouge signale la branche fermée.
3. Pose un autre levier à côté de l’aiguillage ou relie-le à un circuit de **redstone**. Sans signal, le train continue tout droit. Avec un signal, il bifurque. Si l’entrée est au pied du T, le train va à gauche sans signal et à droite avec un signal.

Les trains peuvent circuler dans les deux sens. Si le signal change pendant le passage d’une rame, l’aiguillage attend le dernier wagon avant de prendre la position demandée. Un train motorisé qui arrive par la branche fermée attend sans brûler de charbon et repart dès que la voie s’ouvre.

### Pousser à pied

Moteur coupé, place-toi dans l’axe des rails, devant ou derrière le convoi. Marche contre le wagon de tête ou de queue pour pousser toute la rame sans consommer de charbon. Quand tu arrêtes de pousser, le train continue sur sa lancée. Le contact sur le côté laisse le convoi en place.

### Voie occupée

Le convoi s’arrête devant le joueur, un animal ou un monstre, en marche avant comme en marche arrière. Le moteur attend sans consommer de charbon et repart dès que le passage se libère. Un animal sous un pont ou une créature qui vole au-dessus du train peut passer librement.

Les wagons à l’arrêt font obstacle. On peut les contourner, sauter par-dessus ou monter dans le wagon de voyageurs. Il faut dégager la voie pour y poser un nouveau wagon.

### Commandes

| Action | Clavier et souris | Écran tactile |
|---|---|---|
| Pousser à pied | Marche contre une extrémité avec Z ou W | Avance avec le stick contre une extrémité |
| Choisir l’entrée d’un aiguillage à pied | Clic droit sur l’aiguillage | ↔ |
| Actionner un levier, à pied ou à bord | Clic droit sur le levier | ↔ |
| Monter, alimenter ou commander le moteur | Clic droit | ↔ |
| Avancer ou reculer | Z ou W, S | Stick |
| Freiner et couper le moteur | Espace | ■ |
| Descendre | Maj | ↓ |
| Changer de vue | V | Caméra |

À pied, **Maj + clic droit** sur le moteur inverse le sens de marche. En bout de voie, le train s’arrête et repart en sens inverse au prochain démarrage. La vitesse et la réserve de charbon s’affichent à côté de l’heure.

### Recettes de transport

Les sept recettes figurent dans **Recettes → Transport**.

| Objet obtenu | Ingrédients | Poste |
|---|---|---|
| 16 rails | 6 lingots de fer et 1 bâton | Établi |
| 6 rails de propulsion | 6 lingots de cuivre, 1 bâton et 1 redstone | Établi |
| 6 rails détecteurs | 6 lingots de fer, 1 plaque de pression et 1 redstone | Établi |
| 1 aiguillage | 1 levier au-dessus d’un rail | À la main |
| 1 wagon | 5 lingots de fer | Établi |
| 1 wagon automoteur | 1 four au-dessus d’un wagon | À la main |
| 1 wagon-coffre | 1 coffre au-dessus d’un wagon | À la main |

Les sauvegardes et les exports de monde conservent les attelages, la vitesse, le sens de marche, le combustible, le chargement et ta place à bord. Les anciens mondes restent jouables.

## v0.49.0 — Torches murales, récolte et poursuites

### Miner en Survie

Maintiens le clic gauche ou le bouton **−** sur le bloc. Les fissures, la jauge et le temps restant indiquent ta progression. Le bloc rejoint le sac et l’outil s’use au dernier coup. Relâcher, changer de bloc ou d’outil, ou ouvrir un menu interrompt la récolte. La casse reste instantanée en Créatif.

Couper un tronc à mains nues prend **5 secondes**. Avec le bon outil, la durée dépend du matériau de l’outil.

| Bloc et outil | Bois | Pierre | Cuivre | Cristal |
|---|---:|---:|---:|---:|
| Tronc à la hache | 2,5 s | 1,5 s | 1 s | 0,6 s |
| Roche à la pioche | 1,5 s | 0,9 s | 0,6 s | 0,36 s |
| Minerai de cristal à la pioche | Insuffisant | Insuffisant | 2 s | 1,2 s |
| Bloc de cristal à la pioche | 7,5 s | 4,5 s | 3 s | 1,8 s |

La pelle suit la même progression pour la terre et le sable. Les minerais conservent leurs exigences de pioche.

### Éclairer son abri

- Vise la face latérale d’un bloc solide pour y fixer une torche ordinaire. Vise le dessus pour la poser au sol. Si tu mines son support en Survie, tu récupères aussi la torche.
- Les monstres apparaissent hors des zones éclairées, à **30 blocs minimum** du joueur. Le jeu mesure la distance en trois dimensions, hauteur comprise. Cette règle vaut aussi pour les blobs des marais.
- Les torches font encore reculer les monstres qui n’ont pas engagé la poursuite. Un ennemi déjà à tes trousses peut te suivre et t’attaquer dans la lumière. Le jeu reste pacifique en Créatif.

## v0.48.0 — Des premiers blocs aux passages souterrains

Première version archivée sur GitHub. Cimes se joue hors ligne dans un fichier HTML unique, en Créatif ou en Survie.

### À essayer

- **Atelier des trappes** — Ouvre le bois à la main ou active le fer avec le levier. Place-toi du côté du mur central. Maintiens Maj pour descendre et Espace pour remonter. Relâche pour t’arrêter. Sur écran tactile, utilise les flèches. Un bouton au fond du puits rouvre la trappe en fer.
- **Atelier des portes** — Traverse les doubles portes et compare les commandes manuelles avec les plaques de pression.
- **Atelier de redstone** — Combine les interrupteurs, les lampes et les pistons pour tester tes circuits.

### Fabrication

Les 137 recettes se répartissent entre la fabrication à la main, l’établi et le four. Voici trois recettes d’établi pour aménager un passage.

| Résultat | Matériaux | Disposition |
|---|---|---|
| 2 portes | 6 planches ou 6 lingots de fer | 2 colonnes de 3 |
| 2 trappes | 6 planches ou 6 lingots de fer | 2 rangées de 3 |
| 3 échelles | 7 bâtons | Forme de H |

### Sauvegardes

Les mondes sont conservés dans le navigateur. Exporte-les avant de changer de navigateur ou d’ordinateur. Le dépôt GitHub contient le jeu et sa documentation.

## Les 48 premières étapes du développement

Cette chronologie regroupe les évolutions décrites pendant le développement. Les numéros servent de repères. Seule la version v0.48.0 dispose d’une archive Git pour cette période.

### Monde et environnement

1. **Premiers blocs** — Exploration, construction et destruction de blocs dans un monde en 3D.
2. **Eau** — Les sources alimentent des courants qui se répandent et descendent dans les creux.
3. **Lave** — La lave s’écoule plus lentement que l’eau.
4. **Incendies** — La lave enflamme les arbres et les constructions en bois. Le feu se propage et l’eau l’éteint.
5. **Animaux et feu** — Les flammes peuvent tuer les animaux.
6. **Fonte** — La glace fond près du feu.
7. **Herbes sèches et hautes** — La végétation au sol peut brûler.
8. **Sol brûlé** — Un bloc d’herbe incendié laisse un bloc de terre.
9. **Obsidienne** — Le contact entre l’eau et une source de lave produit de l’obsidienne.
10. **Gestion des mondes** — Les parties sont enregistrées localement. Un monde peut être supprimé depuis le menu.

### Survie et équipement

11. **Monstres** — Les premières créatures hostiles apparaissent en Survie.
12. **Créatif** — Les monstres restent pacifiques dans ce mode.
13. **Fabrication** — Le livre de recettes indique les ingrédients et leur disposition.
14. **Four** — La cuisson du bois produit du charbon de bois après un délai. Le charbon et le charbon de bois fournissent une chauffe prolongée.
15. **Armes** — Les attaques sont animées. L’arc et l’arbalète permettent de combattre à distance.
16. **Personnage** — Une fiche permet de consulter et d’équiper les pièces d’armure.
17. **Grilles** — La fabrication à la main utilise quatre cases. L’établi en propose neuf.
18. **Briquet** — Le joueur peut allumer les matériaux inflammables.
19. **Apparence** — Ajout du modèle de personnage Madoka.
20. **Biomes** — Onze milieux diversifient les paysages et les ressources.
21. **Faune** — Les espèces rencontrées dépendent du biome.
22. **Butin** — Les ressources obtenues sur les animaux et les monstres entrent dans les recettes.

### Créatures et exploration

23. **Araignées** — Une nouvelle source de corde est disponible.
24. **Explosifs** — Ajout d’un bloc explosif et de sa recette.
25. **Cycle des araignées** — Passives de jour, elles ripostent aux attaques et chassent la nuit.
26. **Archers** — Les squelettes tirent à distance et brûlent au soleil.
27. **Torches** — La lumière des torches fait reculer les ennemis sensibles.
28. **Monstres explosifs** — Certaines créatures déclenchent une explosion à proximité du joueur.
29. **Yeux nocturnes** — Les yeux rouges rendent les monstres visibles de nuit.
30. **Agressivité** — Une araignée provoquée de jour conserve ses yeux rouges pendant la poursuite.
31. **Zombies** — Les zombies brûlent lorsqu’ils sont exposés au soleil.
32. **Noyés** — L’eau protège les zombies immergés du soleil. Ils redeviennent vulnérables à terre.
33. **Bond** — Les araignées peuvent sauter vers leur cible sur quatre blocs.
34. **Marais** — Les blobs restent agressifs même en plein jour.
35. **Slime** — Les blobs peuvent laisser du slime utilisable en fabrication.

### Mécanismes et constructions

36. **Pistons** — Le piston pousse les blocs. Sa variante collante utilise du slime pour les ramener.
37. **Impulsion manuelle** — Un clic déploie le piston puis le rétracte automatiquement.
38. **Redstone** — La poudre relie les sources d’énergie aux mécanismes. Les répéteurs permettent de régler le délai.
39. **Alimentation continue** — Un piston alimenté reste déployé jusqu’à la coupure du signal.
40. **Ponts** — Un bloc conducteur peut transmettre le signal entre deux pistes.
41. **Plaques de pression** — La détection tient compte des pas intermédiaires pour capter un passage rapide.
42. **Lampes** — Une lampe placée sur un pont conducteur reçoit le signal du bloc inférieur.
43. **Torches de redstone** — Leviers, boutons et plaques peuvent éteindre une torche en alimentant son support.
44. **Fixations murales** — Les leviers, boutons et torches de redstone se posent sur les côtés des blocs.
45. **Fer** — La cuisson du minerai fournit des lingots pour les constructions métalliques.
46. **Portes** — Le bois accepte la commande manuelle et la redstone. Le fer exige un signal. Deux portes compatibles peuvent s’ouvrir ensemble.
47. **Trappes** — Les panneaux en bois et en fer se posent en haut ou en bas d’une case et pivotent pour libérer le passage.
48. **Échelles** — Les barreaux se fixent au mur et permettent de franchir une trappe ouverte dans les deux sens.
