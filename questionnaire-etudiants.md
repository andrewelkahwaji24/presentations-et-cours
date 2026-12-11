# Questionnaire de début de module

**Module :** UE 702a, Conception avancée (design patterns, principes SOLID) et Développement orienté test et refactoring (test unitaire, mock)
**Formation :** Master MIASHS, parcours ICE-LD (Ingénierie continue pour les écosystèmes logiciels et données), Université Toulouse - Jean Jaurès

Ce questionnaire sert à mieux connaître votre parcours, ce que vous savez déjà et ce que vous attendez du module. Il n'est pas noté. Répondez le plus honnêtement possible : une réponse « je ne sais pas » est une information utile.

Les réponses sont utilisées uniquement pour préparer le module. Ne mettez pas de données sensibles (santé, situation familiale, opinions).

---

## 1. Identité

- Nom et prénom : Andrew EL KAHWAJI
- Adresse e-mail (université) : andrew.el-kahwaji@etu.univ-tlse2.fr
- Année : [x] M1 &nbsp;&nbsp; [ ] M2
- Groupe de TD (si connu) : Binôme avec Grigorii Zhelezniakov

présent au cours de du 11 décembre 

## 2. Parcours

- Diplôme d'entrée (licence, BUT, école, autre) et année d'obtention : Licence
- Parcours précédent en informatique (formation, stages, alternance) : Alternance chez URSSAF Caisse Nationale
- Avez-vous déjà travaillé en entreprise dans le développement logiciel ? [x] Oui &nbsp;&nbsp; [ ] Non
  - Si oui, durée et type de poste : Depuis Septembre 2026
- Entreprise d'alternance ou de stage actuelle (secteur et taille, si vous le souhaitez) : URSSAF Caisse Nationale
- Rythme d'alternance : 3 semaines à l'université, 6 semaines en entreprise. Ce rythme pose-t-il une contrainte particulière pour le suivi du module ? : non

## 3. Langages et outils

1. **Niveau par domaine.** Indiquez votre niveau dans chaque domaine : **0** = jamais utilisé, **1** = notions, **2** = pratique régulière, **3** = à l'aise, je peux enseigner.

   | Domaine                                     | Niveau (0-3) | Commentaire |
   | ------------------------------------------- | ------------ | ----------- |
   | Programmation orientée objet                |      3        | Projets universitaires et personnels |
   | Java                                        |       3         | Projets RQV et TEC |
   | C# / .NET                                   |           1   | Notions     |
   | TypeScript / JavaScript                     |          2    | Visualys (React, Node.js) |
   | Python                                      |   3           | Automatisation de tests |
   | Tests unitaires                             |       3       | JUnit, pytest |
   | TDD (développement piloté par les tests)    |      3        | Projet TEC et alternance |
   | Git et travail en équipe                    |      3        | Projets en équipe, GitHub, GitLab |
   | Docker / conteneurs                         |      3        | Projets et alternance |
   | API REST / HTTP                             |      3        | Visualys    |
   | UML et modélisation                         |      2        | Projets universitaires |
   | Bases de données relationnelles             |      3        | SQL         |
   | Messagerie (RabbitMQ, Kafka, ou équivalent) |       2       | Usage pratique |
   | Cloud (AWS, Azure, GCP, ou équivalent)      |      3        | Déploiement d'applications |

2. **Autres langages ou outils.** Ajoutez ceux que vous utilisez.

   | Langage ou outil | Niveau (0-3) | Commentaire |
   | ---------------- | ------------ | ----------- |
   | React, Node.js, MongoDB | 3            | Plateforme Visualys |
   | pytest, JUnit    | 3            | Tests unitaires et automatisation |
   | C                | 2            | Programmation réseau |

## 4. Patrons et architectures

1. **Connaissances.** Indiquez ce que vous connaissez déjà, même vaguement.

   | Notion                                                                     | Connue ? (Oui / Un peu / Non) | Où l'avez-vous rencontrée ? |
   | -------------------------------------------------------------------------- | ----------------------------- | --------------------------- |
   | Patrons de conception (GoF) : fabrique, singleton, observateur, stratégie… |        Oui                       | Projets universitaires (RQV : observateur, singleton, fabrique) |
   | Injection de dépendances / inversion de contrôle                           |        Oui                        | Projets web et entreprise   |
   | Architecture en couches, MVC                                               |             Oui                   | Projets universitaires et Visualys |
   | Monolithe modulaire                                                        |            Oui                    | Projets web                 |
   | Architecture hexagonale (ports et adaptateurs)                             |                 non              | Pas encore rencontré        |
   | Vertical Slice Architecture                                                |             non                  | Pas encore rencontré        |
   | CQRS                                                                       |                non               | Pas encore rencontré        |
   | Event sourcing                                                             |                   non            | Pas encore rencontré        |
   | Architectures événementielles, bus de messages                             |                      non         | Pas encore rencontré        |
   | Principes SOLID                                                            |                         non      | Pas encore rencontré        |
   | Clean code                                                                 |                       oui   | Revues de code, projets d'équipe et alternance |
   | Pyramide de tests, tests d'architecture                                    |                          non     | Pas encore rencontré        |

## 5. Ce que vous avez déjà mis en pratique

Écrivez vos réponses sous chaque « Réponse : ». Vous pouvez continuer sur plusieurs lignes, en les indentant de 4 espaces.

- Décrivez en quelques lignes un projet, un code ou une architecture que vous avez conçu ou fait évoluer.
  - Réponse : automatisation de tests fonctionnels et unitaires sur ODEA, IDEO, WEBSIER, WATT
- Langage :
  - Réponse : Python
- Taille approximative (lignes de code, nombre de classes, nombre d'utilisateurs) :
  - Réponse : 10
- Ce qui vous a posé problème :
  - Réponse : Garder des tests fonctionnels stables quand les applications évoluent, gérer les jeux de données de test et éviter les tests qui échouent de façon aléatoire.

## 6. Usage de l'IA

Cochez les cases avec un `x` (`[x]`). Écrivez vos réponses sous chaque « Réponse : », sur plusieurs lignes si besoin, en les indentant de 4 espaces.

- Utilisez-vous des outils d'IA générative (ChatGPT, Claude, Copilot, Cursor, etc.) dans la vie courante ?
  - [ ] Jamais
  - [x] Parfois
  - [ ] Souvent
  - [ ] Tous les jours
- Et pour vos études (rédaction, compréhension de cours, révisions) ? Lesquels et pour quoi faire :
  - Réponse : Parfois, avec ChatGPT ou Claude, pour reformuler une notion de cours, chercher des exemples et préparer les révisions.
- Dans le développement logiciel, que faites-vous avec l'IA ?
  - [x] Compléter du code
  - [ ] Générer des fonctions ou des classes
  - [x] Écrire des tests
  - [ ] Refactorer
  - [x] Expliquer du code existant
  - [x] Déboguer
  - [ ] Utiliser un agent de codage autonome
  - [ ] Rien de tout cela
- Votre entreprise d'alternance encadre-t-elle l'usage de l'IA (outils autorisés, interdits, règles de confidentialité) ?
  - Réponse : oui
- Comment vérifiez-vous le code produit par une IA avant de l'utiliser ?
  - Réponse : Je relis le code ligne par ligne, je l'exécute avec les tests existants, j'ajoute des cas limites et je vérifie dans la documentation les fonctions que je ne connais pas.
- Un exemple où l'IA vous a fait gagner du temps :
  - Réponse : Pour générer la structure de base de tests unitaires et des jeux de données, que j'ai ensuite complétés.
- Un exemple où l'IA vous a fait perdre du temps ou vous a induit en erreur :
  - Réponse : L'IA a proposé une méthode qui n'existait pas dans la version de la bibliothèque utilisée, et j'ai dû revenir à la documentation.
- Selon vous, comment l'IA va-t-elle changer les métiers du logiciel (développeur, architecte, testeur, data) d'ici 5 ans ?
  - Réponse : Les tâches répétitives (code standard, tests simples, documentation) seront de plus en plus automatisées. Les développeurs et les testeurs auront davantage un rôle de conception, de contrôle et de validation, et les architectes resteront responsables des choix techniques.
- Quelles compétences deviennent plus importantes, lesquelles moins ?
  - Réponse : Plus importantes : conception, esprit critique, revue de code, stratégie de test et sécurité. Moins importantes : la mémorisation de la syntaxe et l'écriture manuelle de code répétitif.
- Souhaitez-vous que le module intègre l'IA (par exemple l'utiliser pour générer des tests ou refactorer, puis critiquer le résultat) ?
  - [x] Oui
  - [ ] Non
  - [ ] Sans avis

## 7. Attentes

- Qu'attendez-vous de ce module ? (trois points au maximum)
  - Attente 1 : Maîtriser les principes SOLID et savoir les appliquer sur du code existant
  - Attente 2 : Approfondir les mocks et la stratégie de test (pyramide de tests, tests d'architecture)
  - Attente 3 : Découvrir des architectures comme l'hexagonale et le CQRS sur des cas concrets
- Quelle utilisation professionnelle prévoyez-vous des patrons et architectures vus en cours ?
  - Réponse : Améliorer la maintenabilité et la testabilité des applications sur lesquelles je travaille en alternance.
- Un sujet que vous voudriez absolument voir traiter :
  - Réponse : Le refactoring d'un code legacy peu ou pas testé.
- Un sujet que vous voudriez éviter :
  - Réponse : Aucun en particulier.
- Préférez-vous des exercices plutôt :
  - [x] en binôme
  - [ ] seul
  - [ ] indifférent

## 8. Pour finir

- Une question que vous vous posez sur le sujet :
  - Réponse : Comment introduire des tests et des patrons dans une application existante sans tout réécrire ?
- Autre chose que l'enseignant doit savoir sur votre situation pour bien vous accompagner ?
  - Réponse : Non, rien de particulier.

---

Merci. Vos réponses permettront d'ajuster le rythme et les exemples du module.
