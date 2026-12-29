# Journal de bord

## 28 décembre 2026

- **V1** : services surveillés, relevé de 11 fuites, vérification de mot de passe, gestes à faire.
- **V1.1** : scan du rapport de confidentialité iPhone, 5 réglages à vérifier.
- **V1.2** : appli installable et menu en bas.
- **V1.3** : le dernier scan iPhone reste enregistré sur le téléphone et s'affiche sur l'accueil, avec les nouveautés depuis le scan précédent.
- **V1.4** : nouvelle interface en tableau de bord sombre : chiffres clés, accès jour par jour, anneau par type de donnée, classement des applis et des pisteurs, jauge des réglages.
- **V1.5** : analyse des doublons : copies exactes (SHA-256) et photos très proches (empreinte visuelle), comparées sur le téléphone.
- **V1.6** : 119 fuites françaises de 2026, de janvier à décembre, avec recherche et tri par type de donnée ; fuites mondiales de 2026 ajoutées automatiquement ; deux gros boutons sur l'accueil.
- **V1.7** : nouvelle identité bleue, icône cadenas de sécurité entouré de symboles (mail, banque, dossiers, Wi-Fi, alerte) à la place du robot jaune.
- **V1.8** : interface refaite : état général, une recommandation à la fois, six tuiles illustrées et des écrans séparés, avec un menu latéral sur ordinateur.
- **V1.9, audit** : 14 défauts reproduits puis corrigés. Stabilité : mémoire abîmée, comptage des accès de nuit, gros fichiers lus par blocs. Sécurité : pollution de prototype par un rapport piégé, réponses réseau contrôlées, délais maximum, mode hors ligne fiabilisé.
- **V2.0, durcissement** : code séparé en trois fichiers, CSP stricte sans code en ligne, Trusted Types, affichage dans un autre site interdit, accès caméra, micro et position coupés. Attaques simulées : script injecté, HTML injecté, envoi vers un autre site et intégration en cadre, toutes bloquées.
- **V2.1, double sécurité** : guide pour débuter avec Google Authenticator : à quoi ça sert, installation, étapes pour 8 comptes (Google, Instagram, TikTok, Snapchat, PayPal, Amazon, WhatsApp, banque), codes de secours et rappel de ne jamais donner un code. Le code affiché est un exemple tiré au hasard. Vigie n'enregistre que la liste des comptes cochés, sur l'appareil.
- **V2.2, arnaque ou pas ?** : on colle un SMS, un e-mail ou un lien suspect, Vigie montre les signes d'arnaque et quoi faire. Elle vérifie les fausses adresses, l'expéditeur, les liens cachés, les pièces jointes et les phrases pièges. Un e-mail complet peut être ouvert au format .eml. Tout se passe sur l'appareil, rien n'est enregistré. Test sur 20 messages inventés, jamais vus par le moteur : 7 arnaques repérées sur 10, aucune fausse alerte sur 10 messages normaux. Les 3 ratées ont ensuite été ajoutées aux règles.
- **V2.3, un seul bouton** : l'accueil est réduit à un gros bouton « Scanner ». Vigie vérifie les services, le rapport iPhone, les réglages et la double sécurité à la suite, puis propose trois choses à faire au maximum, une par une. Les huit outils restent accessibles dans « Tous les outils ». Menu du téléphone réduit à trois boutons.
- **V2.4, scan plus juste** : la liste de départ proposait 12 services qui avaient tous fuité, elle montre maintenant 24 services courants, touchés ou non. On peut ajouter le sien pendant le scan. Une alerte lue n'est plus affichée en rouge. L'orange est réservé aux vraies alertes. Détecteur d'arnaques : plus de 30 marques ajoutées. Nouveau test sur 20 messages inventés inédits : 7 arnaques repérées sur 10, aucune fausse alerte.
- **V2.5, avis des testeurs** : bouton « Donner mon avis » sur l'accueil et lien « Vigie s'est trompée ? » dans le détecteur d'arnaques. Ils ouvrent un e-mail déjà préparé dans l'appli mail ; Vigie n'envoie rien elle-même.
- **V2.6, accueil moins stressant** : la bannière rouge « 11 alertes à regarder » devient bleue et dit « Alertes à voir aujourd'hui : 11 ».
- **V2.7, capture d'écran** : bouton « Choisir une capture d'écran » sous « Scanner ». Vigie lit le texte de l'image et donne son avis tout de suite, sans rien copier. La lecture se fait sur le téléphone (Tesseract, licence Apache 2.0) : l'image n'est ni envoyée ni enregistrée, et le lecteur est isolé du reste de l'appli. Environ 2,2 Mo à charger la première fois, puis ça marche hors ligne. Test sur 18 captures fabriquées (9 messages, mode clair et sombre) : 16 bien jugées au premier essai, 18 après correction des retours à la ligne.
- **V2.7.1, phrase plus claire** : après un scan, « 11 fuites à regarder » devient « 11 de tes services ont eu une fuite », pour qu'on ne croie pas que la fuite vient du téléphone.
- **V2.7.2, premier essai sur un vrai iPhone** : la lecture d'une vraie capture marche, mais elle a révélé deux défauts, corrigés. En mode sombre, les liens bleus n'étaient pas lus : une arnaque aurait pu passer pour un message normal. Un lien collé dans la case de l'expéditeur n'était pas analysé. Vigie prévient aussi quand elle ne voit aucun lien sur la capture. Test : la vraie capture (quatre liens lus sur quatre) et 20 captures fabriquées avec liens bleus.
- **V2.8, les utilisateurs s'entraident** : on peut noter Vigie (étoiles et mots à choisir), et la note est visible par tous. Quand Vigie repère une arnaque, « Prévenir les autres » signale le faux site ; dès deux personnes, les suivants voient « Déjà signalé 2 fois ». Première partie en ligne du projet : Cloudflare Pages Functions et base D1 dans l'Union européenne. Protections : pas de texte libre, vrais sites impossibles à signaler, un signalement par personne et par connexion, limite d'envois par jour, recherche par les 4 premiers caractères de l'empreinte du site, adresse IP jamais gardée. Testé en ligne depuis deux connexions, avec un site inventé.
- **29 décembre 2026, GitHub** : nouvelles captures des améliorations dans le README (avant/après, SMS analysé, signalements, avis), en français et en anglais.
- **V2.9, un vrai mail d'arnaque raté, puis corrigé** : un testeur a donné à Vigie un vrai faux mail « Doctolib » (kit médical gratuit), et elle a répondu « Aucun signe connu ». Deux causes : le texte important était écrit en gris très pâle, et ce piège n'était pas connu. Chaque capture est maintenant lue deux fois, dont une en comparant chaque point au fond qui l'entoure. Règles ajoutées : faux gagnant, kit gratuit, fausse enquête, récompense à réclamer. Vigie rappelle aussi qu'un bouton peut cacher un lien. Tests : une reproduction du mail et la photo du vrai mail sont repérées ; sur 16 nouveaux messages de cadeaux, 3 arnaques sur 6 repérées avant d'ajouter les pièges manquants, aucune fausse alerte sur les 10 normaux.
- **V3.0, un robot IA et l'arnaque du moment** : quand Vigie n'est pas sûre, on peut demander l'avis d'une IA (Gemma, Cloudflare Workers AI). Rien n'est envoyé sans accord ; numéros, e-mails et fin des liens sont retirés avant. L'IA classe seulement : les conseils affichés sont écrits dans Vigie, et elle ne peut jamais rendre un verdict plus rassurant. Limites : 25 demandes par jour et par connexion, 800 au total, pour rester dans l'offre gratuite. Comparée à Mistral Small sur 24 messages inventés : Gemma 23 bons sur 24, Mistral 19. Ajout du faux mail Doctolib dans « L'arnaque du moment ».
- **V3.1, sept vrais messages** : cinq arnaques et deux mails normaux trouvés sur le téléphone du testeur. Règles : 3 arnaques sur 5, aucune fausse alerte. Robot IA : 5 sur 5, aucune fausse alerte. Pièges ajoutés aux règles : faux recrutement par WhatsApp ou Telegram, fausses alertes de compte et faux gains en anglais. Captures publiées sans nom, adresse ni numéro.
- **V3.2, les deux analyses en un seul bouton** : « Analyser » lance les règles, puis l'IA, et affiche un seul verdict, le plus prudent des deux. L'accord est demandé une seule fois, avant le premier envoi, et on peut arrêter ensuite.
- **V3.3, les codes secrets mieux protégés** : un test avec un vrai SMS de banque a montré que les codes à 4 chiffres n'étaient pas masqués avant l'envoi à l'IA. Les codes et mots de passe écrits dans un message le sont maintenant. Vigie prévient aussi quand un message contient un code secret, et explique ce que fait le bouton « Vérifier avec l'IA ».
- **V4.0, nouveau style** : plus de cadres, du texte et des lignes fines, dans l’esprit de webpulse3d.com. Un cadenas en 3D animé sur l’accueil, qui passe au rouge quand il y a une alerte, et un circuit animé en fond. Les textes et les fonctions n’ont pas changé.
- **V4.1, cadenas et fond faits maison** : le cadenas (œil lumineux, circuits, scan) et la carte électronique du fond sont modélisés en 3D par code avec Blender, pour ce projet.
- **Présentation** : README en anglais et en français, code gardé en privé.
- **Mise en ligne** : appli hébergée sur Cloudflare Pages. Testé en ligne : catalogue Have I Been Pwned (1 067 fuites), base Pwned Passwords, installation hors ligne.

![Scan](captures/scan.png)

Accueil avec le dernier scan (données inventées) :

![Dernier scan sur l'accueil](captures/accueil-scan.png)

Tableau de bord V1.4 (données inventées) :

![Tableau de bord](captures/tableau-de-bord.png)

Doublons V1.5 (images de test) :

![Doublons](captures/doublons.png)

Fuites de 2026, V1.6 :

![Fuites 2026](captures/fuites-2026.png)

Nouvelle icône V1.7 :

<img src="captures/icone.png" width="180" alt="Icône de Vigie">

Interface V1.8 sur ordinateur :

![Ordinateur](captures/ordinateur.png)

![Double sécurité](captures/double-securite.png)

![Arnaque ou pas ?](captures/arnaque.png)

![Résultat du scan](captures/scan-en-un-bouton.png)

Lecture d'une capture d'écran, V2.7 (faux message) :

![Capture d'écran analysée](captures/capture-ecran.png)

Signalements partagés, V2.8 (faux message) :

![Déjà signalé 2 fois](captures/signalement.png)
