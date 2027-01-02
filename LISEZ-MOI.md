# Portfolio de Claudia

## Contenu
- `index.html` : la page (HTML, CSS et JavaScript au même endroit, commentés).
- `assets/img/` : le décor HD (3840 px de large) et chaque élément détouré en WebP transparent ;
  `assets/img/cat/` : les icônes des rubriques (maison, chevalet, livres, caméra, kakemono, bouteille) ;
  `assets/img/m/` : la version téléphone de l'accueil (ton illustration MOBILE, voir « Accueil sur téléphone »).
- `assets/fonts/` : Dela Gothic One (les titres) et Outfit (les textes), licences libres SIL OFL fournies à côté.
- `content/` : **tous les textes et la liste des dossiers et projets**, un fichier par rubrique
  (`print.json`, `web.json`, `3d.json`, `illustration.json`, `video.json`), plus `about.json` (page About),
  `cv.json` (page CV et son PDF) et `site.json` (lien Contact, musique). C'est ce que le back end modifie.
- `uploads/` : les images, le CV, la musique et les modèles 3D envoyés depuis le back end.
- `admin/` : le back end (Sveltia CMS, libre et gratuit) et sa configuration `config.yml`.
- `netlify.toml` : réglages de l'hébergement Netlify (ignoré par GitHub Pages) ; `.nojekyll` : petit fichier (son nom
  commence par un point) qui dit à GitHub Pages de publier les fichiers tels quels. L'envoi par glisser-déposer
  le saute : crée-le sur GitHub (voir « Mettre en ligne », étape 2).

## Tester sur ton ordinateur
Ouvre le dossier avec un petit serveur local, par exemple l'extension « Live Server » de VS Code.
En double-cliquant simplement sur `index.html`, le décor s'affiche mais l'eau reste immobile et les fenêtres
restent vides : le navigateur bloque le WebGL et la lecture des fichiers `content/` pour les pages ouvertes
directement depuis le disque. En ligne, tout fonctionne.

## Mettre en ligne gratuitement et activer le back end (une seule fois, environ 15 minutes)
Conseillé : **GitHub Pages**. C'est gratuit, sans compteur mensuel ni badge publicitaire, et tout se passe sur
GitHub. (Netlify marche aussi, voir plus bas, mais son offre gratuite compte maintenant chaque mise à jour.)

1. **Le dépôt** : crée un compte sur github.com, puis un dépôt (« New repository ») **public** (GitHub Pages est
   gratuit pour les dépôts publics). Nomme-le par exemple `portfolio` : avec ton adresse claudiatessier.pro (voir plus
   bas), ce nom n'apparaît nulle part. En attendant le nom de domaine, le site est à
   `https://claudiatessier.github.io/portfolio/`.
2. **Les fichiers** : décompresse le zip, puis sur la page du dépôt « Add file › Upload files ». GitHub accepte
   100 fichiers par envoi : glisse d'abord le dossier `assets`, « Commit changes », puis tout le reste (index.html,
   admin, content, uploads, netlify.toml, LISEZ-MOI.md), « Commit changes ».
   Le glisser-déposer saute `.nojekyll` (son nom commence par un point) : crée-le à la main avec « Add file › Create new file »,
   nom `.nojekyll`, quelques mots au choix dedans, puis « Commit changes ». Sans lui, GitHub ne publierait pas
   les fichiers dont le nom commence par un tiret bas (par exemple une photo `_MG_2041.jpg`).
3. **Le nom du dépôt dans le back end** : il est déjà réglé sur `claudiatessier/portfolio` dans `admin/config.yml`.
   Si un jour tu changes de compte ou de dépôt, modifie cette ligne (crayon sur GitHub, puis « Commit changes »).
4. **Allumer le site** : dans le dépôt, Settings › Pages › « Build and deployment » : Source « Deploy from a branch »,
   Branch `main` et dossier `/ (root)`, Save. Une à deux minutes plus tard (parfois jusqu'à dix), l'adresse du site
   s'affiche en haut de cette page.
5. **Ta clé pour le back end** : photo de profil › Settings › Developer settings › Personal access tokens ›
   Fine-grained tokens › « Generate new token ». Nom : `Portfolio` ; expiration : la plus longue proposée (à
   l'expiration, tu en recrées une) ; Repository access : « Only select repositories » › ton dépôt ; Permissions ›
   Repository permissions › **Contents : Read and write**. Génère, copie la clé (elle ne s'affiche qu'une fois).
   Ne la mets dans aucun fichier du site et ne la partage pas.
6. **C'est prêt** : va sur l'adresse du site suivie de `/admin/` et choisis « Se connecter avec un jeton »
   (Sign in with Token), colle la clé. Ton navigateur s'en souvient ; sur un autre appareil, recolle-la.

Chaque fois que tu enregistres dans le back end, il envoie la modification sur GitHub et le site se met à jour
tout seul en une à deux minutes (parfois un peu plus). Si tu ne vois pas le changement, recharge la page en
forçant (Ctrl + F5 sur Windows, Cmd + Maj + R sur Mac).

## Mettre à jour le site après une retouche
Quand je retouche le site, je t'envoie un petit zip qui ne contient que les fichiers modifiés, rangés dans leurs
dossiers. Décompresse-le, puis sur la page du dépôt « Add file › Upload files » : glisse tout son contenu
(fichiers et dossiers), puis « Commit changes ». GitHub remplace les fichiers de même nom et ajoute les nouveaux,
sans toucher au reste. Une à deux minutes plus tard, recharge ton site (Ctrl+F5).
Ne renvoie jamais le dossier `content/` d'un zip complet : il écraserait ce que tu as modifié dans le back end.

## Ton adresse claudiatessier.pro
Une fois le site en ligne sur GitHub Pages (étapes ci-dessus ; le nom du dépôt n'a alors plus d'importance) :
1. **Le nom de domaine** : `claudiatessier.pro`, acheté chez un registraire.
2. **Le protéger** (conseillé) : photo de profil › Settings › Pages › « Add a domain », tape `claudiatessier.pro` :
   GitHub affiche un enregistrement TXT ; ajoute-le dans la zone DNS du domaine (étape 4), puis « Verify ».
   Personne d'autre ne pourra alors publier un site GitHub à ton adresse. Garde ce TXT.
3. **Le relier au dépôt** : dans le dépôt, Settings › Pages › « Custom domain » : `claudiatessier.pro`, Save
   (GitHub ajoute un fichier `CNAME` dans le dépôt : laisse-le).
4. **La zone DNS** (chez OVHcloud : Noms de domaine › claudiatessier.pro › Zone DNS) :
   - supprime les enregistrements A et AAAA existants de la racine (sous-domaine vide) et de `www`, et le CNAME de
     `www` s'il y en a un (ce sont ceux de la page d'attente du registraire). Ne touche pas aux MX (e-mails) ;
   - ajoute 4 enregistrements **A** pour la racine (sous-domaine vide) : `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153` ;
   - ajoute un **CNAME** pour `www` vers `claudiatessier.github.io.` (ton adresse GitHub Pages, sans le nom du dépôt) :
     `www.claudiatessier.pro` renverra vers `claudiatessier.pro`.
5. **Le cadenas** : la propagation prend de quelques minutes à 24 heures. Quand Settings › Pages indique que le
   domaine est bon, coche « Enforce HTTPS » (le certificat peut demander encore un peu de temps).

Le site est alors à `https://claudiatessier.pro` et le back end à `https://claudiatessier.pro/admin/` (la même clé
marche). L'adresse `claudiatessier.github.io/portfolio` renvoie vers claudiatessier.pro. Le lien « Voir le site » du back end
pointe déjà vers `https://claudiatessier.pro` (réglage `site_url` dans `admin/config.yml`).

**Autre possibilité : Netlify.** Depuis septembre 2025, son offre gratuite donne 300 crédits par mois et chaque
mise en ligne en coûte 15 (chaque enregistrement dans le back end en est une), plus un peu de crédit pour les
visites ; une fois les crédits épuisés, le site attend le mois suivant (ou une offre payante). Les nouveaux sites
gratuits affichent aussi un badge Netlify. Pour l'utiliser quand même : crée le dépôt GitHub (étapes 1 à 3), puis
sur netlify.com « Add new project › Import an existing project › GitHub », laisse la commande de build vide et le
dossier de publication sur « . », « Deploy » (rends ensuite le projet public). Connexion au back end : la clé de
l'étape 5, ou le bouton « Se connecter avec GitHub » après avoir créé une OAuth App sur GitHub (Settings ›
Developer settings › OAuth Apps, adresse de retour `https://api.netlify.com/auth/done`) et collé son Client ID et
son Client secret dans Netlify (Project configuration › Access & security › OAuth › Install provider › GitHub).

## Nom, icône et aperçu du lien
- Le nom dans l'onglet du navigateur est « Claudia Tessier ». La phrase qui l'accompagne dans Google et dans les
  aperçus de lien est : « Portfolio – Design, marketing, vidéo, stand design et réseaux sociaux. »
- L'icône de l'onglet est ton logo « ca » en couleur (`assets/icons/`, plus `favicon.ico` à la racine du site).
  Sur iPhone, quand on ajoute le site à l'écran d'accueil, c'est la version sur fond clair (`apple-touch-icon.png`).
- Quand on partage ton adresse (WhatsApp, LinkedIn, Messages…), l'aperçu montre la scène d'accueil
  (`assets/img/partage.jpg`, 1200 × 630 px), ton nom et la phrase ci-dessus. Les réseaux gardent parfois l'ancien
  aperçu quelques jours en mémoire.
- Pour changer l'un d'eux, demande-moi : ils sont dans l'en-tête d'`index.html`.

## Utiliser le back end (`/admin`)
- **Rubriques › Print, Web, 3D, Illustration ou Vidéo** : le titre, l'icône et le texte de la rubrique, puis la
  liste des **dossiers**. Chaque dossier a un nom, un texte et sa liste de **projets**. Chaque projet a un titre,
  un texte, un client, une année, une image de couverture (sa vignette dans la grille) et le **contenu de sa
  fiche**, bloc par bloc, dans l'ordre :
  - « Image pleine largeur » : idéal pour une image en paysage ;
  - « Deux images côte à côte » : idéal pour deux portraits (elles prennent les proportions de la première) ; sur
    un téléphone tenu droit, elles passent l'une sous l'autre, chacune en pleine largeur et à ses propres proportions ;
  - l'espace entre deux blocs est le même que l'espace entre les deux images d'une paire ;
  - « Modèle 3D » : un fichier `.glb` que le visiteur fait tourner (souris ou doigt) et zoome ; il tourne tout
    seul après quelques secondes, éclairé comme en studio avec une ombre douce. Depuis SketchUp : Fichier ›
    Exporter › Modèle 3D › « GLTF Binary File (*.glb) ». Depuis Blender : Fichier › Exporter › glTF 2.0, format
    « glTF Binary » (coche « Compression » pour un fichier plus léger). Vise moins de 20 Mo : au-delà le
    chargement devient long pour le visiteur, et GitHub refuse tout fichier de plus de 100 Mo (textures en 2048 px
    au plus, objets cachés supprimés). Dans le projet « Google Summit », le modèle actuel est provisoire (ton logo
    en 3D) : remplace-le par ton stand. Ce bloc marche dans toutes les rubriques, pas seulement 3D ;
  - « Vidéo » : un fichier MP4, ou un lien YouTube ou Vimeo ;
  - « Intégration » : l'adresse « embed » d'un autre site (Sketchfab, Figma, Behance…).
  Les flèches de chaque liste permettent de réordonner dossiers, projets et blocs. La catégorie affichée sur la
  fiche est le nom du dossier. Le nombre de projets sous chaque dossier se calcule tout seul.
- **Réglages › Page About** : titre (un retour à la ligne = une nouvelle ligne), texte, illustration, numéro,
  mail, lieu, logiciels (nom + icône), compétences, liens (nom, adresse, icône), langues et centres d'intérêt.
  Les tuiles Claude et ChatGPT sont faites avec tes fichiers SVG (`uploads/outil-claude.svg`,
  `outil-chatgpt.svg`). Dans « Liens », l'icône du Book est un petit livre ; celles de Behance, LinkedIn et
  Linktr.ee sont provisoires : remplace-les par les icônes officielles (SVG ou PNG carré). Les animations de l'illustration (clignements, sourire, chat qui ronronne) sont
  faites pour l'illustration actuelle : si tu en choisis une autre, elle s'affiche sans animation (les calques
  sont à refaire pour la nouvelle image).
- **Réglages › Page CV** : le titre, la ligne sous le titre, ton CV en PDF (le bouton « Télécharger le CV »
  donne toujours le fichier choisi ici), tes coordonnées et le texte du CV. Dans le texte : « Titre 2 » pour une
  grande partie (Profil, Expériences…), « Titre 3 » pour un poste ou un projet, une ligne tout en italique pour
  les dates (elle s'affiche en gris), des listes à puces ou numérotées, du gras et des liens.
- **Réglages › Contact et musique** : le lien du bouton Contact et du nénuphar (Linktree), ta musique en MP3
  et son volume.
- Les photos envoyées sont converties en WebP et réduites à 2400 px de large au plus : pas besoin de les
  préparer. Pour les icônes et l'illustration About, garde un PNG détouré.
- Les espacements (icône → titre → texte) sont fixés par le site : ils restent identiques quel que soit le texte.

## En-tête
- Logo (en haut à gauche) : ton logo SVG extrudé en verre 3D et rendu en temps réel (section 9 du script,
  objet `Glass3D`). Il est immobile, légèrement de trois quarts (`restAngle`) ; au survol il tourne sur lui-même
  (un tour en ~3 s, `VMAX`), se remplit légèrement des couleurs de ton logo couleur (`assets/img/logo-fill.webp`)
  et ses reflets arc-en-ciel s'intensifient ; quand la souris s'en va, il finit son tour en douceur et revient
  de face. Taille : `L3LOGO` (77 px de large). Pour changer de logo, remplace le tracé dans `LOGO_PATH`
  (l'attribut `d` du SVG, un seul tracé plein). Avec « réduire les animations », il ne tourne pas ; sans WebGL2,
  le logo dessiné `ui-logo-off.webp` (et `ui-logo-on.webp` au survol) prend sa place.
- Sur la version mobile (écran plus haut que large, ou écran tactile sans souris), le logo tourne tout seul,
  en continu (un tour en ~6,6 s, `VAUTO`), sans attendre le survol (`spinMQ` dans la section 9 du script).
  Il se met en pause quand une fenêtre est ouverte par-dessus.
- Menu (au centre) : Outfit SemiBold 20 px en blanc (police dans `assets/fonts/`, licence libre SIL OFL fournie
  à côté). Chaque entrée est reliée à son élément du décor par `data-target` : survoler l'entrée anime l'élément,
  survoler l'élément allume l'entrée. Print → livres et pomme, Web → kakemono et cible, 3D → maison,
  Illustration → chevalet, Vidéo → caméra et cœurs, Contact → nénuphar, sushis et icônes, About → toi,
  CV → bouteille à la mer. La lueur est le `text-shadow` de `.hdr__nav a:hover`.
- Son (en haut à droite) : interrupteur dans la matière du bouton menu ☰ (bloc « interrupteur du son » du CSS) :
  sur OFF la gélule est transparente, cerclée de blanc ; sur ON elle prend le blanc dépoli un peu transparent du
  bouton menu. La bille est un palet du même verre 3D que le logo (`Glass3D.bead` : faces plates, bords arrondis,
  même épaisseur et mêmes reflets irisés que le logo à l'écran) ; elle glisse avec un petit rebond et s'étire
  comme une goutte ; elle se recale au demi-pixel près pour rester bien au milieu de la gélule à tous les zooms
  d'écran (125 %, 150 %…). Sans WebGL2, c'est une bille blanche. Il est sur « SOUND ON » par défaut ;
  le choix du visiteur est gardé d'une visite à l'autre. Les ondes s'animent tant que le son est activé.
  La musique choisie dans le back end démarre dès l'arrivée quand le navigateur le permet ; sinon (cas le plus
  courant pour un nouveau visiteur : les navigateurs bloquent le son tant qu'on n'a pas touché la page), elle part
  au tout premier clic, toucher ou touche, n'importe où sur la page, interrupteur compris. Elle arrive en fondu,
  s'arrête en fondu sur « OFF » et se met en pause quand l'onglet est caché.
- Sur téléphone et petite tablette (moins de 860 px de large), le menu se range derrière un bouton ☰.

## Modifier
- Noms des rubriques (lus par les lecteurs d'écran) : attributs `aria-label` des `<path class="hit">`
  et objet `labels` au début du script ; ce sont les mêmes que les entrées du menu.
- Vitesse et amplitude des animations : blocs `@keyframes` et variables `--t` (durée) / `--dx` (amplitude de la brume)
  dans le CSS. Pour les nuages du ciel, `--x0` → `--x1` donnent le trajet. Les nuages de gauche et du milieu
  ne forment qu'un calque (`.cloud--lm`) : ils glissent ensemble et leur raccord reste celui du dessin. Les nuages voisins du chignon ne glissent que vers lui, pour passer derrière.
- Les positions sont en « pixels de l'illustration » (image de 1413 × 704) : `--x`, `--y`, `--w`, `--h`.
  Pour l'accueil sur téléphone, ce sont des pixels de l'illustration MOBILE agrandie (1080 × 2340).
- Profondeur (parallaxe) : objet `depth` de la configuration au début du script. `fx` / `fy` = déplacement du
  premier plan (toi et le chat), `bx` / `by` = déplacement des nuages du fond, en pixels de l'illustration.
- Salut : objet `wave` (`lift` = angle de l'avant-bras levé, `arm` = balancement de l'avant-bras, `swing` = coucou
  de la main). Les yeux fermés du sourire sont l'image `assets/img/eyes-happy.webp`.
  La main ouverte est l'image `assets/img/hand-open.webp`. `armrest.webp` montre ton bras tel qu'il est dessiné au
  repos (son ombre sur la robe, le bout des doigts sur l'ordinateur) : il s'efface quand tu lèves le bras.
- Cible et fléchette : `kakemono-2.webp` est le kakemono avec sa cible (un petit trou au centre) et `arrow-2.webp`
  la fléchette entière, pointe comprise. La fléchette est rangée dans une boîte coupée au ras de la face de la cible
  (`.kakemono__dart`, dont le `clip-path` est calculé par build_html.py) : sa pointe disparaît dans le centre et
  ressort quand elle recule. `.kakemono__shade` est l'ombre du trou sur la tige, visible quand la fléchette est
  plantée. À l'impact, la cible et la fléchette tremblent ensemble.
- Eau, végétation et herbe : elles bougent dans le petit programme WebGL du script (section « 1. »). Les zones
  viennent de `assets/img/scene-mask.webp` (rouge = eau, vert = brume, bleu = plantes et arbres qui se balancent)
  et de `assets/img/scene-grass.webp` (blanc = prairies où passe le vent).
  L'amplitude du balancement se règle avec `sw * 1.8`, l'intensité des reflets sur l'eau avec `glint * .32`,
  celle des vagues de vent sur l'herbe avec `c * .11` (luminosité) et `sheen * .45` (les brins qui se couchent).

## Interactions
- Curseur : une flèche en verre liquide, dans le style du logo, qui déforme réellement ce qu'elle survole
  (filtre SVG `#lg-lens` appliqué à l'arrière-plan ; reflets et bord irisé dans `assets/img/ui-cursor.webp`).
  La force de la déformation se règle avec les trois `scale` du filtre (20 / 23 / 26 : un par couleur, d'où les
  légers liserés colorés du verre). La déformation fonctionne dans Chrome, Edge, Opera et Brave ; Safari et
  Firefox affichent le même verre, légèrement flouté, sans déformation. Elle grossit un peu sur les éléments
  cliquables et ne s'affiche qu'avec une souris ; sur écran tactile rien ne change.
- Toi : au survol (ou au toucher sur mobile), tu salues avec un grand sourire ; un clic ouvre « About ».
- Le chat : il ronronne et des petits cœurs s'envolent. C'est le seul élément sans pop-up.
- Avec le réglage « réduire les animations » du système, la parallaxe et les mouvements sont coupés ;
  seuls les changements d'expression restent.

## L'heure et la météo de Paris
- Le décor suit la vraie position du soleil à Paris, calculée dans la page (aucun service nécessaire). Le jour, ton
  illustration reste exactement telle que tu l'as dessinée. À l'aube et au coucher, les couleurs sont franches et
  saturées (violet en haut, rose, pêche et orangé à l'horizon). L'heure bleue est violette et saturée, et la nuit garde
  exactement ses couleurs, sans s'assombrir davantage : étoiles, et une lune blanche avec un halo (un croissant ou une
  lune pleine selon sa vraie phase, avec son reflet sur l'eau). Le ciel et les nuages restent lisses quand ils
  s'assombrissent. La nuit, les nuages sont opaques (les étoiles ne passent plus au travers) et prennent une teinte
  lavande, comme éclairés par la lune. Les passages se font en douceur et changent avec les saisons.
- Le soleil (le jour, plus bas et orangé à l'aube et au coucher) ou la lune (la nuit) est toujours visible, même par
  temps couvert, sous la pluie ou l'orage. Clic (ou Entrée) dessus : le décor passe en fondu à l'ambiance suivante
  (aube, jour, vent, pluie, neige, coucher, heure bleue, nuit, nuit nuageuse, pluie de nuit, orage) ; après le tour
  complet, il revient à l'heure et à la météo réelles de Paris. Au chargement, c'est toujours la réalité. Le reflet de
  la lune sur l'eau s'élargit en approchant et se défait en petits traits (perspective), sur ordinateur et téléphone.
- Écran plus haut que l'illustration (16:10, 4:3) : le ciel et l'eau se prolongent en haut et en bas, rendus en
  direct comme le reste du décor (pluie et lumière comprises), au lieu d'une bande de couleur unie.
- Retirés : le brouillard (il s'affiche en ciel couvert) et la neige de nuit (une nuit de neige s'affiche en nuit
  nuageuse ; la neige de jour reste).
- Rien n'est ajouté ni déplacé parmi les éléments cliquables, et rien n'est écrit sur l'accueil. La nuit, ils restent
  nets et lisibles, sous une légère lumière de lune. Les fenêtres de la maison s'allument avec un halo chaud, l'écran
  de la caméra et l'ordinateur éclairent doucement, les fleurs du décor brillent en rose et violet, et des lucioles
  dorées flottent dans la scène (pas quand il pleut ou neige).
- Détourage : la nuit, les éléments sont plus lumineux que le décor. Aucun morceau de sol ne reste donc dans un
  détourage (ombre sous le kakémono, herbe entre les pieds du chevalet, sol à côté de la maison) : ce sol fait partie du
  décor, repris de ton dessin d'origine, et prend la même lumière que le reste. Sous le bord de chaque élément, le décor
  reprend la couleur du fond juste à côté, pour qu'aucun liseré clair n'apparaisse. Il reste un calque `-skirt` sur
  téléphone (le chevalet) ; il s'efface quand il neige.
- Bords des éléments : dans chaque pixel du bord, la part de fond qui venait du dessin d'origine est retirée (le pixel
  garde la couleur de l'objet et devient un peu transparent). Les nuages du ciel et la petite colline devant eux sont
  redécoupés à partir de ton dessin (contours doux, sans liseré) ; le bord droit du kakémono est une ligne nette ; les
  pieds du chevalet, le coin de l'ordinateur et le trou des créoles sont repris ; la bouteille a une ligne d'eau nette. Plus de liseré jaune ou clair autour du chevalet, du chat,
  des livres ou de toi la nuit. Les trous de tes créoles laissent voir le décor, le capot de l'ordinateur a retrouvé son
  liseré blanc, et les contours de ton bras, des nuages-coussins et des nuages du ciel sont lissés (ordinateur et
  téléphone).
- Détourages repris d'après tes PNG (round 42) : la maison (ordinateur et téléphone) a le socle et le bas des murs de
  ton PNG `STAND_3D` (bord net, plus de sol déchiré ni de liseré vert) ; les pieds du trépied de la caméra sont droits
  et nets ; le chevalet a retrouvé l'espace vide entre son pied arrière et la tablette (comme dans `ILLUSTRATION`) ;
  le crayon, la règle et le pinceau sont ceux de ton PNG, aux couleurs du décor (`tools.webp`, 2x) ; les livres, le
  kakémono, l'écran, les cœurs, la pomme et les étincelles ont des bords propres ; les petits points parasites sont
  partis. La neige posée sur les éléments suit ces nouveaux contours, et le halo de survol de la maison sur téléphone
  ne couvre plus les sapins voisins.
- Nuages du ciel : ce sont maintenant les nuages peints de ton dessin pour téléphone (doux, crème et pêche), détourés
  en douceur depuis sa version 4x (`mobile/src_x4.png`) : le grand nuage de gauche (`cloudLM`, complété à gauche avec
  son propre bout, retourné), le nuage rond de droite (`cloudR`) et le petit nuage plat, à côté de chacun. Sur téléphone,
  les nuages des temps couverts (`cloud-m`, `cloud-s`) sont les mêmes nuages, retournés. Ils sont un peu plus nets que
  l'écran ne le demande : aucun pixel visible. La nuit ils passent au lavande, au coucher à la pêche, comme le reste.
  Le grand nuage de droite est descendu de 32 unités (`layout.json`, `cloudR`) : il passe sous le menu (le mot
  « About » reste lisible) et derrière la colline.
- Colline derrière la maison : son contour suit exactement ton tracé (`tracé montagne`). Le calque `hillfront` couvre
  toute la colline, donc les nuages passent toujours derrière elle, sans trou ni morsure ; le décor suit le même
  contour, et les deux traits clairs sur son flanc droit sont effacés.
- Intégration : à partir du coucher et la nuit, une ombre douce se pose sous le kakémono, la maison, le nénuphar et la
  bouteille (calques `.cshadow`), et le bas de ces éléments s'assombrit un peu (calques `.ao`). La bouteille est en
  verre transparent : on voit l'eau à travers, et sa base se fond dans l'eau. Le jour, rien ne change.
- La météo vient d'Open-Meteo (gratuit, sans clé). Le navigateur du visiteur la demande au chargement puis toutes les
  15 minutes, et la garde 20 minutes. Nuages (nuages en plus), pluie (gouttes et ronds sur l'eau),
  neige (flocons ; le sol, les sapins et la colline derrière la maison se couvrent de neige ; le toit, la cheminée et
  le perron de la maison, et des coussins de neige arrondis sur le haut du kakémono, du chevalet, de la caméra, de
  l'écran, des livres (la neige suit la couverture quand elle s'ouvre), des icônes et du bouchon de la bouteille ;
  rien sur les sushis ni la pomme. Les calques de neige s'appellent `snow2-…`), brouillard, orage (un éclair de temps en temps, jamais en mouvement réduit), vent (la végétation bouge
  plus ou moins). Si le service ne répond pas, le décor suit seulement l'heure.
- Licence : les données d'Open-Meteo sont sous licence CC BY 4.0, qui demande de les citer. Le crédit est une petite
  ligne sous tes coordonnées, dans la fenêtre About. L'offre gratuite est réservée à un usage non commercial (par
  exemple un site personnel sans publicité ni abonnement) ; si ton site devient un outil commercial, regarde leurs
  offres payantes.
- **Aperçu** : ajoute à l'adresse `?heure=21:30`, `?date=2026-06-21`, `?meteo=pluie` (soleil, eclaircies, couvert,
  bruine, pluie, averse, forte-pluie, neige, forte-neige, orage, grele, vent) ou `?vent=40`, et
  combine-les avec `&` : `https://claudiatessier.pro/?heure=14:00&meteo=pluie`. Ou une ambiance du cycle :
  `?etat=aube` (aube, jour, vent, pluie-jour, neige-jour, coucher, heure-bleue, nuit, nuit-nuages, pluie-nuit, orage).
- Réglages (dans `index.html`, section 13 du script) : les couleurs de chaque moment (`DAY` pour le plein jour, `EVE`
  pour le soir et `MORN` pour le matin, rangés par hauteur du soleil en degrés : `tint` pour la lumière de lune,
  `ff` pour les lucioles, `fl` pour les fleurs, `co` pour l'opacité des nuages, `cb` / `cs` / `cp` / `ch` pour leur
  luminosité, saturation, sépia et teinte, `ao` pour les ombres sous les éléments) et l'effet de chaque météo
  (fonction `compute`). Le cycle du soleil et de la lune est la liste `STATES` (hauteur du soleil, temps, vent).
- La nuit, la brume claire que le dessin laissait autour des objets s'efface (masque dans le bleu de
  `scene-grass.webp`), pour qu'aucun halo pâle n'entoure le kakémono ou les autres objets.
  La position de la lune est le réglage `moon` de chaque scène (section 1).
- Images : chaque adresse d'image dans `index.html` porte une petite empreinte (`?v=…`). Quand une image change, son
  empreinte change aussi et les navigateurs la rechargent au lieu de garder l'ancienne en mémoire.

## Accueil sur téléphone
- Dès que l'écran est plus haut que large (rapport inférieur à 4/5 : téléphones, tablettes tenues droites,
  fenêtre très étroite), l'accueil affiche ton illustration MOBILE à la place du paysage. Elle a été passée en HD,
  et prolongée d'un peu de ciel en haut et d'eau en bas pour couvrir tous les formats d'écran sans bande vide.
- Mêmes interactions que sur ordinateur : chaque élément s'illumine et s'anime au survol (avec une souris ; au
  toucher sur téléphone) et ouvre sa rubrique (kakemono → Web, chevalet → Illustration, maison → 3D, caméra → Vidéo,
  livres → Print, bouteille → CV, toi → About, nénuphar → Linktree).
- Le kakemono, le chevalet, la caméra, les livres et le nénuphar aux sushis sont **exactement ceux de la version
  ordinateur** : mêmes détourages, mêmes animations, même surbrillance (le même code). Ce sont les mêmes objets que
  dans ton dessin MOBILE : chacun a été mesuré sur ton dessin (position et taille) et la version ordinateur est posée
  à sa place, à son échelle. La fléchette recule et se replante (la cible reste nette pendant qu'elle est partie) ;
  les crayons se dandinent, un reflet passe sur la toile, des gouttes de peinture s'envolent ; la caméra bouge un peu,
  son voyant REC clignote, un reflet passe sur l'objectif, l'avatar parle, la vidéo avance, les cœurs battent et des
  likes s'envolent ; la couverture du livre bleu s'ouvre sur sa reliure et soulève la pomme ; les icônes sautent
  l'une après l'autre, le nénuphar flotte et des ronds se forment dans l'eau.
- Seule différence avec l'ordinateur : ton pot à crayons (il n'existe que sur le dessin MOBILE). Il est découpé dans
  ton dessin en deux morceaux : l'arrière (bord et intérieur) sous les crayons, l'avant par-dessus ; les crayons de la
  version ordinateur sont plantés dedans et s'y dandinent.
- Là où un calque de l'ordinateur contenait un bout du fond de son dessin (le ciel entre les pieds du trépied,
  l'herbe sous la tablette du chevalet), ce bout montre maintenant le fond de ton dessin MOBILE au même endroit.
- Ton salut est aussi celui de l'ordinateur : ton dessin de bureau est le même que ton dessin MOBILE (même pose).
  Ton avant-bras, ta main qui tape, ta main ouverte et l'ombre de ton bras sur la robe sont les calques de
  l'ordinateur, avec la même animation ; le haut de ton bras, ton coude, la robe et l'ordinateur sous l'avant-bras
  viennent aussi de ton dessin de bureau (le coude est rond et reste attaché quand tu lèves le bras). Ton visage
  (yeux, sourire, joues) reste celui du téléphone.
- La maison (fenêtres qui s'allument, cheminée qui fume), la bouteille (elle flotte) et le chat (il ronronne, ferme
  les yeux, des petits cœurs s'envolent) restent découpés dans ton dessin MOBILE. L'eau ondule et les étoiles du
  kakemono scintillent.
- Tes yeux et ceux du chat clignent comme sur la page About : dans chaque œil, la paupière du haut descend et
  celle du bas remonte, et un anneau de la même peau (ou du même pelage) se fond autour de l'œil quand il se ferme :
  aucun contour ne se voit. Le trait des yeux fermés du chat apparaît une fois les yeux clos.
- Le décor (`m-scene-4.webp`) est ton dessin sans ses éléments. Sous les cinq objets repris de l'ordinateur, le fond
  a été refait avec une large marge (le liseré clair autour de chaque objet dans ton dessin est parti aussi) : quand
  une pièce bouge (une icône qui saute, la fléchette, la pomme…), on ne voit que le fond, jamais un contour ni un
  trait. L'eau et le vent sur l'herbe sont calculés sur ce décor : ils ne touchent aucun élément.
- Surbrillance de la maison, de la bouteille, de toi et du chat : halos déjà dessinés (`m3-…-halo.webp`), posés
  sous le calque et qui apparaissent en fondu.
- Fichiers : `assets/img/m/` — `m-scene-4.webp` (le décor), `m-scene-mask-4.webp` et `m-scene-grass-4.webp` (zones
  de l'eau et de l'herbe), `m4-pot-back.webp` et `m4-pot-front.webp` (le pot), `m4-camera.webp` et `m4-easel.webp`
  (la caméra et le chevalet de l'ordinateur avec le fond de ton dessin entre les pieds), les calques `m3-…` (maison,
  bouteille, le chat, avec leurs halos), `m4-girl.webp` (toi, avec ton bras du dessin de bureau), tes paupières et tes
  yeux rieurs (`m3-girl-lids-…`, `m3-girl-eyehalo`, `m3-girl-happy`), ceux du chat (`m3-cat-…`). Les autres calques
  sont ceux de l'ordinateur (`assets/img/`). Scripts : `mobile/r27/align.py` (où est chaque objet dans ton dessin),
  `mobile/r27/scene_r27.py` (décor, pot, zones de l'eau), `mobile/r27/girl_r27.py` (ton bras), `mobile/scene_r26.py`
  (maison, bouteille, le chat), `mobile/eyes_r26.py` (yeux).
- Chaque appareil ne télécharge que le décor qu'il affiche : le téléphone ne charge pas le grand paysage,
  l'ordinateur ne charge pas la version téléphone. Si on tourne le téléphone, l'autre scène prend le relais.

## Fenêtres (Print, Web, 3D, Illustration, Vidéo, About)
- Un clic sur une rubrique, dans le menu ou dans le décor, ouvre sa fenêtre : même cadre que la référence 6G
  (marges, colonne de gauche fixe, colonne de droite qui défile), mesures prises sur tes maquettes. Trois vues :
  **Dossier** (les dossiers, 4 par ligne), **Projet** (les vignettes, 2 par ligne), **Fiche projet**.
- Les pastilles : rose = fermer, jaune = revenir en arrière (dossier ← fiche, rubrique ← dossier), vert = agrandir
  la fenêtre. À côté, le chemin d'accès (Accueil › Print › Brochure › Google Summit) : chaque étape se clique,
  « Accueil » ferme la fenêtre ; sur téléphone, il commence à la rubrique et le dernier titre se coupe s'il est long. La touche Échap, un clic à côté de la fenêtre et le logo ferment aussi. Le bouton « précédent »
  du navigateur fonctionne.
- Chaque vue a sa propre adresse, à partager : `#3d`, `#3d--stand-design`, `#3d--stand-design--google-summit`,
  `#about`, `#cv` (fabriquées à partir des titres, sans accents).
- Marges : `--padDots` place les pastilles près du bord, comme une fenêtre iOS ; `--padL` est la marge du contenu,
  la même à gauche, à droite et entre les colonnes (`--padR` suit `--padL`).
- Fiche projet : client, catégorie et année sont calés en bas de la colonne de gauche, au-dessus du logo,
  comme sur la fiche de référence ; si le texte est long, la colonne de gauche défile d'abord. Proportions de la
  fiche 6G : colonne de texte plus large (`--col` de `.view-fiche`), images sur environ 54 % de l'écran.
- Images d'une fiche : toujours entières, jamais recadrées (largeur de la colonne, hauteur libre). Deux images
  côte à côte gardent chacune leurs proportions : elles ont la même hauteur et se partagent la largeur. Un clic
  (ou Entrée) ouvre l'image en grand au centre de l'écran ; flèches ou glisser du doigt pour la suivante, Échap,
  clic ou croix pour fermer.
- Dossier : verre irisé ; au survol il s'entrouvre et les vignettes de ses projets en sortent comme des pages.
- Défilement : les blocs montent en douceur à leur arrivée, flottent légèrement comme sur l'eau pendant qu'on
  défile, et le logo prend de l'élan. La molette au-dessus de la
  colonne de gauche fait défiler la colonne de droite. La barre de défilement fine se tire à la souris.
- Logo en bas à gauche : le même verre 3D que dans l'en-tête ; il tourne tout le temps, plus vite au survol,
  et se remplit de tes couleurs au survol.
- Modèle 3D : le lecteur (model-viewer de Google, libre) n'est chargé que sur une fiche qui en contient un. On le
  fait tourner en glissant ; la molette zoome après un premier clic sur le modèle, pour ne pas gêner le
  défilement de la page ; sur téléphone, on pince pour zoomer. Le modèle d'exemple est ton logo en couleurs.
- About : même construction que les fiches. À gauche le titre, le texte et tes coordonnées calées en bas ;
  le haut des capitales du titre est aligné sur le haut de l'illustration et de la carte (même marge en haut) ;
  à droite l'illustration et une carte, qui descendent toutes les deux jusqu'à la ligne « Location ». Dans la
  carte, les rubriques se suivent depuis le haut avec le même écart : logiciels (nom au survol, sur une seule
  ligne dès que la carte est assez large), compétences, liens (Book, Behance, LinkedIn, Linktr.ee, chacun avec son
  icône, dans un nouvel onglet), langues et centres d'intérêt ; les boutons « Voir mon CV » et « Me
  contacter » sont calés en bas de la carte (sur téléphone, ils suivent simplement le contenu). La carte ne dépasse jamais la ligne « Location » : sur un écran d'ordinateur peu haut, les centres
  d'intérêt se masquent s'il n'y a pas la place (ils restent sur la page CV). Sur téléphone et dans une fenêtre
  étroite, tout s'affiche à la suite, sous l'illustration.
- Boutons et liens avec une flèche : la flèche est horizontale au repos et se lève (↗) au survol
  (`.arr` dans le CSS). Le bouton « Télécharger le CV » garde sa flèche de téléchargement.
- Animations de l'illustration About, exactement comme sur l'accueil : dans chaque œil, la paupière du haut
  (avec le trait de l'œil fermé sur son bord) descend pendant que celle du bas remonte, et elles se rejoignent
  sous le trait, sans fondu entre deux images ; le halo clair peint autour des yeux s'efface en même temps, et
  tes cheveux ne sont jamais recouverts (même là où la pointe de l'eye-liner touche la mèche), ni tes piercings. Tu clignes des yeux (parfois deux fois). Quand tu souris, tes yeux se
  ferment d'abord comme pour un clignement, puis le trait bascule en arc souriant (des arcs nets, sans crochet
  au coin), avec la même bouche et les mêmes joues roses que l'accueil. Toutes les 9 à 14 secondes le chat
  ronronne (petite vibration, cœurs lumineux) pendant que tu souris : son pelage descend sur ses yeux, puis ses
  deux petits traits d'yeux fermés apparaissent quand ils sont clos ; il ronronne aussi au survol. Calques :
  `uploads/about-claudia-paupiere-haute-3.webp` et `about-claudia-paupiere-basse-3.webp` (les paupières de toi et du
  chat), `about-claudia-chat-yeux-fermes-3.webp` (les traits des yeux fermés du chat),
  `about-claudia-halo-yeux-3.webp` et `about-claudia-halo-chat-3.webp` (la peau ou le pelage autour des yeux),
  `about-claudia-yeux-rieurs-3.webp`,
  `about-claudia-chat.webp`, et leurs réglages dans `assets/about-anim.json` (contours des yeux, course de chaque
  paupière, position de la bouche). Rythme : les fonctions `blink`, `smile` et `purr` dans `aboutFx` du script.
- CV (menu et bouteille) : la page CV, en texte, avec le bouton « Télécharger le CV » (le PDF du back end).
  Son icône est la bouteille telle qu'elle est dessinée dans la scène, qui flotte avec ses ronds dans l'eau
  (`assets/img/cat/cv-bouteille-2.webp`).
- Contact (menu et nénuphar) : vrai lien vers ton Linktree, dans un nouvel onglet.
- Titres des fenêtres : ils ne sont jamais coupés au milieu d'un mot, ils passent à la ligne entre les mots
  (« GOOGLE / SUMMIT »). Seul un mot trop long pour tenir seul sur une ligne commence sa propre ligne et reçoit
  une césure (« PROMOTION- / NEL » sur téléphone).
- Pastilles de la fenêtre : sur téléphone, tablette ou fenêtre étroite, elles sont plus grandes (22 px, avec une
  zone de toucher de 44 px), et sur un écran tactile leur signe (×, <, +) reste toujours visible.
- Sur téléphone, la fenêtre occupe l'écran et tout défile sur une seule colonne. Dans une fenêtre étroite
  (téléphone, tablette tenue droite, panneau latéral), les dossiers gardent la taille qu'ils ont sur ordinateur :
  il y en a autant par ligne que la largeur le permet (2 sur un téléphone, 3 ou 4 sur une tablette), et les
  vignettes des projets passent à deux par ligne dès qu'il y a la place.
- Avec « réduire les animations », les contenus apparaissent sans mouvement et le logo reste immobile.
- Pendant qu'une fenêtre est ouverte, le décor se fige derrière le flou (moins de calcul pour l'ordinateur).

## Tour 43 (janvier 2027)
- **Anglais par défaut, français sur demande** : le bouton `EN · FR` de l'en-tête (et de la barre des fenêtres) change
  la langue ; le choix est gardé en mémoire. Un lien peut forcer la langue : `?lang=fr`.
  - Les textes du site (menu, boutons, messages) sont traduits dans `i18n` (fichier `i18n/i18n.js` du dossier de travail).
  - Tes textes du back end restent écrits en français, sans formulaire de plus : leur version anglaise est dans
    `i18n/en.json` (traduite avec soin pour tout ce qui existe aujourd'hui). Ce que tu ajoutes ensuite et qui n'y est
    pas encore est traduit automatiquement à l'affichage (la traduction intégrée de Chrome si elle est disponible,
    sinon le service gratuit MyMemory), puis gardé dans le navigateur du visiteur. Si la traduction automatique ne
    répond pas, le texte s'affiche en français. Pour une traduction soignée des nouveautés, il suffit de me le
    demander : je mets `i18n/en.json` à jour.
- **Gras et italique dans les textes** : dans le back end, les textes de présentation (rubrique, dossier, projet,
  About, ligne sous le titre du CV) ont maintenant les boutons B et I. Entrée = nouveau paragraphe,
  Maj + Entrée = retour à la ligne.
- **Couleur des dossiers** : chaque dossier a sa couleur (champ « Couleur du dossier » du back end : rose, bleu,
  jaune, menthe, lavande, pêche, vert ou corail ; vide = une couleur donnée automatiquement, dans l'ordre). Le
  dossier en verre et son onglet prennent cette couleur.
- **Voir tous les projets** : sous le texte d'une rubrique, le bouton ouvre tous ses projets sur une seule page
  (`#print--all`) ; chaque projet porte l'étiquette de son dossier, à sa couleur, et les pastilles du haut filtrent
  par dossier.
- **Accueil des fenêtres** : le premier pas du chemin d'accès (« Home » / « Accueil », une petite maison sur
  téléphone) ouvre une page qui réunit tout le menu (`#home`) : Print, Web, 3D, Illustration, Vidéo, About, CV et
  Contact, avec le nombre de dossiers et de projets. La croix rouge et le logo ramènent toujours au décor.
- **Fiches projet** : dans la colonne de gauche, seul le contenu défile ; le logo reste à sa place en bas à gauche
  (le texte s'efface en douceur avant de passer dessous).
- **Reflet de la lune** (d'après ta référence) : un chemin de lumière doré qui part de l'horizon sous la lune, avec
  les fines rides de l'eau, et des éclats clairs et irréguliers qui scintillent autour, plus serrés près du chemin.
  Sur ordinateur et sur téléphone.
- **Téléphone** : la lune et le soleil se posent sous l'en-tête (logo, langue, son, menu), avec de l'air, même
  quand le haut de la scène est rogné par un écran court : ils sont faciles à toucher.

## Tour 44 (janvier 2027)
- **Caméra, chevalet** : redessinés à partir de tes PNG détourés (plus nets). Le trépied a maintenant ses trois
  pieds entiers, qui passent derrière l'écran ; le pied arrière du chevalet sort proprement de derrière la toile.
  Leurs couleurs suivent celles du décor, et la neige est reposée sur leurs nouveaux bords.
- **Maison (icône 3D)** : elle vient maintenant avec ses sapins, ses buissons et son chemin de pierres, comme sur
  ton détourage. Au survol, tout se soulève et s'illumine ensemble ; survoler un sapin ou une pierre allume aussi la
  maison. Au repos, rien ne change : ces éléments gardent la lumière du décor (jour, coucher, nuit, neige). Ils ont
  été retirés de l'image de fond (`scene-bg.webp`, `m/m-scene-4.webp`) et posés dans `house-veg.webp` (et
  `m/m3-house-veg.webp` pour le téléphone, avec un halo de survol redessiné).
- **Petits nuages** : leur base est arrondie (bouts ronds, dessous doux), comme les grands nuages de devant.
- **Reflet de la lune** : il a maintenant la couleur de la lune, blanc violet (il n'est plus doré).
- **Page About = ton bureau d'ordinateur** (dans l'esprit de ton digital planner) : ton décor flouté en fond
  d'écran, des widgets, et un dock en bas avec les icônes des rubriques. Tout vient du back end (About et réglages
  du site), il n'y a rien de nouveau à remplir :
  - « À propos de moi » : ton visage, la ville, le titre, ta bio (gras / italique) et les boutons CV et Contact ;
  - ta photo : l'illustration de l'About (elle cligne des yeux et sourit, le chat aussi), avec une bulle « Coucou ! » ;
  - l'heure à Paris et le ciel affiché sur l'accueil (ensoleillé, coucher de soleil, nuit étoilée…, avec la
    température quand elle est connue) ;
  - « En écoute » : la musique du site (le titre vient du nom du fichier envoyé, « Artiste - Titre.mp3 »), avec un
    bouton lecture / pause relié à l'interrupteur du son ;
  - « Ce que je fais » : tes compétences en liste de tâches cochées (on peut s'amuser à les cocher) ;
  - ton chat : on le caresse, il ronronne et envoie des cœurs ;
  - « Favoris » (tes liens), « Mes logiciels », « Langues » (le niveau entre parenthèses devient une jauge :
    maternelle, C2, B1…), « Ce que j'aime » (tes centres d'intérêt en autocollants) et « Me joindre ».
  Sur téléphone, les widgets se suivent comme sur un écran d'accueil, et le dock reste en bas.

## Tour 45 (janvier 2027)
- **Écran de chargement** : tant que la scène se charge, la page montre ton image floutée avec ton logo en verre
  qui tourne au centre (comme sur l'accueil et dans les fenêtres), puis s'efface en fondu. Plus de page sombre à
  moitié chargée. L'image floutée est intégrée à la page elle-même (elle s'affiche tout de suite).
- **Maison (icône 3D)** : au survol, seuls la maison, ses sapins et ses buissons s'illuminent ; les pierres du
  chemin font de nouveau partie du décor (elles ne s'allument plus et ne sont plus cliquables).
- **Page About** : le dock du bas est retiré, et chaque widget est devenu un objet de ton bureau :
  - « À Paris » : une horloge à aiguilles dans le ciel de l'accueil, qui change avec lui (soleil, coucher de
    soleil, nuit étoilée, pluie, neige, orage), avec l'heure, la date et la météo ;
  - « Ce que je fais » : un nuancier, une pastille de couleur par compétence (« CT 01 », « CT 02 »…) ;
  - « Favoris » : des dossiers posés sur le bureau (un par lien) ;
  - « Mes logiciels » : le widget est plus grand, toutes les icônes tiennent, quel que soit leur nombre ;
  - « Langues » : une discussion où chaque langue dit bonjour (Bonjour !, ¡Hola!, Hello!…), son niveau à côté ;
  - « Ce que j'aime » : des autocollants avec leur petit dessin, sur le capot de ton ordi (logo tête de chat) ;
  - « Me joindre » : une carte postale, ton visage en timbre et le cachet de ta ville ;
  - la musique du site : un autocollant « En écoute » posé sur ta photo (lecture / pause).
  Tout vient toujours du back end : rien de nouveau à remplir. Un centre d'intérêt que je ne connais pas reçoit une
  étincelle ✨, une langue inconnue un 👋.
- **Accueil des fenêtres (Home)** : à gauche, tes raccourcis About (ta tête entière, menton compris), CV et
  Contact ; à droite, chaque rubrique est une grande carte de sa couleur : son objet 3D, et jusqu'à trois de ses
  projets en éventail (ils s'écartent au survol).
- **Tous les projets** : le bouton devient « Voir tous les dossiers » (il ramène aux dossiers de la rubrique), les
  filtres sont retirés, et l'étiquette du dossier sur chaque vignette est noire, texte blanc.

## Tour 45, suite (janvier 2027)
- **Bras** : le contour de l'épaule et du haut du bras (le tatouage tulipe) est lissé, sans liseré clair ni
  pixels, sur ordinateur et sur téléphone (`girl.webp`, `m/m4-girl.webp`).
- **Dossiers** : ils sont tous du même verre translucide, on devine leurs projets au travers. La couleur par
  dossier n'existe plus : le champ « Couleur du dossier » a été retiré du back end.
- **Eau sur téléphone** : le reflet de la lune (et celui du soleil) n'a plus de carrés en damier.
- **Accueil (Home)** : une sixième carte, « Tout », mène à tous les projets de toutes les rubriques (adresse
  `#all`). Sur ses vignettes, l'étiquette donne la rubrique (Print, Web, 3D…) et non plus le sous-dossier.
- **Page About, plus de relief et d'icônes** : chaque widget a son icône d'application (horloge, palette,
  logiciels, bulles, cœur, avion en papier, patte de chat), chaque compétence du nuancier a son petit dessin, les
  widgets sont en verre légèrement teinté et, au survol, se soulèvent et s'inclinent vers la souris avec un reflet.
  Un papillon est posé sur ta photo, quelqu'un « écrit » dans la discussion des langues, l'horloge a un cadran en
  relief, et les dossiers des favoris sont eux aussi en verre translucide.
