# Table des matières

[Arborescence du site 3](#_Toc104136137)

[Base de données 4](#_Toc104136138)

[Accès au site et connexion 5](#_Toc104136139)

[Accueil et bandeau navigation 7](#_Toc104136140)

[Formulaire rapport et ajout rapport 8](#_Toc104136141)

[Liste déroulante 8](#_Toc104136142)

[Bouton remplaçant 9](#_Toc104136143)

[Ajout du rapport 10](#_Toc104136144)

[Message type alerte 11](#_Toc104136145)

[Consultation des données : médicaments et praticiens 13](#_Toc104136146)

[Consultation, modification et suppression des données : rapports de visite 14](#_Toc104136147)

[Affichage et case sélection 14](#_Toc104136148)

[Filtrage des rapports 14](#_Toc104136149)

[Affichage du motif 16](#_Toc104136150)

[Suppression 17](#_Toc104136151)

[Modification 17](#_Toc104136152)

[Formulaire 17](#_Toc104136153)

[Application des modifications 18](#_Toc104136154)

# Arborescence du site

![](RackMultipart20220612-1-ar3glq_html_ad81c3cca470352d.png)

# Base de données

![](RackMultipart20220612-1-ar3glq_html_600270bd9eb651a3.png)

# Accès au site et connexion

Le système de connexion est anti injection SQL de plusieurs manières :

![](RackMultipart20220612-1-ar3glq_html_fa323300a1a3b03b.png)

Les inputs dans le formulaire de login ont un nombre de caractères maximum. Les requêtes SQL ne peuvent donc pas être écrites en entier.

Quand l&#39;utilisateur entre un identifiant et un mot de passe, seul l&#39;identifiant est dans la requête SQL.

![](RackMultipart20220612-1-ar3glq_html_97163642613d9ec1.png)

Puis le hash du mot de passe dans la base est comparé avec le hash du mot de passe rentré dans le formulaire de connexion grâce à la fonction _password\_verify._

![](RackMultipart20220612-1-ar3glq_html_6b2b0e25bfd7d36e.png)

Si les mots de passe sont identiques, l&#39;utilisateur est connecté et ses informations tel que son matricule sont stockées dans des variables de sessions.

![](RackMultipart20220612-1-ar3glq_html_4de5e9d377a4d57.png)

Enfin il est redirigé vers une page invisible qui elle à son tour, le redirige vers l&#39;accueil de sa position dans l&#39;entreprise.

![](RackMultipart20220612-1-ar3glq_html_f1289a9e732fcf09.png)

Si l&#39;utilisateur arrive sur la page de connexion alors qu&#39;il est déjà connecté, il sera automatiquement redirigé.

# Accueil et bandeau navigation

Dans l&#39;accueil, il y a quatre boutons qui redirigent vers quatre pages.

A partir de l&#39;accueil et sur toutes les autres pages se trouve un bandeau de navigation au nord de la page.

Les informations dans ce bandeau sont dynamiques et affiche le nom et le matricule du visiteur connecté.

![](RackMultipart20220612-1-ar3glq_html_9c5dc4c863624bd9.png)

# Formulaire rapport et ajout rapport

## Liste déroulante

Pour afficher ces listes déroulantes, nous récupérons dans une variables toutes les informations de la table des patriciens ou des médicaments.

![](RackMultipart20220612-1-ar3glq_html_7e4f21118fa2de37.png)

Puis dans une balise \&lt;select\&gt;, un _foreach_ qui affiche une balise \&lt;option\&gt; pour chaque médicament.

![](RackMultipart20220612-1-ar3glq_html_3a73e9e82516f743.png)

## Bouton remplaçant

![](RackMultipart20220612-1-ar3glq_html_12e34dc0446e5c46.png) ![](RackMultipart20220612-1-ar3glq_html_9ecec46dac879aba.png)

L&#39;affichage de cette _textbox_ se fait grâce à du jQuery.

Une librairie jQuery et un fichier contenant un script sont importés :

![](RackMultipart20220612-1-ar3glq_html_70d8d5dd585dba6d.png)

Puis le script est écrit pour que la textbox s&#39;affiche et disparaisse quand on clique sur la cache à cocher.

![](RackMultipart20220612-1-ar3glq_html_d1577ca5ceb92a1f.png)

## Ajout du rapport

Dans un premier temps, nous récupérons les valeurs rentrées dans le formulaire :

![](RackMultipart20220612-1-ar3glq_html_db0803d25e09f81e.png)

Puis nous vérifions les valeurs de la date et des médicaments, la date ne doit pas être ultérieure à la date de création du rapport et les deux médicaments ne doivent pas être les mêmes.

![](RackMultipart20220612-1-ar3glq_html_f5e2acf2215114b5.png)

S&#39;il y a une erreur, une variable de session est créée et un message d&#39;erreur s&#39;affichera sur la page du formulaire après redirection.

Dans le bilan du rapport, si le visiteur a rentré certains caractères qui pourraient poser problème, ils seront remplacés par des caractères d&#39;échappement

![](RackMultipart20220612-1-ar3glq_html_1bd53537d39a2945.png)

Puis quand les valeurs sont prêtes à être envoyer dans la base de données, la requête est créée et envoyée :

![](RackMultipart20220612-1-ar3glq_html_92332b8c1cfae140.png)

## Message type alerte

Il y a plusieurs types alertes : erreurs ou informatifs. Pour en afficher quand par exemple un rapport est bien ajouté : une variable de session est créée dans la page d&#39;ajout du rapport puis redirige vers la page formulaire du rapport.

![](RackMultipart20220612-1-ar3glq_html_4f937fbe870886e0.png)

Enfin, affiche le message et détruit la variable de session.

![](RackMultipart20220612-1-ar3glq_html_c48b36bd6c3ecd34.png)

# Consultation des données : médicaments et praticiens

Pour la consultation des médicaments et praticiens, la technique est la même que pour les listes déroulantes mais en format tableau.

Nous récupérons toutes les données dans une variables :

![](RackMultipart20220612-1-ar3glq_html_204b2165f3a711ed.png)

Puis dans une balise \&lt;table\&gt;, un script PHP qui crée les lignes dans la table avec un _foreach._

![](RackMultipart20220612-1-ar3glq_html_aecc81ae035805a9.png)

# Consultation, modification et suppression des données : rapports de visite

## Affichage et case sélection

L&#39;affichage des rapports fonctionne de la même façon que pour les praticiens ou les médicaments. Il y a une colonne spéciale pour sélectionner les rapports. La valeurs des cases à cocher sont l&#39;ID (clé primaire du rapport) et sont affichées en PHP. Les visiteurs ne peuvent sélectionner que leurs propres rapports, il n&#39;y a donc pas de case à cocher pour les rapports des autres.

![](RackMultipart20220612-1-ar3glq_html_3fa44e502a80ae67.png)

Le nom des cases à cocher est _supprChecked[]_ car la variable POST qu&#39;elles rempliront sera une liste contenant autant de valeurs que de cases sélectionnées.

En haut du tableau se trouvent deux boutons permettant soit de supprimer et modifier les rapports sélectionnés, ces boutons redirigent vers des pages différentes dans le même formulaire (\&lt;form\&gt;) grâce à l&#39;attribut _formaction_ dans le bouton.

![](RackMultipart20220612-1-ar3glq_html_b25e08b7d83a8927.png)

## Filtrage des rapports

Il y a une page filtrageRapportForm.php qui est incluse haut dessus du tableau des rapports.

![](RackMultipart20220612-1-ar3glq_html_fd570bf7ee309fa5.png)

Il est possible d&#39;afficher ses propres rapports ou ceux de tout le monde grâce à des boutons radios et de choisir tous les rapports sur un seul praticien. La sélection du praticien avec une liste déroulante fonctionne de la même manière que dans le formulaire d&#39;ajout.

Dans le script créant la requête du filtrage, on récupère le matricule de l&#39;utilisateur ainsi que ses choix.

Si une variable de session ne contient de requête alors la requête par défaut s&#39;exécute.

Sinon on la récupère et on l&#39;exécute.

![](RackMultipart20220612-1-ar3glq_html_711f625400fd1dbf.png)

## Affichage du motif

Dans la base de données le motif est sous la forme d&#39;un nombre allant de 1 à 4. Un _switch_ permet de convertir ce nombre en nom de motif :

![](RackMultipart20220612-1-ar3glq_html_bf63594ec8de3ecf.png)

## Suppression

Nous récupérons pour chaque valeur (_foreach_) de _supprChecked[]_et exécutons les commandes de suppressions de rapports :

![](RackMultipart20220612-1-ar3glq_html_782b4ce5f7d85eef.png)

## Modification

### Formulaire

Nous récupérons les valeurs de _supprChecked[]_ que nous mettons dans une variable de session car les valeurs devront être réutilisées plus tard.

Ainsi que pour chaque rapport sélectionné, nous créons une requête SQL et l&#39;exécutons puis nous mettons ces valeurs dans un variable tableau (array).

![](RackMultipart20220612-1-ar3glq_html_1494707d2e4e83b8.png)

Ensuite dans un tableau (html), nous faisons comment dans la page consultation des rapports (avec un foreach) sauf que à la place des valeurs écrites en sur la page, elles sont écrites dans une balise _\&lt;input\&gt;_ avec l&#39;attribut _value_ pour pouvoir être changées.

Tous les _\&lt;input\&gt;_ du formulaire de modifications sont avec des crochets ([]) et sont donc des listes.

![](RackMultipart20220612-1-ar3glq_html_4028fb8b6aabaf51.png)

Dans le cas des listes déroulantes, le principe est le même cependant la valeur actuelle dans le rapport doit être sélectionnée par défaut alors avec un _if_ on teste la valeur à afficher et la valeur actuelle et on affiche ou non la balise _\&lt;option\&gt;_ avec l&#39;attribut _selected=&#39;selected&#39;_.

![](RackMultipart20220612-1-ar3glq_html_8d56dfbb3c45595a.png)

### Application des modifications

Dans un premier temps on récupère dans une variable tous les rapports sélectionnés ainsi que leur nombre :

![](RackMultipart20220612-1-ar3glq_html_488d58bcc86abb3e.png)

![](RackMultipart20220612-1-ar3glq_html_f860b61ae61f30e1.png)On crée une requête et on exécute avec tous les rapports non modifiés :

Puis dans un for avec comme expression :

![](RackMultipart20220612-1-ar3glq_html_6f7426a9f913a62f.png)

Pour chaque boucle la variable $cpt incrémente de 1, l&#39;expression de teste : le compteur de doit pas être supérieur ou égale au nombre total de rapports.

Nous récupérons les valeurs des \&lt;input\&gt; du formulaire de modification :

![](RackMultipart20220612-1-ar3glq_html_cf6300754cbff4f6.png)

La variable $cpt est utilisée pour indiquer l&#39;indice de la variable POST.

Enfin nous vérifions si la valeur récupérée est la même que celle actuelle dans le rapport non modifié. Si les deux ne sont pas identiques une requête de modification est exécutée :

![](RackMultipart20220612-1-ar3glq_html_4615f483d781f7e5.png)