# PROJET DEVELOPPEMENT WEB AOUT
Grégoire Antoine 2TL2                                                                                                                                      Projet Développement web aout 2020 

Rapport projet développement web aout 2020

## 1.	Description du projet
Le projet consiste en un site de réservation en ligne pour ces viennoiseries du matin. L’idée m’est venue suite à une discussion avec mon boulanger qui m’expliquait que il ne parvenait presque plus a travailler les après midi suite au nombreuses commande qu’il reçoit par téléphone. Je lui ai donc proposer un site ou les gens pourraient réserver en ligne leur viennoiserie ou autre chose. Directement depuis un site. Ce qui fait que le boulanger en question n’a plus besoin de passer 3h au téléphone tous les jours.

## 2.	Choix des technologies
-	Front-end : J’ai choisis pur ma partie front end du html, et css qui sont les deux languages que je métrise le mieux. De plus au vu du temps que j’avais j’aurais eu beaucoup de mal à apprendre un langage supplémentaire. 
-	Back-End : J’ai choisis de travailler avec php qui est l’un des langages les plus utilisé sur le web. En effet celui-ci permet de faire de nombreuses choses et souvent plus facilement que d’autre langage web back-end tel que le javascript. Le php me sert de pont entre ma base de donnée et mon site mais aussi effectue diverses tâches au sein même de mon site web.
-	Données : J’ai choisis de travailler avec phpmyadmin et mysql car je suis très familier avec mysqsl ce qui m’apportais je trouve une part d’assurance dans la réalisation des tâches que je voulais et devait accomplir.


## 3.	User Stories
[Users stories](https://github.com/GregoireAntoine/ProjetDevWebaout/tree/master/users%20stories)
## 4.	Architecture
Le site fonctionne sur base de formulaire envoyé et de requête reçu de la base de donnée.
Les premières requêtes effectuées sur la base de données seront celles de login ou d’inscription. Ensuite lorsque l’utilisateur s’est loggé ou inscrit il a accès à l’ensemble du site.
Les données sont transmise via l’url et récupérer grâce à la méthode $_GET de php.
Pour ce qui est de l’utilisation d’une API j’étais désireux de rendre la tâche du boulanger encore plus aisé en permettant un payement directement sur la plateforme grâce à une API style paypal ou une autre de a même famille. Cependant je n’y suis malheureusement pas arrivé. 
Sur la page principale on peut apercevoir en bas à gauche un compteur d’ouverture de page.
## 5.	Hébergement
-	En ce qui concerne l’hébergement, j’ai beaucoup chercher et essayer mais n’ai jamais réussi à mettre ce site en ligne jusqu’à ce jour.


## 6.	IDE
Pour l’IDE utilisé j’ai travailler avec phpmyadmin pour le coté database, sa création et sa gestion. Mais aussi avec visualstudio pour la construcion du code de l’ensemble de mon site.

## 7.	Sécurité
Je pense que la grosse faille de sécurité se trouve dans le faite que je fasse transiter un grand nombre d’information depuis l’URL, j’aurais dût utiliser non pas GET maos POST.

## 8.	Amélioration
Il reste de nombreuses amélioration à apporter. D’abords je souhaiterais ajouté une page afin de modifier une commande. Les utilisateurs peuvent déjà visualiser leur commande mais ne peuvent pas y touché directement. La seul opération possible pour eux serait de faire une deuxième commande supplémentaire afin de rajouter des éléments. Mais il est, à l’heure d’aujourd’hui, impossible pour eux de supprimer une commande ou de la modifier directement en ajoutant ou en retirant des produits.
Aussi je souhaiterais faire en sorte que dans la commande le nom ne doive pas être rajouté mais directement repris de la base de données grâce à la connexion en login ou en inscription des utilisateurs.
Je devrais aussi prévoir une page pour après le passage de leurs commande disant que leur commande a bien été enregistré ou non.

## 9.	Conclusions 
J’ai beaucoup apprécié ce projet malgré les nombreux problème qui sont survenus. Mais aussi je suis déçu de ne pas avoir eu le temps de faire tous ce que je voulais faire pour rendre se site optimale au niveaux de son utilisation. 

Le point le plus difficile à avaler pour moi est le fait de ne pas avoir réussi à le mettre en ligne.

Mais ce projet m’a aussi permit de me renouer d’amitié avec la partie database/backend qui avant ce projet m’avait toujours beaucoup fait peur au vu d’une certaine incompréhension logique de cette partie du développement web. 


[Trello](https://trello.com/b/Be8H2aVG/projet-devweb-aout)