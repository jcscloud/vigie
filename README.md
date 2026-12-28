# Vigie, robot anti-fuites de données

Une appli web pour téléphone qui signale les fuites de données touchant les services que tu utilises, et t'explique quoi faire.

> Ce dépôt présente le projet. Le code source reste privé.

![Écran d'accueil de Vigie](captures/accueil.png)

## Pourquoi ce projet

Les fuites de données se multiplient en France. Après une fuite, beaucoup de gens reçoivent de faux SMS ou des appels de faux conseillers bancaires, sans savoir qu'ils sont concernés ni comment réagir. Vigie rend l'information simple et donne les bons gestes.

## À quoi ça sert

- **Mes services** : on coche les services qu'on utilise, le robot signale ceux qui ont subi une fuite récente, avec la source.
- **Scan iPhone** : analyse le Rapport de confidentialité des apps exporté par iOS (micro, caméra, position, domaines de pistage).
- **Mot de passe** : vérifie s'il est déjà apparu dans une fuite, sans jamais l'envoyer.
- **Urgence** : les gestes à faire selon ce qui a fuité (mot de passe, banque, contact, identité).

## Ce que j'ai fait

- Imaginé le projet et choisi ses fonctions : alerte de fuites, analyse du téléphone, version appli.
- Dirigé le développement avec l'aide d'une IA (Claude), qui a écrit le code.

## Choix techniques

- HTML, CSS et JavaScript, sans framework ni serveur.
- Analyse du rapport iPhone directement dans le navigateur : le fichier n'est pas envoyé.
- Mots de passe comparés par k-anonymat : seuls les 5 premiers caractères de l'empreinte SHA-1 sont transmis à Pwned Passwords.
- Appli installable (PWA) qui s'ouvre hors ligne.

## Limites et état du projet

- Vigie ne détecte pas les virus et ne lit pas tout le téléphone : iOS l'interdit.
- Une fuite chez un service ne prouve pas que ton compte est touché.
- Testé avec des données simulées. Reste à tester avec un vrai rapport d'iPhone et les vrais services en ligne.

## Sources

[Have I Been Pwned](https://haveibeenpwned.com/) (CC BY 4.0), [Cybermalveillance.gouv.fr](https://www.cybermalveillance.gouv.fr/), [17Cyber](https://17cyber.gouv.fr)

## English summary

Vigie is an installable web app (French UI) that flags data breaches affecting the services you use, analyses the iOS App Privacy Report locally, and checks passwords with k-anonymity. I came up with the idea and directed the development; the code was written with an AI assistant (Claude). Source code is private.
