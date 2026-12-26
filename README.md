# Cimes

![Écran d’accueil de Cimes avec le chalet au bord du lac et les montagnes enneigées](./Cimes.png)

Un jeu de construction et de survie en 3D dans un seul fichier HTML.

Projet créé par **GPT-6.3 Astra** en *vibe coding*.

**[Télécharger Cimes.html](https://github.com/redeagle76-afk/Cimes/releases/latest/download/Cimes.html)** · [Dernière version](https://github.com/redeagle76-afk/Cimes/releases/latest) · [Historique du jeu](./CHANGELOG.md)

Pour jouer hors ligne, ouvre le fichier téléchargé dans ton navigateur. Tes mondes sont enregistrés dans ce navigateur. Pense à les exporter avant de changer d’appareil ou de déplacer le fichier.

## [v0.54.1 — Lumière et vie au village](https://github.com/redeagle76-afk/Cimes/releases/tag/v0.54.1)

Le jour entre progressivement dans les grottes et les pentes retrouvent leurs textures. Les nuages restent à altitude fixe. La lave brûle les fleurs et fait fondre la neige. Au hameau, vise un lit pour connaître son propriétaire et savoir quand il reviendra.

## [v0.54.0 — Horizons infinis](https://github.com/redeagle76-afk/Cimes/releases/tag/v0.54.0)

Sur PC, ouvre **Mes mondes → Horizons infinis**. Laisse la graine vide pour tirer un paysage au hasard, ou saisis une graine pour le retrouver. Choisis ton départ sur un terrain naturel, avec un chalet ou dans une prairie plane.

Le paysage se construit à mesure que tu avances dans les quatre directions. La carte **M** montre les régions découvertes. Fais-la glisser, zoome avec la molette et retrouve le point de départ ou les mines et villages que tu as visités. Tu peux aussi copier la graine.

### La grande traversée

Ouvre **Mes mondes → La grande traversée → Créer et jouer**. Le monde d’essai démarre en Survie, avec trois lingots dans ton sac.

1. Monte dans le wagon avec un clic droit. Maintiens **Z** pour partir vers l’est.
2. Passe sous l’arche **128** qui marque l’ancienne limite du monde. Freine avec **Espace** et descends avec **Maj** au terminus.
3. Dépose les lingots dans le coffre en **X 206, Z 29**. Retourne au chalet depuis le menu **Échap**, puis reviens vérifier le contenu du coffre.

[Voir la traversée (20 s)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.54.0/Cimes-Horizons.mp4) · [Aperçu de l’arche](https://github.com/redeagle76-afk/Cimes/releases/download/v0.54.0/Cimes-Traversee.png) · [Monde d’essai (JSON)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.54.0/Cimes-Grande-Traversee.json)

**Tes anciennes parties restent jouables sur leur carte d’origine.** Crée un monde Horizons pour explorer au-delà des anciennes limites. Les machines proches fonctionnent même dans les menus. Loin du joueur, elles attendent son retour. Le navigateur doit autoriser le stockage local pour conserver les nouveaux mondes.

[Plan, choix techniques et essais sur PC](./PLAN-v0.54.0.md)

## [v0.53.1 — Le monde continue dans les menus](https://github.com/redeagle76-afk/Cimes/releases/tag/v0.53.1)

Les trains roulent, les fours chauffent et les coffres se remplissent sous tes yeux, même quand tu ouvres l’inventaire, la carte ou le menu avec **Échap**. La sauvegarde automatique reste active.

**En Survie, mets-toi à l’abri avant d’ouvrir un menu.** Les monstres peuvent toujours t’attaquer. Tu peux surveiller l’heure et tes points de vie en haut du menu.

Pour essayer, coupe le levier central dans l’**Atelier des entonnoirs** et ouvre le coffre de destination. La pile de bois grandit à chaque transfert.

[Voir la démonstration (11 s)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.53.1/Cimes-Menus.mp4) · [Télécharger l’Atelier des entonnoirs (JSON)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.53.1/Cimes-Atelier-des-entonnoirs.json)

## [v0.53.0 — Les entonnoirs, du coffre au wagon](https://github.com/redeagle76-afk/Cimes/releases/tag/v0.53.0)

Choisis **Mes mondes → Atelier des entonnoirs → Créer et jouer**. La Survie est présélectionnée. Tu as déjà une pioche, du charbon et les matériaux pour fabriquer un entonnoir. Appuie sur **Échap** puis choisis **Guide de l’atelier** pour retrouver les essais en jeu.

[Télécharger le monde d’essai (JSON)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.53.0/Cimes-Atelier-des-entonnoirs.json) · [Aperçu de l’atelier](https://github.com/redeagle76-afk/Cimes/releases/download/v0.53.0/Cimes-Atelier-des-entonnoirs.png)

À gauche, mine le bloc de minerai rouge et regarde dans le coffre sous la cuve. Au centre, coupe le levier pour lancer le transfert de bois. À droite, le four produit des lingots. Derrière les postes, utilise le charbon de la case 2 sur la locomotive verte pour lancer les trois wagons-coffres.

- **Stockage** — Sous un coffre, l’entonnoir prélève les objets un par un. Ouvre-le les mains vides pour régler sa sortie. Un signal de redstone suspend les transferts.
- **Cuisson** — Alimente le four en matières par le dessus et en combustible par le côté. Un troisième entonnoir sous le four récupère les produits finis.
- **Transport** — Vise le dessus du rail avec un entonnoir pour charger les wagons-coffres. Pour les vider, pose le rail sur un entonnoir. Chaque wagon peut échanger un objet au passage, même à pleine vitesse.

Pour construire ton propre circuit, fabrique un entonnoir à l’établi avec **cinq lingots de fer et un coffre**. Pour rejouer le monde téléchargé, choisis **Mes mondes → Importer** et sélectionne le fichier JSON.

[Du minerai au coffre (vidéo, 9 s)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.53.0/Cimes-Entonnoir.mp4) · [Montage du four automatique (image)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.53.0/Cimes-Four-automatique.png) · [Trois wagons en mouvement (vidéo au ralenti, 10 s)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.53.0/Cimes-Wagons-Entonnoirs.mp4)

## [v0.52.0 — Le Hameau du Moulin](https://github.com/redeagle76-afk/Cimes/releases/tag/v0.52.0)

Choisis **Mes mondes → Créer un monde → Hameau du Moulin**. À 11 h 30, les six habitants sont au marché. Traverse le pont et fais un **clic droit** sur Lise, la fermière au chapeau de paille, ou touche **↔** sur mobile. En Survie, elle échange trois épis de blé contre un ragoût du trappeur.

- **Au marché**, les six villageois proposent 18 échanges. Récolte le blé et les pommes sans casser les plants pour les retrouver au prochain matin.
- **En Survie**, les habitants se défendent contre les monstres et réagissent aux vols dont ils sont témoins. Lise tire à l’arc et Marcel à l’arbalète. Tu peux les aider en frappant un monstre pour attirer son attention.
- **Après le minage ou un combat**, les ressources restent au sol. Passe à moins de 1,25 bloc pour les ramasser. Les coffres cassés laissent aussi leur contenu.

Les anciens mondes conservent leurs constructions. Pour découvrir le hameau dans une nouvelle vallée, ouvre la carte des biomes avec **M** et cherche **X 0, Z 72**.

### Démonstrations vidéo

[Visite du hameau (36 s)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.52.0/Cimes-v0.52.0.mp4) · [La défense du village (51 s)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.52.0/Cimes-Defense.mp4) · [Le butin au sol (25 s)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.52.0/Cimes-Butin-au-sol.mp4)

## [v0.51.0 — Sous les Cimes](https://github.com/redeagle76-afk/Cimes/releases/tag/v0.51.0)

Dans **Mes mondes → Créer un monde**, choisis ton point de départ.

- **Expédition souterraine** — Prends une torche et suis les rails de la mine de l’Œil. Le grand puits descend jusqu’à la crypte à Y 2. Explore les six strates et réunis les trois reliques pour fabriquer le Talisman des Cimes.
- **Atelier des pièges** — Traverse la piste bleue pour déclencher un tir ou la rouge pour amorcer un explosif. Vise le détecteur pour voir les quatre cases surveillées. Un clic droit ou **↔** le fait pivoter. Le signal de redstone sort par les six faces.

### Mines, pièges et trains

[Descente dans la mine (MP4)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.51.0/Cimes-v0.51.0.mp4) · [Détecteur et pièges (MP4)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.51.0/Cimes-Detecteur.mp4) · [Les trains (MP4)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.50.0/Cimes-v0.50.0.mp4) · [Les aiguillages (MP4)](https://github.com/redeagle76-afk/Cimes/releases/download/v0.50.0/Cimes-Aiguillages.mp4)
