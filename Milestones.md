Pour le MVP, nous avons choisi pour le côté fonctionnel de la banque d’embarquer les US suivantes : 

En tant que Client potentiel
Je veux m’inscrire chez CréditRama
Afin d'avoir un profil client

En tant que Client
Je veux que CréditRama crée automatiquement mon compte courant après l’inscription
Afin d’avoir mon premier compte disponible à l’inscription

En tant que Client
Je veux consulter la liste de mes comptes (identifiant du compte et solde)
Afin de connaître l’état de mes finances

En tant que Client
Je veux utiliser l’argent de un de mes comptes
Afin de le retirer en liquide d’une ATM

En tant que Client
Je veux ajouter de l’argent sur un de mes comptes
Afin de ne pas garder de liquide chez moi

En tant que banquier de CréditRama
Je veux pouvoir avoir la liste des clients CréditRama
Afin d’avoir des informations me permettant d’accéder à leur profil

En tant que banquier de CréditRama
Je veux pouvoir consulter le solde de n’importe quel compte 
Afin d’avoir plus d’information sur son état financier

En tant que banquier de CréditRama
Je veux pouvoir consulter l’historique de transactions de n’importe quel compte 
Afin de connaître les dépenses de son client

Au niveau de l’analyste, le but d’ici le MVP est de permettre à l’analyste de pouvoir créer des graphiques concernant les données des clients (sans parler du côté transactions et données bancaires, mais seulement des informations propres aux clients, comme leur provenance, leur âge…) en interagissant avec notre système. 

Un exemple de produit minimum pour l’analyste serait de lui permettre de créer un graphique en deux dimensions avec les données de son choix.

Nous allons devoir mettre en place un générateur de données approprié afin de permettre à l’analyste de générer des dashboards riches, variés et cohérents.

A la suite du MVP, nous chercherons à lier cette partie analyste aux transactions (qui se résumeront au MVP à du retrait et du versement dans un ATM) du client à la partie visualisation de l’analyste, ainsi que toutes les autres fonctionnalités bancaires (compte épargne, virement inter et intra-comptes) que nous implémenterons également.
