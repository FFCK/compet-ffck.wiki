###  Créer une liste de référence
Pour les compétitions dont les inscriptions se font à partir d'une liste de bateau, il faut créer une liste de référence.
* Transférer la course en local depuis le calendrier.
* Réaliser un export pce de cette course.
* Etablir sa liste de bateau, sous le format d'un fichier texte avec un identifiant de bateau par ligne.
* Editer l'export PCE en supprimant tout ce qui se trouve en dessous de la ligne [resultats]. Remplacer [resultats] par [code_bateaux], puis copier-coller en dessous la liste des identifiants bateau.
* Importer le fichier PCE ainsi créé dans Compet'FFCK. **A ce stade, aucun compétiteur n'apparaît dans "inscriptions", c'est normal avant la mise à jour globale qui intervient dans une des étapes suivantes**.
* Modifier la course ainsi créée, corriger les paramètres manquants si besoin, **choisir la valeur 9 Liste Référence dan le champs Etat et la valeur 3 Liste de référence dans le champs Type Inscription**.
* Faire un clic droit sur la course, puis Duplication - Fusion, Mise à Jour Globale.
* S'identifier dans Compet'FFCK.
* Faire un clic droit sur la course, puis Duplication - Fusion, Copie vers le Cloud.
* Se mettre sur le cloud dans la discipline concernée, cliquer sur Listes de Référence actives. Noter le Code de la liste que l'on vient de créer.

### Activer les inscriptions en ligne
* Aller dans le calendrier, cliquer sur la course concernée puis sur Passage Compétition Base Cloud.
* Dans la fenêtre qui s'ouvre, mettre éventuellement à jour les paramètres. Pour une ouverture différée des inscriptions, il faut choisir l'Etat 1. Pour une ouverture immédiate, il faut choisir l'état 2. **S'il n'y a pas de confirmations prévues, mettre une date antérieure à la date du jour**
* Choisir le type d'inscription. Si la course se base sur une liste de référence, choisir 2 comme Type Inscription, et renseigner le code de la liste relevé précédemment dans le champs Code Liste.
* Enregistrer les paramètres.

### Récupérer la liste des contacts clubs
L'organisateur peut avoir besoin de contacter les responsables de club ayant inscrits des embarcations, voilà comment faire:
* S'authentifier dans CompetFFCK
* Faire un clic droit de la course concernée sur le cloud
* Cliquer sur Inscriptions, puis sur Outils, Journal total des inscriptions
* Clic droit, Copie totale vers le presse papier
* Ouvrir un tableur (Excel, LibreOffice Calc ou autre), et coller le contenu
* Il faut enfin supprimer les doublons, sur la base de la colonne Code_adherent

