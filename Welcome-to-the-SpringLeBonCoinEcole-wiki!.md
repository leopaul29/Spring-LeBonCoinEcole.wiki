Sujet unique du mini projet : faire une sorte de LeBonCoin mais au lieu d'avoir des régions on a des formations d'étudiants

On remplace la carte de France et les régions par des écoles locales (Polytech Templiers, Polytech Lucioles, Skema, Eurecom, IUTs etc.). Et on fait un site Web pour lequel chaque étudiant peut poster une petite annonce. Avantage : c'est local, si quelqu'un vend un jeu PS4 vous savez qu'il n'est pas très loin. On ajoutera la possibilité de faire non pas des ventes mais des "je cherche". Exemple, un étudiant cherche un babyfoot, il pourra poster une annonce de type "recherche" et non pas une annonce de type "vente". Dans un premier temps le site est gratuit (pas de système de paiement).

Note pour les étudiants très motivés : un système de paiement à la LeBonCoin et en proposant de poster aussi l'annonce sur LeBonCoin via son API.

On aura donc un système d'enregistrement d'utilisateurs, dans lesquels ils préciseront lieu (école), nom, pseudo, adresse mail, tel, photo facultative. Une fois enregistré il a le droit de poster ou supprimer des annonces.
On aura aussi des produits mis à la vente :
* Titre de l'annonce
* Catégories (jeu vidéo, instrument de musique, téléphone, etc -> voir sur le bon coin !) (Relation 1-n annonce -> catégories)
* Description
* Photos (ici, dans un premier temps on fera en entrant un URL mais option qui apporte bonus = support du téléchargement des photos, voir cours sur les Servlets, vers la fin. Penser à uploader dans un répertoire visible par le serveur et exposables via des URLs, le docroot du serveur, ou le répertoire où se trouvent les pages web du projet par exemple).
* Date de dépôt
* Date de fin
* Prix
* Lieu et nom de la personne, possibilité de la contacter par mail ou tel (comme dans le bon coin, là on a une relation 1-n entre les personnes et les annonces)

On pourra séparer les modèles annonce et produit ou tout gérer dans une seule classe. A vous de voir.
Optionnel : une interface d'administration pour gérer utilisateurs et produits/annonces et aussi ajouter des catégories et des lieux/écoles.

On pourra faire des recherches multi critères (catégories, lieux (écoles), description ou titre contient un mot clé (avec des Likes).

Contraintes :
1.	Avoir en plus des élèves imaginaires des autres écoles. En tout 500.
2.	Travail à faire en binôme.
3.	Mêmes contraintes que dans le TP à rendre (template, pagination, login/password pour se connecter que en mode "post d'annonce", pas besoin d'être loggué pour chercher).
4.	Utilisation de formulaires HTML5 pour date, nombres, etc. avec feedback CSS3
5.	Optionnel : upload de photos par drag'n'drop, géolocalisation optionnelle pour "deviner" le site sur lequel on est au moment où on fait une recherche (API de géolocalisation de HTML5) : par ex, on est aux lucioles, on peut faire une recherche "près de moi" et le système remplit le champ automatiquement pour chercher dans les écoles situées aux lucioles.
6.	Optionnel : utilisation d 'Ajax, autocompletion sur les catégories, etc.

