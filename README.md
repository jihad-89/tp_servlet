TP_Servlet – Loterie Virtuelle

Description :
Application web Java EE simulant une loterie : l’utilisateur saisit son nom, un gain aléatoire est généré et enregistré dans une base MySQL, avec affichage des 5 derniers résultats. Les noms interdits sont bloqués via un filtre (blacklist).

Technologies :
Java 23, Servlets, JSP, JDBC, MySQL, Tomcat 9, Eclipse EE

Fonctionnalités :

Formulaire de saisie du nom

Calcul et affichage d’un gain aléatoire

Stockage des résultats dans MySQL

Filtre blacklist pour noms interdits

Gestion des erreurs 404 et 500

Installation :

Cloner le dépôt :

git clone https://github.com/jihad-89/tp_servlet.git


Importer dans Eclipse EE

Ajouter le pilote JDBC (mysql-connector-j-8.x.jar)

Configurer la base MySQL loterie

Déployer sur Tomcat 9 et accéder à greetings.jsp
