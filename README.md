# news-rag : interroger la presse en trois langues

*[English version](README.en.md)*

**Un système RAG qui collecte chaque jour la presse en français, anglais
et albanais, et répond aux questions en français en citant ses sources.**
Il est en production sur AWS et alimente automatiquement son corpus deux
fois par jour.

![Une question sur Noël posée à 421 articles, et la réponse avec ses renvois aux sources](images/reponse.png)

*Question posée : « Comment Noël est-il fêté dans les différents pays ? », sur
421 articles de 8 médias publiés du 1er au 26 décembre 2026, retenus par
le filtre « Noël ». Chaque renvoi `[#n]` désigne l'un de ces articles.*

## Pourquoi ce projet

Un même événement n'est pas raconté de la même façon à Paris, à Tirana ou
à Doha. L'outil répond à cinq usages :

- **Suivre l'actualité de plusieurs pays chaque jour**, au même endroit. Les
  sources viennent de France, de Suisse, d'Albanie, des États-Unis, du Qatar
  et de Russie.
- **Suivre un sujet dans la durée**, en rassemblant les articles publiés sur
  plusieurs semaines ou plusieurs mois.
- **Comparer les versions d'une même information** selon les pays et les
  médias : ce que chacun affirme, les chiffres qu'il donne, ce qu'il passe
  sous silence.
- **Lire sans la barrière de la langue.** La question est posée en français,
  et la réponse s'appuie aussi sur des articles en anglais et en albanais.
- **Remonter à la source.** Chaque affirmation renvoie à son article, ce qui
  permet de la vérifier.

Le projet avait aussi un objectif professionnel : conduire un système
d'intelligence artificielle au-delà du prototype, jusqu'à une exploitation
réelle en production. Cela couvre le déploiement dans le cloud,
l'alimentation automatique du corpus deux fois par jour, les contrôles de
qualité, les sauvegardes, la maîtrise des coûts et la documentation de
chaque décision.

## Le corpus

Le corpus porte principalement sur la **géopolitique** et la **finance** :
relations internationales, conflits, diplomatie, élections, marchés,
entreprises et politique économique. Il réunit 8 médias de 6 pays, en
français, en anglais et en albanais : des médias d'information générale,
des chaînes internationales, un quotidien économique et financier
américain, et des médias albanais, dont un site d'enquête. L'actualité
nationale et régionale y figure également, en complément. Les rubriques
étrangères à ce périmètre, comme le sport ou l'opinion, en sont exclues.

## Ce que fait le système

1. **Choisir les articles.** L'utilisateur sélectionne des médias et une
   période, puis saisit un sujet. Les articles trouvés s'affichent dans une
   liste qu'il peut corriger en cochant ou décochant chaque article.
2. **Poser une question.** Le modèle répond uniquement à partir des articles
   sélectionnés, et chaque affirmation renvoie à l'un d'eux.
3. **Résumer une période.** Un bouton produit une synthèse détaillée de
   l'actualité sur les médias et la période choisis. Sans filtre, il
   parcourt tous les articles à partir de leur titre et de leurs premières
   lignes ; avec un filtre, il lit en entier les articles cochés. Chaque
   article utilisé est cité, ce qui permet de rattraper plusieurs jours
   d'actualité en quelques minutes : 398 articles ont été résumés en trois
   minutes lors de la recette, tous cités.

Un même sujet fait ainsi ressortir des articles de plusieurs pays et de
plusieurs langues. La réponse les met en regard et signale quand leurs
informations diffèrent.

## En chiffres

*Relevés en décembre 2026.*

| Domaine | Mesure | Valeur |
|---|---|---|
| Corpus | Articles interrogeables, en 3 langues, de 8 médias | **24 307** |
| Recherche | Articles pertinents retrouvés par la recherche par sujet, sur 20 sujets | **92 %**, la recherche portant sur tout le corpus ; les articles proches, présentés décochés dans la liste, s'ajoutent d'un clic |
| Réponses | Citations renvoyant à un article qui n'avait pas été fourni | **0** sur 9 072 |
| Réponses | Fidélité aux sources, mesurée par Ragas sur 24 questions de référence | **0,80** sur 1 |
| Exploitation | Alimentations automatiques du corpus menées à terme depuis le 18 novembre | **75** |
| Exploitation | Contrôles automatiques à chaque alimentation du corpus | **205** |
| Exploitation | Retour à la version précédente | **moins d'une minute** |

## La recherche par sujet

C'est le cœur du système : une réponse ne vaut que par les articles qui
lui sont fournis. Un sujet saisi en français doit retrouver des articles
écrits en anglais et en albanais, y compris ceux qui ne le nomment pas.

**1. Élargir le sujet dans les trois langues.** Claude traduit la saisie et
l'élargit aux formes et aux noms liés. Chaque liste de mots est cherchée
dans les articles de sa langue. Deux opérateurs combinent les sujets :
`Noël | Nouvel An` (l'un ou l'autre), `tourisme + Albanie` (les deux).

**2. Classer par degré de pertinence.** Viennent d'abord les articles qui
portent le sujet dans leur titre, puis dans leurs premières lignes, puis
ceux qui en parlent au moins quatre fois plus loin. Ceux-là sont cochés.
Les articles qui ne le citent que deux ou trois fois restent visibles, mais
décochés.

**3. Rattraper les articles qui ne nomment pas leur sujet.** À son arrivée,
chaque article est indexé par Claude : un à cinq thèmes, pris dans une
liste construite à partir des mots-clés des sites eux-mêmes, et les lieux
dont il parle. Au moment de la recherche, Claude choisit dans cette liste
les thèmes qui correspondent au sujet.

**4. Mesurer.** Pour savoir ce que la recherche
manque, chaque article du corpus (22 719 articles au moment de la mesure)
a été jugé par Claude, sujet par sujet. La comparaison donne, pour chaque
sujet, les articles pertinents retrouvés, ceux qui ont été manqués et les
articles retenus à tort. Sur 20 sujets, la recherche retrouve
92 % des articles pertinents. Cinq de ces sujets ont été gardés à part pour la mesure
finale : les réglages de la recherche ne les avaient jamais vus.

**Pourquoi cette méthode.** Les systèmes RAG re-classent souvent leurs
candidats avec un réencodeur (cross-encoder), un modèle qui relit chaque
article avec la requête. Sur le serveur de production (2 processeurs, sans
carte graphique), ce re-classement est estimé à 1 à 4 minutes pour 100
articles candidats. La recherche par sujet classe les articles par la place
des termes dans le texte, sans ce calcul.

Les articles sont aussi découpés en fragments et vectorisés avec un modèle
multilingue (bge-m3, dans PostgreSQL avec pgvector). Cette recherche par
le sens présélectionne les thèmes proposés à Claude, et sert aux questions
de référence qui évaluent le système à chaque alimentation du corpus. Le
mode retenu, vectoriel plutôt qu'hybride, est celui que la mesure a désigné.

## L'architecture dans le cloud

Le système tourne sur AWS, dans la région de Paris. Toute
l'infrastructure est décrite dans un modèle **CloudFormation**
(infrastructure as code) : elle se recrée à l'identique à partir de ce
fichier.

| Service AWS | Rôle |
|---|---|
| **EC2** (t3.large, disque chiffré) | Héberge les conteneurs Docker : collecte, traitement, base de données, API et interface |
| **EventBridge Scheduler** | Démarre la machine avant chacune des deux alimentations quotidiennes du corpus |
| **Lambda** et **API Gateway** | Page web protégée par mot de passe, qui démarre la machine à la demande, sous un nom de domaine avec certificat **ACM** |
| **S3** | Conserve les sauvegardes hors de la machine, chiffrées et protégées 30 jours contre la suppression (S3 Object Lock) |
| **CloudWatch** et **SNS** | Reçoivent les journaux de la machine et envoient une alerte si elle reste allumée sans plus rien écrire |
| **IAM** | Un rôle par usage, limité au strict nécessaire : la machine dépose ses sauvegardes sans pouvoir les relire ni les détruire |

**Un coût proportionné à l'usage.** La machine ne tourne que lorsqu'elle
sert. Elle s'éteint d'elle-même lorsqu'aucune tâche n'est en cours, qu'aucune
session n'est ouverte et qu'aucune copie vers S3 n'est en cours. Chaque
question a de plus un plafond, et sa durée et son coût sont mesurés.

**Une surface d'exposition réduite.** Seul le port HTTPS est ouvert au
public, derrière Caddy et un mot de passe. L'accès d'administration est
réservé à une seule adresse. La base de données et l'API ne sont pas
joignables depuis internet.

## Comment ça marche

### Deux fois par jour : alimenter le corpus

```mermaid
flowchart LR
    A["1. Collecter<br/>8 médias"] --> B["2. Nettoyer<br/>garder le texte utile"]
    B --> C["3. Vectoriser<br/>préparer la recherche"]
    C --> I["4. Indexer<br/>thèmes et lieux, par Claude"]
    I --> D["5. Sauvegarder<br/>copie hors machine"]
    D --> E["6. Rendre compte<br/>courriel de bilan"]
```

Les étapes 1 à 4 sont chacune suivies d'une série de contrôles.

### À chaque question : répondre et vérifier

```mermaid
flowchart LR
    Q["1. Question<br/>et articles choisis"] --> R["2. Lecture<br/>des articles en base"]
    R --> S["3. Rédaction<br/>par Claude"]
    S --> T["4. Vérification<br/>des sources"]
    T --> U["5. Réponse<br/>avec ses liens"]
```

### La pile technique

| Rôle | Outils |
|---|---|
| Collecte et traitement | Python 3.12, Trafilatura |
| Données et recherche | PostgreSQL 17, pgvector, modèle multilingue bge-m3 |
| Réponses et indexation | Claude, LangGraph, FastAPI |
| Interface | Streamlit, derrière Caddy (HTTPS et mot de passe) |
| Évaluation | Ragas, questions de référence, liste de référence jugée par Claude |
| Déploiement | Docker Compose, GitHub Actions |
| Cloud | AWS : EC2, S3, Lambda, API Gateway, ACM, EventBridge, CloudWatch, SNS, IAM, CloudFormation |

## Choix techniques

### Vérification systématique des citations

Les articles fournis au modèle sont numérotés, et chaque affirmation doit
renvoyer à l'un d'eux (`[#3]`). Un programme vérifie ensuite que chaque
numéro cité correspond à un article fourni ; sinon, un avertissement
s'affiche sous la réponse. Cette comparaison ne dépend d'aucun second
modèle et donne toujours le même résultat.

### Contrôle du contenu à chaque étape

Une collecte peut se terminer sans erreur et ne rien rapporter d'utile : un
site change sa mise en page, et les articles arrivent vides. Les contrôles
portent donc sur **le contenu** : nombre d'articles par source, longueur des
textes, retards, doublons, jours de parution manquants. Le bilan arrive par
courriel après chaque alimentation du corpus.

Toute anomalie détectée donne lieu à une analyse de cause et à une
correction du code, par exemple l'adaptation de l'extraction d'un site
après une refonte de sa mise en page. Les écarts légitimes, comme un jour
sans parution, sont documentés comme exceptions.

### Exploitation sans astreinte

Chaque choix a été jugé à une question : comment l'apprend-on si cela
casse la nuit ? Le silence doit alerter autant qu'une erreur. Un courriel
de bilan suit chaque alimentation du corpus, et une alarme CloudWatch se
déclenche si la machine reste allumée sans plus rien écrire.

### Une base de données unique

PostgreSQL conserve les articles, les vecteurs, les index et l'état de
chaque étape. Il n'y a qu'un service à sauvegarder, à restaurer et à
surveiller. Une base vectorielle séparée aurait ajouté un service sans
besoin réel à cette échelle.

### Sécurité

Le système traite des contenus externes non maîtrisés, qu'il transmet
ensuite à un modèle de langage. Les mesures suivantes en découlent :

- **Cloisonnement des contenus** : chaque article est transmis au modèle
  dans un bloc délimité et scellé ; les instructions qu'il pourrait
  contenir sont traitées comme du texte cité.
- **Détection des injections de prompt** : à l'ingestion, chaque article
  est analysé selon des motifs connus, en français, en anglais et en
  albanais ; toute détection est remontée dans le bilan, sans suppression
  de l'article.
- **Moindre privilège** : un compte de base de données par composant,
  limité à ses droits, et des secrets distribués composant par composant.
- **Segmentation réseau** : les conteneurs sont répartis sur des réseaux
  internes dédiés.
- **Chaîne d'approvisionnement** : images Docker épinglées par empreinte,
  analyse des dépendances à chaque livraison.

### Sauvegardes vérifiées par restauration

Chaque sauvegarde est rechargée dans une base temporaire avant d'être
déclarée valide, puis copiée sur S3. La reconstruction complète du corpus à
partir des archives a été répétée.

## Intégration et déploiement continus

Chaque modification du code passe par une chaîne de vérification
automatique (GitHub Actions) : contrôle du code, recherche de failles
connues dans les bibliothèques, tests, construction des images, puis une
alimentation complète d'un petit corpus de test. La mise en production se fait
ensuite après lecture des verdicts de la dernière sauvegarde. Un script
ramène la version précédente en moins d'une minute.

## Méthode

Le projet a été mené comme un produit, en deux temps :

1. **Un prototype**, en septembre et octobre 2026, pour vérifier que l'idée
   tenait.
2. **Une version de production**, construite depuis novembre avec un
   backlog, des jalons datés et des critères de recette écrits à l'avance.

La conduite du projet combine deux approches. Un cycle en V encadre les
extrémités : exigences écrites et critères de recette préparés avant la
construction, puis vérification niveau par niveau. Au centre, la
construction avance en sprints, selon une démarche Scrum adaptée à une
personne seule. Le backlog est priorisé selon la méthode MoSCoW (Must,
Should, Could), et chaque entrée n'est close qu'au regard d'une Definition
of Done stricte.

Chaque jalon est daté et associé à **la preuve exigée** pour le franchir.
Le dernier jalon du MVP est une preuve d'autonomie : **sept nuits
consécutives sans aucune intervention**. Chaque décision importante est
écrite avec sa raison.

Le projet a été dirigé de bout en bout par son auteur, **assisté par Claude
Code** pour l'écriture du code : définition des besoins, arbitrage des
choix d'architecture, test de chaque livraison et décision des mises en
production.

## Évolutions prévues

La suite est pensée, sans être construite : la règle est de retirer
aujourd'hui ce qui coûterait cher à défaire demain, sans bâtir
d'infrastructure pour des besoins encore incertains.

- **Plusieurs corpus.** Des corpus à cadences différentes (hebdomadaire,
  mensuel, ou dédiés à une veille) à côté du corpus quotidien. La notion de
  corpus existe déjà dans le schéma de la base ; une nouvelle collection de
  sources s'y ajoute sans refonte.
- **Le temps réel.** Une collecte continue, pour des alertes sur des sujets
  suivis. Elle demandera un processus résident, ajouté à côté de la chaîne
  planifiée, sans la remettre en cause.

## Le code et les données

Le dépôt de travail est privé, car il traite des articles protégés par le
droit d'auteur. Aucun article n'est publié ici. Le code peut être présenté,
et une démonstration faite, sur demande.

**Contact :** [LinkedIn](https://www.linkedin.com/in/ardit-karaboja/)
