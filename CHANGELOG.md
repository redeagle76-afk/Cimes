# Notes de version de Cimes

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
