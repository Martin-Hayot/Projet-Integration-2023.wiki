# Sprint 1

## Sprint Planning Meeting (Jarod)

N'étant pas certain de la composition du groupe après le départ de certain de nos membres, nous avons retardé le commencement de notre sprint planing.

**Jeudi 28 septembre**, nous nous sommes mis d'accord sur la répartition du travail. Nous avons noté la difficulté des US grâce à l'échelle présente dans Github project, nous avons ensuite classé les US par ordre de priorité, sélectionné les US pour ce sprint et nous nous les sommes assignés.

* Samuel : S'occupe de la partie électronique.
* Serge : S'occupe de la DB.
* Martin : S'occupe de la navbar et de l'api.
* Basil : S'occupe de la page d'accueil et de l'affiche des données depuis l'api.
* Jarod : S'occupe de l'api avec Martin
## Sprint Review (Toute l'équipe)
Lors du reprint reviews notre équipe .  Nous avons présnté à l'équipe enseignante (Mr Van Dormael et Vroman) et aux étudiants l'avancement de notre projet. A proprement parlé nous n'avons pas pu présenté une fonctionnalité; cependant la structure de la base de données a été mise en place.
Un test avec le Raspberry pi a été fait ou suite à un clique le microcontroleur envoyait des données aléatoires à l'application 
## Sprint Retrospective (Serge)
Elle a eu lieu le **jeudi 05/10/2023 au environ de 13h**. Tous les membres de l'équipe était présente à l'exception de Martin qui était en convalescence. Nous avons a eu à faire une auto-critique du travail accompli; dans ce sens,
- Basil à quant à lui reconnu qu'il doit travailler plus
- Sur le plan éléctronique Samuel avance mais à quelques soucis en ce qui concerne les données qui sont parfois visibles en hautes fréquence mais pas en basse fréquence. Il a pris un rendez-vous avec Mr Dewulf pour en parler et trouver un solution.
- Martin doit nous expliquer la barre de navigation et surtout l'outil qu'il utilise afin que nous puissions y travailler aussi.
- Les US du backlog qui n'ont pas été fait sont reconduits; à cela s'ajoute:


             * Schéma de la DB et justification pour le wiki (Serge)


             * Analyse du Front et Backend (Martin)


             * Analyse intégration (Samuel)


             * Avancement sur le wiki (Jarod)


- **Diamnche à 11h** nous avons une réunion en distancielle afin de voir l'avancement de chacun sur les nouvelles tâches.
- Le lien du clokify doit être mis à jour  dans le wiki et les membres de l'équipe qui ne font pas encore parti doivent être invités

# Sprint 2

## Sprint Planning Meeting (Martin)

**Le 08/10/2023 à 11h a débuté la réunion pour le 2 sprints.**

La réunion à eu lien sur Discord. Etait présent tous les membre à l'exception de Basil. La réunion a duré 1h25.

Pour la DB après explication nous avons convenu de revenu à la structure de la version précédente.
Martin nous a présenté les outils Ionic, Capacitor et  TailWindCSS


- US Authentification avec la DB: Serge
- US Authentification Google: Martin
- US Page CRUD Tuilisateur et Composant chimiques Samuel & Serge
- US Visualisation des graphiques sur l'état d'un composant d'un aquarium.
- US Page d'accueil à finaliser: Basil

**Le mercredi à 14h** nous feront une réunion pour voir l'état d'avancement et préparer la présentation de jeudi prochain

## Sprint restrospective (Basil)

nous avons remarqué que l'un des problèmes de notre organisation est le manque de description des US ainsi que leur mauvaise gestion vis à vis de le leur validation.  
La communication aussi est parfois bancale, nous devons systématiquement communiqué chaque actions que nous faisons sur le code ainsi que chaque modification sur le code d'une autre personne.  
Cette communication se fera via discord par des messages privés mais aussi grâce aux réunions que nous faisons chaque semaines le dimanche et le mercredi.  
Nous revoyons aussi les erreurs et incompréhensions des choix pris et du code qui a été implémenté, il faut bien que tout le monde soit au courant de ce que chacun a fait et de ce que chacun fera pour éviter des incompréhension au niveau du code et pour comprendre la direction que va prendre la suite du projet.  
Les professeurs avaient néanmoins l'air enthousiastes par rapport au projet d'un point de vu technique.

# Sprint 3

## Sprint meeting (Basil)

Nous allons ajouter dans le github Project l'analyse authentification et l'architecture backend, celle-ci est importante pour définir avant sur quelle architecture nous allons partir pour éviter des incompréhensions et des mauvais choix. Les choix d'authentifications sont aussi primordiaux car cela est crucial pour la sécurité des utilisateurs. Pour ce sprint meeting, nous nous concentrons principalement sur les choix d'architectures sur tout point de vus (db, backend, api, sécu etc...).

* Martin et Samuel vont travailler sur les refresh token
* Jarod va faire le graphique et le déploiement continue du backend
* Samuel continue aussi la sonde
* Serge va faire le dashboard
* Martin va aussi faire son US perso
* Basil va un bouton de lancement de la sonde

## Sprint Retrospective (Samuel)

Nous avons fait le sprint rétrospective à **11h le 12/11/23 et elle a duré 1H30**.

Jarod a proposé de commencé par parler de comment c'était passé le jours avant la sprint review. Martin a review la pull request de Serge et Il a trouvé que Martin était un peu aller trop fort dans les commentaires. Nous avons conclu que les commentaires sont nécessaire mais qu'il faut aussi avancer pour conclure le projet dans les temps. 

Nous avons fait part à Basil qu'il manquait d'implication dans le projet et que le travail fournit pourrait être plus grands pour le bien du projet.
Martin à proposer son aide a Samuel pour que le côté éléctronique avance plus rapidement.

Conclusion : 

le projet suit son cours, l'électronique reste très compliqué et nous avons décidé de consacrer plus de temps à l'équipe sur ce plan là.

### Par apport a la vélocité

Nous avons mis en place le systeme de point lors du sprint 3. Nous avons donc noté nos US en fonction du temps que nous pensions qu’elles prendraient. Avec toutes les US que nous avons prises, nous arrivions un total de points qui dépasse les 300, ceci s’explique par la surévaluation de certaine tache et d’une tache qui prendra un temps incalculable par le système de point, la réalisation de la sonde par Samuel. En outre, nous avons aussi remarqué, que beaucoup de nos tâches étaient sous-évaluées, ce qui nous a conduit à reporter énormément de nos au prochain sprint, la raison est que nous nous attendions pas que le système de pull request nous demanderait au tant de temps dans la réalisation d’une US (corrections de code, ajout de fonctionnalité et refactoring).

# Sprint 4

## Sprint Planning (Martin) : 

**A eu lieu le 12/11/23.**

Planning du sprint : 
- Samuel : 
  - US17: Modifier et terminer la pull request de l'us 17 suite à des reviews
  - US08: Continuer et essayer de terminer l'électronique
  - US09: Continuer et essayer de terminer l'électronique
  - US05: Samuel tentera de commencer cet US durant ce sprint.
  - velocité : 70
- Martin : 
  - US16: Terminer la page de profil.
  - US20: Terminer sa US Perso sur la connexion de la sonde par wifi.
  - US14bis: Rajouter à l'US14 la protection des routes du coté client.
  - vélocité: 75
- Jarod : 
  - US11: Modifier et terminer la pull request de l'us 11 suite à des reviews
  - US12: Terminer sa US Perso
  - tache technique : faire un fichier de config pour transformer les routes et autre en fonction de l'environnement.
  - vélocité : 25
- Serge :
  - US07: Terminer sa pull request sur le signup.
  - US15: Terminer cet us.
  - US18: Terminer sa US perso.
  - vélocité : 50
- Basil : 
  - US18: Terminer sa US perso
  - vélocité: 10

### Vélocité Total : 200

## Sprint Review (Jarod)

Lors de cette sprint review, nous avons surtout présenté nos User Stories personnelles. Les remarques se sont portées sur l'US de Basil, où il a été rappelé que l'esthétique est parfois aussi importante que le fonctionnel (boutons non alignés). Une autre remarque a été faite sur l'US personnel de Serge, où les fonctionnalités semblaient floues.

## Sprint Retrospective (Jarod)

**A eu lieu le 23/11/23 à 10h30 et a duré 45 minutes.**

Pour ce sprint rétrospective, nous avons commencé par parler des problèmes du projet, le temps de passe les US dans les pulls requests est assez élevé. Ceci s’explique par notre emploi du temps assez différent pour chaque membre du groupe, certaine personne sont disponibles pour faire une review au moment où l’autre personne est occupé par son emploi du temps. Une autre explication est le manque de réactivité de certain membre du groupe.

Nous nous sommes donc dits qu’un ordre de merge pour les pulls requests serait la meilleure solution contre les pulls requests qui reste ouvert pendant énormément de temps.

Nous avons aussi débattu par apport au schéma de la DB, qui reste assez flou pour certain membre, la raison est que notre projet fonctionne en parallèle avec le développement de la sonde et que donc, nous n'avons pas encore de données réelles et concrètes dans notre DB.

Nous sommes aussi revenus sur le souci que nous avons eu avec une pull request qui a écrasé du code précédent, nous avons donc dû la revert, ce qui a créé des soucis. Nous avons donc débattu sur comment, à l’avenir, faire en sorte de ne plus avoir ce problème (qui a été résolu depuis).

Pour ce qui est des bonnes choses, la communication entre le groupe est bien mieux qu’avant, même si encore loin d’être parfaites.


# Sprint 5

## Sprint Planning (Serge) :

**A eu lieu le 23/11/23.**

Planning du sprint :

**Samuel**:
- US17: Modifier et terminer la pull request de l'us 17 suite à des reviews
- US08: Continuer et essayer de terminer l'électronique
- US09: Continuer et essayer de terminer l'électronique

velocité : 70


**Martin**:
- US16: Terminer la page de profil.
- US20: Terminer sa US Perso sur la connexion de la sonde par wifi.
- US14bis: Rajouter à l'US14 la protection des routes du coté client.

vélocité: 75


**Jarod**:
- US12: Terminer sa US Perso
tache technique : faire un fichier de config pour transformer les routes et autre en fonction de l'environnement.
- Déploiement continue du site.

vélocité : 40


**Serge**:
 - US07: Terminer sa pull request sur le signup.
 - US15: Terminer cet us.
 - US18: Corriger la US perso en tenant en compte les remarques des profs

vélocité : 50


**Basil**:
 - US18: Corriger et terminer sa US perso en tenant en compte les remarques des profs

vélocité: 10

**Vélocité Total : 245**

## Sprint Review (Martin)

Cette review s'est plutôt bien passée. Ce qui a suscité le plus de réactions était l'User Story personnelle de Serge, où l'affichage des résultats n'a pas convaincu. Il a été reproché que les résultats affichés par l'User Story personnelle de Serge étaient limités. En effet, seuls les éléments chimiques présentant des problèmes étaient affichés. Les enseignants ont alors jugé qu'il serait plus pertinent d'afficher toutes les valeurs des éléments chimiques dans un tableau pour suivre leur évolution.

## Sprint Rétrospective (Martin)

Nous avons eu une rétrospective très courte. Mais les choses les plus importantes qui sont ressortis sont : 
- Serge devrait plus communiquer sur son travail en cours pour recevoir du feedback de ses pairs mais aussi du client.
- Basil devrait mettre plus d'y siens pour le bien du projet.
- Serge devrait plus expliquer ce qu'il ne comprends pas car à cause de cela il y a un décalage entre nous et nous ne nous comprenons pas.

Nous avons finalement retenu sur ce sprint que l'on sentait la lassitude et le manque de motivation sur la fin de ce projet à cause du fait que la sonde ne fonctionne pas comme prévu et que certaine fonctionnalité ont pris du retard ou n'ont pas pût être implémenté.