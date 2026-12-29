<p align="center"><img src="captures/icone-vigie.png" width="160" alt="Vigie, icône de l'application"></p>

# Vigie

**English** · [Français](#-version-française)

A small security app for your phone that **flags data breaches** affecting the services you use, analyses the iPhone privacy report, and tells you what to do.
The source code is private; this public repository presents **the project, why it exists and how it works**.

**[Open the app](https://vigie-robot.pages.dev/)** (in French, no account needed)

![Vigie home screen](captures/accueil.png)

## The problem

Data breaches keep multiplying in France. Afterwards, people receive fake text messages and calls from fake bank advisers, often without knowing their data leaked or how to react.

## The solution

```mermaid
flowchart LR
    A[Services I use] --> D{Vigie}
    B[iPhone privacy report<br/>.ndjson file] --> D
    C[Password<br/>hashed on the phone] --> D
    D -- breach found --> E[Alert + source]
    E --> F[Steps to take]
    D -- nothing known --> G[No known breach]
```

One **Scan** button runs every check in a row, then shows up to three things to do, one at a time. Behind it:

1. **My services**: tick the services you use; the app flags those hit by a recent breach, with the source.
2. **iPhone scan**: reads the App Privacy Report exported by iOS (microphone, camera, location, tracking domains). The file is processed on the phone and never uploaded; the latest scan stays on the home screen and is compared with the previous one.
3. **Password check**: tells whether a password already appeared in a breach, without ever sending it (k-anonymity: only the first 5 characters of the SHA-1 hash are sent to Pwned Passwords).
4. **Duplicates**: finds exact copies of files and photos (SHA-256) and near-identical photos (perceptual hash), all on the phone. Deletion stays manual: iOS does not let web apps delete files.
5. **Two-step security guide**: explains Google Authenticator to beginners, with steps for 8 common accounts and a reminder about backup codes.
6. **Scam checker**: pick a screenshot (text is read on the phone with [Tesseract](https://github.com/naptha/tesseract.js), Apache 2.0) or paste a suspicious text, email or link, and see the warning signs (lookalike domains, sender mismatch, hidden links, risky attachments, pressure tactics). Runs on the device, except the AI check, if the person agrees; it cannot guarantee that a message is safe.
7. **Emergency**: what to do depending on what leaked (password, bank, contact details, identity).

## A real test: the scam Vigie missed

On 28 December 2026 a tester received a real phishing email: a free "medical kit" using the name of Doctolib, a well-known medical booking service. He gave Vigie a screenshot, and Vigie answered **"No known sign found"**. It was wrong.

<table>
<tr><th>The scam email</th><th>Before: missed</th><th>After: detected</th></tr>
<tr><td><img src="captures/5-arnaque-ratee.png" width="230" alt="The scam email"></td><td><img src="captures/6-avant.png" width="230" alt="Before: missed"></td><td><img src="captures/7-apres.png" width="230" alt="After: detected"></td></tr>
</table>

**Why it failed**

1. The key sentences were written in very pale grey, so the text reader skipped them.
2. The checker only knew a list of tricks, and this one was not on it.

**What changed**

1. Each screenshot is now read twice, once by comparing every pixel with the background around it.
2. New rules: fake prize, free kit, fake survey, reward to claim.
3. A list will always be one step behind, so I added an **AI model** (Gemma, on Cloudflare Workers AI) for scams nobody has listed yet. One button runs the rules, then the AI, and shows the more cautious of the two verdicts. The person is asked once before anything is sent: phone numbers and email addresses are removed first, and Vigie does not store the message.

<table>
<tr><th>Ask the AI</th><th>Its answer</th><th>Scam of the moment</th></tr>
<tr><td><img src="captures/8-demander-ia.png" width="230" alt="Ask the AI"></td><td><img src="captures/9-avis-ia.png" width="230" alt="Its answer"></td><td><img src="captures/10-arnaque-du-moment.png" width="230" alt="Scam of the moment"></td></tr>
</table>

**Measured on 24 made-up messages:** the AI flagged 12 scams out of 12 and wrongly accused 1 normal message out of 12. This is a small test, and it can still be wrong.

*The email shown is a reproduction without personal data. Doctolib has nothing to do with it: its name was misused.*

### Then, seven real messages

The same evening, the tester gave Vigie real messages found on the phone: five different scams and two ordinary emails (Instagram and Google).

<table>
<tr><th>Fake prize</th><th>Fake reward</th><th>Fake storage alert</th><th>Fake job 1</th><th>Fake job 2</th></tr>
<tr><td><img src="captures/11-faux-lidl.png" width="180" alt="Fake prize"></td><td><img src="captures/13-faux-sephora.png" width="180" alt="Fake reward"></td><td><img src="captures/12-faux-cloud.png" width="180" alt="Fake storage alert"></td><td><img src="captures/14-faux-job.png" width="180" alt="Fake job 1"></td><td><img src="captures/15-faux-job-2.png" width="180" alt="Fake job 2"></td></tr>
</table>

| | Scams found | Normal emails wrongly accused |
|---|---|---|
| Rules, before this test | 3 out of 5 | 0 out of 2 |
| **AI model** | **5 out of 5** | **0 out of 2** |
| Rules, after adding the two missed tricks | 5 out of 5 | 0 out of 2 |

The last line is expected, since the rules were corrected with these very messages. The AI had never seen them.

*Names, email addresses, phone numbers and account names are hidden. The brands shown have nothing to do with these messages: their names were misused.*

## What improved

**From the first version to today.** Testing showed the app was too complicated, so the home screen went from a long page to two big buttons.

<table>
<tr><th>Before: V1.3</th><th>Now: V2.8</th></tr>
<tr><td><img src="captures/accueil-scan.png" width="230" alt="Before: V1.3"></td><td><img src="captures/accueil.png" width="230" alt="Now: V2.8"></td></tr>
</table>

**A suspicious text? One screenshot is enough.** Vigie reads the text on the phone, explains the warning signs, and shows whether other people already reported the site.

<table>
<tr><th>1. The fake text message</th><th>2. The verdict</th></tr>
<tr><td><img src="captures/1-faux-sms.png" width="230" alt="1. The fake text message"></td><td><img src="captures/2-verdict-signale.png" width="230" alt="2. The verdict"></td></tr>
</table>

**Public ratings.** Anyone can rate the app, without a name or an account.

<table>
<tr><th>Rate Vigie</th><th>Ratings visible to all</th></tr>
<tr><td><img src="captures/3-noter.png" width="230" alt="Rate Vigie"></td><td><img src="captures/4-avis.png" width="230" alt="Ratings visible to all"></td></tr>
</table>

*Test data: the message, the reports and the ratings in these pictures are made up.*

What real testing fixed: on a real iPhone in dark mode, blue links were not read, so a scam could have looked harmless. All links in that screenshot are now read.

## What I did

- Came up with the idea and chose the features: breach alerts, phone analysis, installable app.
- Directed the development with an AI assistant (Claude), which wrote the code.

## Technical choices

- **HTML, CSS, JavaScript**: no framework, no account, no tracker.
- **PWA**: installs on the home screen and opens offline.
- **Cloudflare Pages** for hosting: live. A small API with a D1 database (EU) stores only star ratings and reported scam sites, so the next person sees "already reported 3 times".

## Limits and status

- Vigie does not detect viruses and cannot read the whole phone: iOS forbids it.
- A breach at a service does not prove that your account is affected.
- Live breach and password lookups tested online; the iPhone scan was tested with simulated data, a real report is still to be tested.

## Author

**jcs-cloud** · [LinkedIn](https://www.linkedin.com/in/jeancharles-simeon-8a33361b2/). Data: [Have I Been Pwned](https://haveibeenpwned.com/) (CC BY 4.0). Progress log: [JOURNAL.md](JOURNAL.md) (French).

---

## 🇫🇷 Version française

**[Ouvrir l'appli](https://vigie-robot.pages.dev/)** : gratuite, sans compte, à installer sur l'écran d'accueil.

Une petite appli de sécurité pour téléphone qui **signale les fuites de données** touchant les services que tu utilises, analyse le rapport de confidentialité de l'iPhone et t'explique quoi faire.
Le code source reste privé ; ce dépôt public présente **le projet, pourquoi il existe et comment il marche**.

## Le problème

Les fuites de données se multiplient en France. Ensuite, les gens reçoivent de faux SMS et des appels de faux conseillers bancaires, souvent sans savoir que leurs données ont fuité ni comment réagir.

## La solution

```mermaid
flowchart LR
    A[Mes services] --> D{Vigie}
    B[Rapport iPhone<br/>fichier .ndjson] --> D
    C[Mot de passe<br/>haché sur le téléphone] --> D
    D -- fuite trouvée --> E[Alerte + source]
    E --> F[Gestes à faire]
    D -- rien de connu --> G[Aucune fuite connue]
```

Un seul bouton **Scanner** enchaîne les vérifications, puis propose trois choses à faire au maximum, une par une. Derrière ce bouton :

1. **Mes services** : on coche les services qu'on utilise ; l'appli signale ceux touchés par une fuite récente, avec la source.
2. **Scan iPhone** : lit le Rapport de confidentialité des apps exporté par iOS (micro, caméra, position, domaines de pistage). Le fichier est traité sur le téléphone, jamais envoyé ; le dernier scan reste affiché sur l'accueil et il est comparé au précédent.
3. **Mot de passe** : dit s'il est déjà apparu dans une fuite, sans jamais l'envoyer (k-anonymat : seuls les 5 premiers caractères de l'empreinte SHA-1 partent vers Pwned Passwords).
4. **Doublons** : repère les copies exactes de fichiers et de photos (SHA-256) et les photos presque identiques (empreinte visuelle), le tout sur le téléphone. La suppression reste manuelle : iOS ne laisse pas une appli web supprimer des fichiers.
5. **Double sécurité** : explique Google Authenticator aux débutants, avec les étapes pour 8 comptes courants et un rappel sur les codes de secours.
6. **Arnaque ou pas ?** : on choisit une capture d'écran, ou on colle un SMS, un e-mail ou un lien suspect, et l'appli montre les signes d'arnaque (fausses adresses, expéditeur incohérent, liens cachés, pièces jointes à risque, pression). Tout se passe sur l'appareil, sauf la vérification par l'IA si on l'accepte ; elle ne peut pas garantir qu'un message est sûr.
7. **Urgence** : quoi faire selon ce qui a fuité (mot de passe, banque, contact, identité).

## Un vrai test : l'arnaque que Vigie a ratée

Le 28 décembre 2026, un testeur a reçu un vrai mail d'arnaque : un « kit médical » gratuit au nom de Doctolib. Il a donné la capture à Vigie, qui a répondu **« Aucun signe connu trouvé »**. C'était faux.

<table>
<tr><th>Le mail d’arnaque</th><th>Avant : ratée</th><th>Après : repérée</th></tr>
<tr><td><img src="captures/5-arnaque-ratee.png" width="230" alt="Le mail d’arnaque"></td><td><img src="captures/6-avant.png" width="230" alt="Avant : ratée"></td><td><img src="captures/7-apres.png" width="230" alt="Après : repérée"></td></tr>
</table>

**Pourquoi ça a raté**

1. Les phrases importantes étaient écrites en gris très pâle : le lecteur de texte les a sautées.
2. Vigie connaissait seulement une liste de pièges, et celui-là n'y était pas.

**Ce qui a changé**

1. Chaque capture est lue deux fois, dont une en comparant chaque point au fond qui l'entoure.
2. Nouvelles règles : faux gagnant, kit gratuit, fausse enquête, récompense à réclamer.
3. Une liste aura toujours un train de retard. J'ai donc ajouté une **IA** (Gemma, sur Cloudflare Workers AI) pour les arnaques que personne n'a encore listées. Un seul bouton lance les règles, puis l'IA, et affiche le plus prudent des deux verdicts. L'accord est demandé une fois avant tout envoi : les numéros et les adresses e-mail sont retirés avant l'envoi, et Vigie ne garde pas le message.

<table>
<tr><th>Demander à l’IA</th><th>Sa réponse</th><th>L’arnaque du moment</th></tr>
<tr><td><img src="captures/8-demander-ia.png" width="230" alt="Demander à l’IA"></td><td><img src="captures/9-avis-ia.png" width="230" alt="Sa réponse"></td><td><img src="captures/10-arnaque-du-moment.png" width="230" alt="L’arnaque du moment"></td></tr>
</table>

**Mesuré sur 24 messages inventés :** l'IA a repéré 12 arnaques sur 12 et accusé à tort 1 message normal sur 12. C'est un petit test, et elle peut encore se tromper.

*Le mail montré est une reproduction sans donnée personnelle. Doctolib n'y est pour rien : son nom a été utilisé par des escrocs.*

### Ensuite, sept vrais messages

Le même soir, le testeur a donné à Vigie de vrais messages trouvés sur le téléphone : cinq arnaques différentes et deux mails ordinaires (Instagram et Google).

<table>
<tr><th>Faux gagnant</th><th>Fausse récompense</th><th>Fausse alerte</th><th>Faux job 1</th><th>Faux job 2</th></tr>
<tr><td><img src="captures/11-faux-lidl.png" width="180" alt="Faux gagnant"></td><td><img src="captures/13-faux-sephora.png" width="180" alt="Fausse récompense"></td><td><img src="captures/12-faux-cloud.png" width="180" alt="Fausse alerte"></td><td><img src="captures/14-faux-job.png" width="180" alt="Faux job 1"></td><td><img src="captures/15-faux-job-2.png" width="180" alt="Faux job 2"></td></tr>
</table>

| | Arnaques repérées | Mails normaux accusés à tort |
|---|---|---|
| Règles, avant ce test | 3 sur 5 | 0 sur 2 |
| **Robot IA** | **5 sur 5** | **0 sur 2** |
| Règles, après l'ajout des deux pièges ratés | 5 sur 5 | 0 sur 2 |

La dernière ligne est logique : les règles ont été corrigées avec ces messages. L'IA, elle, ne les avait jamais vus.

<img src="captures/16-test-reel.png" width="230" alt="Vigie pendant le test sur un vrai iPhone">

*Vigie pendant le test, sur l'iPhone du testeur.*

*Les noms, adresses, numéros et comptes sont masqués. Les marques affichées n'y sont pour rien : des escrocs ont utilisé leur nom.*

## Les améliorations en images

**De la première version à aujourd'hui.** Les essais ont montré que l'appli était trop compliquée : l'accueil est passé d'une longue page à deux gros boutons.

<table>
<tr><th>Avant : V1.3</th><th>Maintenant : V2.8</th></tr>
<tr><td><img src="captures/accueil-scan.png" width="230" alt="Avant : V1.3"></td><td><img src="captures/accueil.png" width="230" alt="Maintenant : V2.8"></td></tr>
</table>

**Un SMS louche ? Une capture d'écran suffit.** Vigie lit le texte sur le téléphone, explique les signes d'arnaque et dit si d'autres personnes ont déjà signalé le site.

<table>
<tr><th>1. Le faux SMS</th><th>2. Le verdict</th></tr>
<tr><td><img src="captures/1-faux-sms.png" width="230" alt="1. Le faux SMS"></td><td><img src="captures/2-verdict-signale.png" width="230" alt="2. Le verdict"></td></tr>
</table>

**Des avis visibles par tous.** Chacun peut noter l'appli, sans nom ni compte.

<table>
<tr><th>Noter Vigie</th><th>Les avis, visibles par tous</th></tr>
<tr><td><img src="captures/3-noter.png" width="230" alt="Noter Vigie"></td><td><img src="captures/4-avis.png" width="230" alt="Les avis, visibles par tous"></td></tr>
</table>

*Données de test : le message, les signalements et les avis de ces images sont inventés.*

Ce qu'un vrai essai a permis de corriger : sur un iPhone en mode sombre, les liens bleus n'étaient pas lus, donc une arnaque aurait pu sembler normale. Tous les liens de cette capture sont maintenant lus.

## Autres écrans

![Arnaque ou pas ?](captures/arnaque.png)

![Guide de la double sécurité](captures/double-securite.png)

![Tableau de bord, exemple avec des données inventées](captures/tableau-de-bord.png)

## Ce que j'ai fait

- Trouvé l'idée et choisi les fonctions : alerte de fuites, analyse du téléphone, appli installable.
- Dirigé le développement avec l'aide d'une IA (Claude), qui a écrit le code.

## Choix techniques

- **HTML, CSS, JavaScript** : sans framework, sans compte, sans traceur.
- **PWA** : s'installe sur l'écran d'accueil et s'ouvre hors ligne.
- **Cloudflare Pages** pour l'hébergement : en ligne. Une petite API avec une base D1 (Union européenne) garde seulement les notes et les faux sites signalés, pour que les suivants voient « Déjà signalé 3 fois ».

## Limites et état du projet

- Vigie ne détecte pas les virus et ne peut pas lire tout le téléphone : iOS l'interdit.
- Une fuite chez un service ne prouve pas que ton compte est touché.
- Recherche de fuites et de mots de passe testée en ligne ; scan iPhone testé avec des données simulées, reste à tester avec un vrai rapport.

## Auteur

**jcs-cloud** · [LinkedIn](https://www.linkedin.com/in/jeancharles-simeon-8a33361b2/). Données : [Have I Been Pwned](https://haveibeenpwned.com/) (CC BY 4.0). Aide officielle : [Cybermalveillance.gouv.fr](https://www.cybermalveillance.gouv.fr/), [17Cyber](https://17cyber.gouv.fr). Suivi : [JOURNAL.md](JOURNAL.md).
