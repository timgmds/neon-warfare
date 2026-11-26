# NEON WARFARE 10 · Fusion Protocol

Tower defense néon **tenant dans un seul fichier HTML** : aucune dépendance, aucun asset externe,
fonctionne hors-ligne. Double-cliquez sur `neon-warfare.html` et jouez dans n'importe quel navigateur
récent (PC, tablette ou téléphone). Se joue **seul ou de 2 à 4 joueurs** (versus ou coopération, en réseau).

## Jouer

**En ligne : https://timgmds.github.io/neon-warfare/** (installable comme une application, jouable hors ligne ensuite).

1. Ouvrir `neon-warfare.html` dans un navigateur.
2. **Nouvelle partie** → choisir la doctrine, le mode (Classique, Boss Rush, Chaos, Bac à sable, Partie perso)
   et la menace (Recrue, Standard, Hardcore, Cauchemar), ou relever le **Défi du jour**.
3. Choisir une tourelle dans la barre du bas (touches `1`…`0`), cliquer sur une case libre,
   puis lancer la vague avec `Espace`.

**Version installable** : servi en HTTPS (par ex. GitHub Pages), le jeu s'installe comme une application
(menu → **Installer le jeu**, ou sur iPhone : Partager → Sur l'écran d'accueil) et se lance hors ligne. Il utilise pour cela
`manifest.webmanifest`, `sw.js` et les icônes `icon-*.png` posés à côté du fichier ; en fichier local, ils sont simplement ignorés.

La partie est sauvegardée automatiquement entre deux vagues (dans le `localStorage` du navigateur).
Pour changer d'appareil ou de navigateur : **Options → Transférer la progression** (un code à copier puis à importer).

## Multijoueur

**Menu → Multijoueur**, **de 2 à 4 joueurs**. L'hôte crée un salon avec un code au hasard (`NEON-XXXX`) ou
**un code de son choix** (3 à 12 lettres ou chiffres, ex. `NEON-TIMG42`), puis les autres le tapent.
Dans le salon, l'hôte voit les joueurs, leur ping, qui est prêt, et peut **exclure** quelqu'un (✕) :
l'exclu ne peut pas revenir sous le même nom tant que le salon existe.
La partie se joue ensuite **en direct** (WebRTC, chaque invité relié à l'hôte, qui relaie). La mise en
relation passe par **quatre serveurs publics gratuits en parallèle** (PeerJS et trois serveurs MQTT : Mosquitto,
Shiftr, EMQX) : si un réseau ou un navigateur en bloque un, les autres prennent le relais, et le salon de l'hôte
affiche combien sont en ligne. Si aucun n'est joignable, le jeu le dit clairement.

**Relais de secours** : si la liaison directe est impossible entre deux réseaux (certaines box, 4G, réseaux
d'entreprise), la partie passe par les serveurs MQTT, en parallèle. Si la liaison directe tombe en cours de partie,
le relais prend la suite sans perte : chaque message est numéroté et renvoyé tant qu'il n'est pas confirmé. La
liaison directe est ensuite retentée automatiquement. En coopération, l'hôte cadence la partie sans jamais
attendre personne : les invités n'envoient que leurs actions, et chacun rejoue les trames de l'hôte avec un petit tampon
qui s'adapte à sa connexion (jeu fluide même à 500 ms de ping, un joueur lent ne fige plus les autres). Un joueur qui ne donne plus aucune nouvelle pendant 20 s est considéré comme parti.
En coopération, un joueur parti **revient tout de suite** avec le code du salon : chaque machine garde une photo de la
partie au début de chaque préparation et le journal des actions jouées depuis ; le revenant part de cette photo et
rejoue le journal en accéléré jusqu'au présent, puis retrouve sa place, ses tourelles et ses crédits. **Si l'hôte part**,
le joueur restant de plus petit numéro devient l'hôte sur un nouveau salon (`<code>M1`, `M2`…) et les autres s'y
reconnectent d'eux-mêmes : la partie continue pour tout le monde. Sans internet (réseau local), la **connexion
manuelle** échange deux codes par copier-coller, sans aucun serveur (une invitation par joueur).

| Mode | Principe |
|---|---|
| **Versus** | même carte et mêmes vagues, chacun chez soi. Envoyez des paquets d'ennemis chez l'adversaire **ciblé** (cliquez sur un nom dans le panneau de gauche) : ils coûtent des crédits mais augmentent votre **revenu par vague**. Chaque ennemi envoyé rapporte une **prime de survie** (jusqu'à 60 % de son prix s'il tient 20 s, +50 % s'il atteint le noyau adverse). **Sabotages** une fois par vague : *pluie de météores* (sonne ses meilleures tourelles, deux perdent un niveau) et *météore géant* (pulvérise sa tourelle la plus chère, sauf s'il la vend dans les 4 s). Après un sabotage, **30 s de protection** contre les suivants (un sabotage bloqué est remboursé). Le dernier debout gagne ; classement affiché en fin de partie. Plus dur qu'en solo : ennemis +30 % de PV, plus d'élites, intégrité -30 %, crédits de départ -15 %, 10 s de préparation, et **escalade** de +5 % de PV par vague dès la vague 13. |
| **Coopération** | une seule carte, une intégrité commune, **chacun ses crédits, son plasma et son abyssite** (chaque boss en donne à tous) ; chacun apporte **sa doctrine** (choisie dans le salon : celles de l'équipe s'additionnent, une doctrine en double ne compte qu'une fois) et **son Héritage** (ses crédits de départ ; pour l'équipe, le meilleur rang de chacun, nanites et plans additionnés) ; nanites, compétences, plans et capacités partagés, protocoles à tour de rôle. Ennemis plus résistants selon le nombre de joueurs. Toutes les machines calculent la même partie en *lockstep* (l'hôte fixe l'ordre des actions de chacun ; une tourelle demandée s'affiche aussitôt en fantôme en attendant) et se resynchronisent toutes seules en cas d'écart ; un joueur qui part laisse ses tourelles. |

Tous les joueurs doivent avoir la même version du fichier. Le multijoueur ne fonctionne pas dans un
aperçu intégré dans une autre page : ouvrez le fichier directement dans Chrome, Edge ou Firefox, ou servez-le
en ligne (GitHub Pages : `index.html` redirige vers le jeu).

## Contenu

| | |
|---|---|
| **29 tourelles** | 8 de base, 2 de soutien (Ventilo, Ordi), **16 fusions** sur 3 paliers (T2 → T3 → T4) et **3 reliques T5** après Oméga (Lance-Néant, Annihilateur, Soleil noir, payées en quintessence) ; dont les soutiens **Nexus** (T2), **Oracle** (T3 : critiques et perforation) et **Cœur abyssal** (T4 : dégâts, cadence et portée sur 12 voisines). Une tourelle ne garde que le meilleur bonus de chaque type de soutien |
| **Spécialisations** | au niveau 5 (niveau 3 pour le soutien), chaque tourelle choisit **1 voie sur 2** qui change son comportement |
| **Fin de partie** | après le Léviathan (vague 50) : **niveaux Oméga** 11 à 15 (+35 % de dégâts par niveau, crédits + 1 abyssite par niveau) et **Recherche Oméga** (+8 % de dégâts pour toutes les tourelles par rang, sans limite, en plasma) ; badge ⚔ qui estime le temps de tir nécessaire contre la vague suivante. Au-delà de la vague 50, les PV progressent de 13 % par vague, de quoi viser la vague 100 |
| **Fusion des canons** | plans achetés au Labo avec des nanites, puis **fusion sur le terrain** de deux tourelles adjacentes |
| **Arbre de compétences** | 39 compétences en 3 branches et 5 paliers : nanites (palier II), **plasma** (palier III), **abyssite** (palier IV), **quintessence** (palier V, après Oméga), puis 3 **rangs infinis** (dégâts, cadence, crédits) ; une **raffinerie** transforme les nanites en trop en plasma |
| **Éléments rares** | **plasma ✺** (1 par boss dès la vague 10, 2 dès la 25, 3 dès la 40 ; parfois élites ; raffinerie) et **abyssite ⬟** (arrachée au Léviathan à chaque phase, puis aux boss après la vague 50). Les fusions **T3** demandent du plasma et l'Apocalypse **T4** de l'abyssite, pour le plan au Labo **et** pour chaque pose. Le plan dépend de la difficulté (T3 : 3 / 5 / 7 / 9 ✺, T4 : 2 / 3 / 4 / 5 ⬟) et chaque pose coûte un peu plus que la précédente (Standard : T3 0, 1, 2… ✺ ; T4 0, 2, 4… ⬟) ; revendre fait redescendre le prix |
| **Capacités** | Frappe Orbitale (ciblée), Cryo-Bombe, Surcharge |
| **Ennemis** | 22 types (dont régénérateurs, ruches, déphaseurs, nécromants, mastodontes, voileurs…), élites et **6 boss** à mécanique (Colosse, Hydre, Overlord, Scission, Sentinelle, Sauteur), présentés à leur arrivée |
| **Méga-boss** | vague 50 : **Léviathan** (bouclier, en partie insensible aux ralentissements et au gel ; 4 phases : carapace et IEM géante, frénésie et escorte blindée, Abysse qui régénère (0,4 % de ses PV par seconde) et neutralise vos meilleures tourelles, Raz-de-marée où il fonce vers le noyau) ; vague 100 : **Oméga** (4 phases : failles d'élites, distorsions, boucliers miroirs, effondrement, puis 3 Échos). Ensuite toutes les 50 vagues. S'il atteint le noyau, la partie est perdue. |
| **Cartes** | procédurales (portrait/paysage), dont la moitié avec **deux chemins** qui se rejoignent |
| **Pièges** | **mines** et **barricades** à poser sur le chemin |
| **Événements aléatoires** | pluie d'astéroïdes, capsule de ravitaillement, ruée vers l'or, surtension, tempête solaire, lune de sang, comète, faille dimensionnelle, orage IEM. L'IEM des astéroïdes et de la foudre met les tourelles **hors ligne jusqu'au débrouillage payant** |
| **Casino néon** | entre les vagues : **machine à sous** (3 jetons, jackpot progressif, malédiction aux trois crânes) et **paris** sur la vague suivante |
| **Modes** | Classique, **Boss Rush** (un boss par vague), **Chaos** (événements en rafale), **Bac à sable** (ressources illimitées), **Partie perso** (17 réglages : PV, vitesse et nombre d'ennemis, fréquence des boss, crédits, primes, intégrité, nanites, gains et coûts en éléments, ressources de départ, vague des niveaux Oméga, plans offerts, événements, IEM temporaire ou à payer ; sans records ni progression) |
| **Défi du jour** | même carte et mêmes 2 mutateurs pour tout le monde ce jour-là, record journalier |
| **Éditeur de cartes** | menu principal : tracez le chemin d'un bord à l'autre, jusqu'à 2 entrées en plus, des débris ; cartes enregistrées, code de partage `NWM1:`, choix de la carte par l'hôte en multijoueur (sans records ni progression) |
| **Graine libre** | dans Nouvelle partie, un nombre ou n'importe quel mot (`neon`, `timg`…) : même texte = même carte et mêmes vagues |
| **Défier un ami** | chaque partie a un **code de carte** (ex. `1A2B3C-L-S`), affiché en fin de partie avec **Copier** et **Rejouer cette carte** : saisi dans Nouvelle partie, il redonne la même carte et les mêmes vagues ; historique des 30 dernières parties dans le Palmarès, rejouables d'un clic (▶) |
| **Missions & protocoles** | 3 objectifs courts toujours actifs ; toutes les 2 vagues, 1 carte à choisir parmi 3. 48 protocoles en 4 familles (économie, attaque, défense, tactique), 9 pactes et 6 **légendaires** dès la vague 12 |
| **Progression** | Héritage (bonus permanents), niveau de Commandant et 7 doctrines, 37 succès, Codex de 57 fiches |
| **Replays** | chaque partie solo s'enregistre (graine, réglages et actions horodatées : quelques Ko) ; les 6 dernières se revoient depuis **Palmarès → Historique** (🎬) ou l'écran de fin, de ×1 à ×8, et se partagent par un code (**Importer un replay**). Une partie reprise depuis une sauvegarde se revoit à partir de la reprise |
| **Astuces** | un conseil la première fois qu'un élément du jeu apparaît (amélioration, Labo, fusion, arbre, soutien, boss, casino, IEM, plasma, spécialisation), désactivables dans les Options |
| **Analyse de combat** | graphiques de la partie : dégâts, éliminations, tirs et rentabilité par tourelle, dégâts par vague |
| **Musique** | générée en direct : **Arena 80s** (synth-rock, solo saturé sur les boss), Ambiance ou Synthwave |
| **Divers** | annonces de combo et de multi-éliminations, 5 thèmes visuels animés, style Néon 10 ou Classique, tutoriel guidé, son « Néon 10 » en stéréo (ou classique), zoom de la carte, effets réduits et couleurs pour daltoniens, démo IA en fond de menu |

## Commandes

| Touche | Action |
|---|---|
| `Espace` | Lancer / appeler la vague (prime si appel anticipé) |
| `1` … `0` | Choisir une tourelle (`Maj` + clic pour en poser plusieurs) ; `1` … `4` choisissent un protocole |
| `Q` `W` `E` (`A` `Z` `E` en AZERTY) | Capacités |
| `U` / `X` | Améliorer / vendre la tourelle sélectionnée |
| `T` / `O` | Changer le ciblage / surcadence |
| `D` | Débrouiller contre crédits la tourelle sélectionnée, ou toutes les tourelles brouillées |
| `Maj` + `T` / `U` | Même ciblage / un niveau de plus pour toutes vos tourelles du même type |
| `Tab` | Classement des joueurs (multijoueur) |
| `R` | Recycler le débris sélectionné |
| `F` / `P` | Vitesse (1×, 2×, 3×) / pause |
| `K` / `L` / `G` / `C` / `H` | Arbre / Labo de fusion / Analyse de combat / Casino / Manuel |
| `Échap`, clic droit | Annuler |
| `F3` | Compteur de performances |

Toutes ces touches se changent dans **Options → Raccourcis clavier**, où l'on peut aussi donner une touche à chaque tourelle ou piège.

Au tactile : toucher une carte puis une case pour construire, toucher une tourelle pour l'ouvrir.

## Performances

Le jeu vise 60 FPS constants, même sur machine modeste :

- simulation à **pas fixe** (60 ticks/s) découplée de l'affichage, avec rendu interpolé ;
- simulation **déterministe** (hasard à graine) : base du lockstep de la coopération ;
- **4 calques canvas** : décor et carte ne sont redessinés que lorsqu'ils changent ;
- style **Néon 10** : le décor animé est un shader WebGL calculé en basse résolution (250 000 pixels au plus, 30 images/s)
  qui *remplace* le décor 2D et les particules d'ambiance ; le halo lumineux floute sur le GPU une copie du calque de jeu
  réduite au tiers. Sans WebGL, en qualité basse ou en style **Classique**, le jeu garde le rendu Canvas 2D de la v9 ;
- tourelles, ennemis et halos lumineux **pré-rendus** en sprites ;
- **pools d'objets** pour projectiles et particules ;
- qualité **AUTO** qui allège les effets si une machine peine vraiment.

## Architecture du fichier

Le jeu se distribue en **un seul fichier**, `neon-warfare.html`, mais il est **assemblé** à partir du dossier `src/` :
`src/index.html` (la page, avec les repères `/*@CSS*/` et `/*@JS*/`), `src/style.css` et `src/js/NN-module.js`
(54 modules, concaténés dans l'ordre des numéros) et `src/fonts/` (la police d'affichage Anton, intégrée en base64 à
l'assemblage ; licence SIL OFL 1.1 dans `src/fonts/OFL-Anton.txt`). Pour modifier le jeu, éditez `src/`, puis :

```bash
node tools/build.mjs
```

`node tools/build.mjs --check` vérifie que `neon-warfare.html` correspond bien à `src/` (aucune dépendance, Node 18+).
Ne modifiez pas `neon-warfare.html` à la main : il serait écrasé au prochain assemblage.

Les modules :

`Store` · `Sfx` / `Music` (Web Audio) · données (`TOWERS`, `RECIPES`, `ENEMIES`, `EVENTS`, `SLOT_SYM`, `SENDS`…) ·
`Spr` · `MapGen` / `Path` · `CMaps` / `Editor` (cartes perso) · `Online` (classement en ligne) · `FX` · `GLFX` (décors et halo WebGL) · `Combat` · `Enemies` · `Towers` · `Shots` · `Traps` · `Waves` · `Abil` · `Skills` ·
`Fusion` · `Missions` · `Cmd` · `Cards` · `Codex` · `Events` · `Casino` · `Net` / `Lock` / `MP` (réseau) · `Act` (actions
du joueur) · `Stats` · `Game` · `Demo` · `Render` · `Input` · `UI` · boucle principale.

Toute action du joueur passe par `Act` avec des arguments sérialisables : en solo elle s'exécute aussitôt,
en coopération elle est horodatée et exécutée au même tick sur les deux machines.

## Classement en ligne

Le classement du **Défi du jour** passe par **Firebase Firestore** (offre gratuite), en simples requêtes REST : aucune
bibliothèque. `LB_CFG` (dans `src/js/39-classement-en-ligne.js`) pointe vers le projet `neon-warfare-f82fb` ; vide, le classement
reste invisible dans le jeu. Pour utiliser un autre projet :

1. Sur [console.firebase.google.com](https://console.firebase.google.com) : créer un projet (Google Analytics inutile).
2. **Firestore Database** → Créer une base de données, en mode production.
3. Onglet **Règles** : coller le contenu de `firebase/firestore.rules`, puis **Publier**. Elles n'autorisent que la lecture
   et la création de scores bien formés ; aucune modification ni suppression.
4. Paramètres du projet → **Vos applications** → icône Web `</>` : copier `projectId` et `apiKey` dans `LB_CFG`.
   La clé web Firebase n'est pas un secret (elle identifie le projet, les règles protègent les données). On peut la
   restreindre aux sites du jeu dans la console Google Cloud.

Chaque score est un document `daily/{date}/scores/{id}` : pseudo, vague, éliminations, version, doctrine, heure du
serveur et **replay de la partie**, que tout le monde peut regarder depuis le classement. Un jeu web ne peut pas prouver
un score à lui seul : le replay public est le garde-fou contre la triche. Le classement ne fonctionne pas dans
les aperçus intégrés (requêtes externes bloquées), seulement depuis le fichier local ou GitHub Pages.

## Outils de développement

`dev/bot.js` n'est pas nécessaire pour jouer : c'est un bot d'équilibrage qui joue des parties
complètes à vitesse maximale. Servir le dossier en HTTP (par ex. `python -m http.server`), ouvrir
le jeu, puis dans la console :

```js
const s = document.createElement('script'); s.src = 'dev/bot.js'; document.head.appendChild(s);
Bot.start(['standard', 'hardcore'], 4, 60)   // séries en tâche de fond
Bot.report()                                  // vagues atteintes, combat contre le Léviathan, T3/T4, niveaux Oméga
```

Le bot connaît le plasma, l'abyssite, les plans et poses T3/T4, la raffinerie et les niveaux Oméga. Il pose aussi des tourelles de soutien
(Ordi, Nexus) contre ses meilleures tourelles. C'est un joueur moyen : il tient environ jusqu'à la vague 20 en Standard,
bien moins loin qu'un joueur entraîné. Pour la fin de partie, mieux vaut comparer les PV des vagues au temps qu'elles
mettent à traverser la carte (dégâts par seconde nécessaires), ce qui ne dépend pas du niveau du joueur.

`dev/test-determinisme.js` vérifie qu'une même graine et les mêmes actions redonnent exactement la même partie,
ce dont dépendent la coopération (lockstep), les replays et la vérification des scores en ligne. Il joue cinq parties
avec un joueur scripté (Standard, Hardcore, Défi du jour, Chaos, carte perso), les rejoue deux fois depuis leur
enregistrement et compare l'empreinte de l'état. À lancer après toute modification de la simulation :

```js
const s = document.createElement('script'); s.src = 'dev/test-determinisme.js'; document.head.appendChild(s);
await Determinisme.run()   // OK ou ÉCART par scénario, en quelques secondes
```

L'assemblage (`node tools/build.mjs`) refuse aussi un script qui ne compile pas, en indiquant le fichier et la ligne.

La console expose aussi `NW` (état du jeu) pour le débogage, par ex. `NW.give(5000, 50)`.

## Historique

- **v10.5** : 8 cartes fun livrées avec le jeu (onglet ★ FUN de l'éditeur) : Serpent géant, Ligne droite, Trident,
  Face-à-face, Escalier, Créneaux, Cœur néon et La casse ; jouables en solo et en multijoueur, copiables dans Mes cartes.
- **v10.4** : refonte du son « Néon 10 » : effets en couches, réverbération courte à porte, stéréo selon la position,
  son étouffé sous les fenêtres, musique qui s'efface sur les gros événements, sons prioritaires, sons fréquents
  calculés d'avance ; ancien son en option (Style sonore → Classique).
- **v10.3** : tutoriel guidé ; coopération : marqueurs sur la carte et dons entre partenaires ; ciblage FOCUS ;
  rivaux affichés pendant le Défi du jour et vérification des scores par rejeu des replays ; cartes de la communauté ;
  zoom (molette, pincement) ; options effets réduits et couleurs pour daltoniens ; 10 nouveaux succès ; interface
  découpée en six fichiers, assemblage qui refuse un script invalide, test de déterminisme.
- **v10.2** : classement en ligne du Défi du jour (Firebase Firestore) : publication du score avec le replay,
  les 50 meilleurs joueurs de chaque jour, replays visibles depuis le classement.
- **v10.1** : éditeur de cartes : chemin principal, entrées en plus, débris, annulation, cartes enregistrées et code de
  partage ; jouables en solo et en multijoueur (l'hôte choisit la carte dans le salon).
- **v10.0** : refonte graphique « Néon 10 », toujours en 2D : décors animés en WebGL pour chaque thème, halo lumineux,
  tourelles redessinées et animées, traînées lumineuses des ennemis, titre et grandes annonces en lettrage 3D rétro,
  nouvelle interface. L'ancien rendu reste disponible (Options → Style graphique → Classique).
- **v9.23** : après Oméga : quintessence ❂, palier V de l'arbre et rangs infinis, trois reliques T5 (Lance-Néant, Annihilateur, Soleil noir).
- **v9.22** : bonus de soutien non cumulables par type (fin de l'empilement de Nexus) ; nouveaux soutiens Oracle (T3) et Cœur abyssal (T4).
- **v9.21** : régénération de la phase 3 du Léviathan 0,7 % → 0,4 % de ses PV par seconde, d'après la mesure des dégâts par seconde nécessaires autour de la vague 50.
- **Outils** : code source découpé dans `src/` (45 modules) et assemblé par `tools/build.mjs` en un seul fichier identique ; bot d'équilibrage à jour.
- **v9.20** : version en ligne installable (manifeste, service worker hors ligne, icônes, bouton Installer).
- **v9.19** : coopération : retour immédiat d'un joueur en pleine vague (photo de partie + journal rejoué en accéléré), relais de l'hôte quand il quitte la partie ; gros messages découpés.
- **v9.18** : replays des parties solo (lecture ×1 à ×8, code de partage, vérification « fidèle ») ; astuces contextuelles ; l'abandon passe par une action (rejoué à l'identique).
- **v9.17** : coopération : doctrine (choisie dans le salon) et Héritage de chaque joueur, plasma et abyssite par joueur ; versus : 30 s de protection après un sabotage ; `Maj` + `T` / `U` pour toutes les tourelles du même type ; transfert de progression par code ; tableau des commandes du README réparé.
- **v9.16** : Léviathan rééquilibré (PV 19 000, bouclier 2 500, ralentissements à 70 %) ; coopération : pause pour tous même en pleine vague, retour d'un joueur déconnecté avec le code du salon (à la fin de la vague), tourelles d'un joueur parti revendables par les autres ; classement des joueurs (touche `Tab`, panneau multijoueur, fin de partie) ; fenêtre des nouveautés au premier lancement d'une nouvelle version.
- **v9.15** : Léviathan plus coriace : PV 15 000 → 24 000, bouclier de 4 000 rechargé en phase 2, blindage renforcé, ralentissements et gel à moitié efficaces, escortes et drains plus fréquents, régénération plus forte et 4ᵉ phase « Raz-de-marée » (prime 2 000, une abyssite de plus).
- **v9.14** : raccourcis clavier modifiables (Options → Raccourcis clavier) : toutes les commandes, les emplacements de la barre, et une touche au choix pour chaque tourelle ou piège ; la barre, les boutons et le manuel affichent vos touches.
- **v9.13** : zone des soutiens par crans (4 → 8 → 12 → 20 voisins) ; la 2ᵉ voie du Nexus, qui couvrait déjà les diagonales, devient **Grand rayonnement** (12 voisins), et la compétence Maillage agrandit aussi la zone du Nexus.
- **v9.12** : coopération fluide avec une forte latence : l'hôte n'attend plus les invités, messages réduits aux seules actions, tampon de lecture adaptatif et rattrapage en douceur, fantôme immédiat des tourelles posées.
- **v9.11** : Partie perso (17 réglages, gardés d'une partie à l'autre) ; pose des T3/T4 au prix progressif ; plus de plasma par boss après les vagues 25 et 40 ; IEM des astéroïdes et de la foudre à débrouiller contre crédits ; « Recommencer » garde le mode de jeu.
- **v9.10** : fusions T3 et T4 payées en plasma et en abyssite (plan et pose), coûts selon la difficulté.
- **v9.9** : arbre de compétences agrandi (30 compétences, paliers plasma et abyssite), nouveaux éléments rares, raffinerie de nanites, niveaux Oméga après le Léviathan et payés en abyssite.
- **v9.8** : multijoueur fiabilisé : relais de secours par les serveurs MQTT (liaison directe impossible ou coupée), messages numérotés et renvoyés sans perte, liaison directe retentée, avance du lockstep adaptée à la latence.
- **v9.7** : fin de partie rééquilibrée : PV +13 %/vague après la 50 (au lieu d'environ +19 %), niveaux Oméga 11 à 15, Recherche Oméga sans limite, badge de puissance de feu dans l'aperçu de vague.
- **v9.6** : tourelles brouillées (IEM, météores, sabotages) débrouillables contre crédits (panneau, bouton flottant, touche `D`) ; un soutien brouillé suspend son bonus puis repart (il restait bloqué).
- **v9.5** : multijoueur fiabilisé, mise en relation par quatre serveurs en parallèle (PeerJS + MQTT), messages d'erreur précis.
- **v9.4** : sabotages par météores en versus, primes de survie des ennemis envoyés.
- **v9.3** : versus nettement plus dur (ennemis renforcés, escalade dès la vague 13, préparation courte, envois plus costauds).
- **v9.2** : multijoueur jusqu'à 4 joueurs (versus en mêlée avec ciblage et classement, coopération à 4),
  code de salon personnalisé, exclusion de joueurs par l'hôte, invitations manuelles multiples.
- **v9.1** : méga-boss Léviathan (vague 50) et Oméga (vague 100), 26 nouveaux protocoles dont les légendaires,
  code de carte copiable et « Rejouer cette carte » en fin de partie, difficulté relevée (PV, élites, boss multiples dès la vague 20).
- **v9.0** : multijoueur en réseau (versus et coopération), musique Arena 80s, événements aléatoires,
  casino (machine à sous et paris), modes Boss Rush, Chaos et Bac à sable, présentation des boss,
  annonces de combo, simulation déterministe.
- **v8.2** : cartes à deux chemins, spécialisations, 3 nouveaux boss, pièges, Codex, analyse de combat.
- **v8.1** : missions, protocoles, niveau de Commandant et doctrines, écran de fin « encore une ».
- **v8.0 — Fusion Protocol** : refonte complète de la v7.1 « Scavenger Patch » (voir l'historique git).
