# Fiche Pédagogique

## Informations étudiant·e

- **Nom :** Nguyen

- **Prénom :** Thi Thuy Ha



## Profil et connaissances

### Présentation personnelle

// Décrivez en quelques phrases vos objectifs à court terme et à long terme, si vous en avez :

### Compétences

**CODE CRÉATIF**

**GIT ET VERSIONING**

**INTERACTIVITÉ ET RENDU TEMPS RÉEL**

**INSTALLATION ET MISE EN ESPACE**

**PRÉSENTATION ET ARGUMENTATION**



## Projets

### Projet 1

#### Sujet du projet

- **Titre du projet :**
- **Description du projet (environ 150 mots) :**

Le dragon est une figure importante de la culture vietnamienne, liée notamment aux origines et à l’héritage culturel. Ayant grandi avec cette image, je m’intéresse aujourd’hui à la manière dont elle peut être réinterprétée dans un contexte contemporain. Le dragon possède des caractéristiques visuelles particulières, mais son apparence a aussi évolué au fil du temps. Cela m’amène à réfléchir à la relation entre une forme d’origine et ses différentes transformations. Comment conserver les éléments qui permettent de reconnaître une figure, tout en lui donnant une nouvelle identité ? À travers ce projet, je voudrais explorer cette question en laissant une place à l’interprétation personnelle et à la participation du spectateur. L’idée est de montrer qu’une même figure peut donner naissance à différentes versions, sans perdre complètement son lien avec son origine. Le projet s’intéresse ainsi à la transformation, à l’identité visuelle et à la réinterprétation d’un symbole culturel.

#### Thématiques de recherche

- **Thématiques que vous souhaitez explorer :**
- **Pourquoi cette thématique vous intéresse-t-elle ? (environ 100 mots) :**

#### Outils et techniques

- **Outils que vous comptez utiliser (logiciels, langages de programmation, etc.) :** Blender, p5.js/css/html, MindAr, Touchdesigner (?)
- **Techniques spécifiques que vous souhaitez maîtriser ou expérimenter :**

#### Références artistiques

- **Argumentaire expliquant la pertinence de votre projet (environ 150 mots) :**
- **Références artistiques qui inspirent votre travail (livres, artistes, œuvres, etc.) :**
  - Live Texturing of Augmented Reality Characters from Colored Drawings - Disney Research
  - Under the Starry Vault AR
  - The year of the dragon, Nguyen Tu Nghiem



## Actions

### Présentation orale d'un sujet artistique ou design (documentation de recherche)

// Sujet choisi, membres du groupe, date de passage et lien vers votre présentation :

### Accrochage de rendu

// Décrivez ce que vous allez présenter et comment vous comptez le mettre en espace :

### Contribution au logiciel

// Décrivez votre participation à la conception de l'outil commun et votre réflexion sur le sens du logiciel :



## Planification

### Planning de travail

- Établissez un planning des étapes clés de votre projet :
  - **Étape 1 :** date et description
  - **Étape 2 :** date et description
  - **Étape 3 :** date et description



## Commentaires et questions

// Avez-vous des questions ou des préoccupations à propos du cours ou de vos projets ? :

## Journal de bord

Ajoutez une entrée à chaque jour de cours, la plus récente en haut.

### JJ/MM/AAAA

- **Ce que j'ai fait :**
- **Problèmes rencontrés :**
- **Prochaine étape :**
- **Captures / liens :**

23/11/2026
**Context du sujet:** 

Mon projet s'intéresse à la recherche de soi, à la manière dont notre identité se construit et évolue avec nos expériences, tout en gardant un lien avec nos origines.
Thématique: Identité personnelle, origines, mémoire et transformation,...	

**Pourquoi?**
J’ai choisi le dragon parce qu’il fait partie de mon héritage culturel vietnamien. C’est un symbole (populaire/important) qui me permet d’aborder les questions d’origine, de mémoire et d’identité personnelle. Je souhaite aussi explorer sa forme, ses mouvements et ses possibilités de transformation à travers le dessin, l’animation et les outils numériques.

**context principal**:
à la recherche de l’identité personnelle: comprendre d’où l’on vient, ce qui nous définit et comment notre identité évolue avec nos expériences. Le dragon représente un lien symbolique avec mes origines. Il accompagne cette réflexion sans que le projet soit uniquement centré sur la culture vietnamienne.

// Dans les représentations traditionnelles vietnamiennes, le dragon possède généralement un corps long et sinueux, sans ailes. Il peut symboliser la puissance, la prospérité et les origines. Dans de nombreuses représentations occidentales, notamment françaises, le dragon est souvent représenté avec des ailes et associé à une créature dangereuse //
**Je ne cherche pas à reproduire un dragon traditionnel, mais à développer ma propre interprétation.** 

24/11/2026
**Developpement des etapes du projet** 


Le projet commence par l’apparition d’un dragon d’origine, qui représente une image de départ liée à l’héritage et aux origines.
Cette figure se fragmente ensuite en plusieurs éléments, comme si elle se déconstruisait.

Le spectateur intervient alors dans une phase de transformation. Il peut choisir certains aspects visuels du dragon, comme les écailles, la silhouette ou la forme générale, à partir d’un système défini à l’avance.
Ensuite, il explore l’espace et scanne plusieurs points pour activer les fragments du dragon.
Lorsque tous les fragments sont réunis, le dragon se recompose sous une nouvelle forme.

Le dragon final n’est pas une reproduction fidèle d’un dragon traditionnel, mais une réinterprétation visuelle et personnelle.

![screenshot](/source/text.png "text")


**25/11/2026**

J'ai fait la recherche sur l’Image Tracking

- Recherche sur la réalité augmentée accessible depuis un navigateur web, sans installation d’application.
- Découverte de MindAR.js et d’A-Frame.

img tracking script: https://hiukim.github.io/mind-ar-js-doc/  https://www.jsdelivr.com/package/npm/mind-ar 

- Recherche et suivi de tutoriels pour comprendre le fonctionnement de la reconnaissance d’image.
- Création d’un fichier .mind à partir d’une image de référence.
![screenshot](/source/imageconvertarget.png "targetfile")
![screenshot](/source/targetscale10.png "targetfile")


- Premier test avec un ancien modèle 3D de dragon (mal fait donc un peu déplacé)
 ![screenshot](/source/testIMGtracking.png "track")




**27//11/2026**

J'ai fait un interface de création du motif en 2D

- Generate dragon scale
link p5js: https://editor.p5js.org/ThuyHa/full/9R1mwE9gJ
![screenshot](/source/Screenshot%202026-11-27%20120713.png "democodedrawmodel")

Faire un site pour combiner le IMG Scan avec cet interface de creation et chercher comment l'acceder depuis un telephone

- Premier essai avec Ngrok (y a un limite de donnees), puis utilisation de Cloudflare Tunnel.
- Création d’un lien HTTPS permettant d’ouvrir le site et d’utiliser la caméra directement sur un téléphone,,,.

avec ce scripts terminal: .\tools\cloudflared.exe tunnel --protocol http2 --url http://127.0.0.1:5500 
![screenshot](/source/links.png "cloudflare")

Combiner les deux choses deja fait, scanner, apres appuyer Continuer pour passer à l'interface de creation du motifs

![screenshot](/source/trackimg.jpg "track2")
![screenshot](/source/captrackscr.PNG "captrack2")
![screenshot](/source/motifmobi.PNG "motif")

**Prochaine étape :** trouver une manière de dupliquer et appliquer un motif dessiné sur un modèle 3D.



**30/11/2026 - 01/12/2026**

Faire un modele du body (sans ecailles) de dragon avec Blender
- Premier essai en utilisant le UV Mapp ( mais c'est pas comme je veux, (moche et flat T.T))
https://youtu.be/SWzurBQ81CM?si=Mgq9VRa0YLXX0MLs&t=21 

![screenshot](/source/uvmap.png "uv")
![screenshot](/source/uvmapapply.png "uvapply")

- Penser à une nouvelle interface de creation du motif d'ecaille (3D au lieu de 2D)
 ![screenshot](/source/Forme.png "newinterface")
 ![screenshot](/source/dessin.png "newinterface")

- Experimenter avec Geometry Nodes sur Blender pour savoir comment appliquer et dupliquer automatiquement a partir d'un seul motif
 (mais c'est pas trop naturel,... mal mis)

 ![screenshot](/source/testblendernode.png "geometrynode")

- Expérimentation du Raycasting en JavaScript pour appliquer et répartir les motifs sur le corps du dragon. Cette technique permet de détecter les points d’intersection avec la surface du modèle 3D afin de positionner les motifs.

![screenshot](/source/web.png "createmotif")
![screenshot](/source/result.png "appliquersurmodel")

- Test avec telephone
![screenshot](/source/mobi.PNG "mobi")
![screenshot](/source/mobiweb.PNG "result")

**Prochaine étape** : assembler le corps personnalisé avec la tête et la queue du dragon. Étudier le possibilite du rigging et de l’animation du modèle 3D après l’application des motifs créés par l’utilisateur.