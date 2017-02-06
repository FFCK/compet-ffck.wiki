# Suivi des versions de Compet'FFCK
La page ci-dessous recense les évolutions (corrections de bug, ajouts de fonctionnalités) de Compet'FFCK, au fil des versions.

## 05/02/2017 - Version 1.7.n
Première version de test pour les responsables de commission.

## 06/02/2017 - Version 1.7.o
* Possibilité de définir la ou les bases de données cibles (MySQL ou SQLite)
* [exemple competFFCK.xml avec balise database intégrant plusieurs bases](http://www.agil.fr/github/competFFCK.xml)
* (a noter les balises navigation et connectors pour informations ...)

* Les Fenêtres d'administration et de configuration compétition ne sont plus flottantes mais s’intègrent plus classiquement dans le AUI manager.
* Module d'édition : mise en place d'éditions fonctionnant indépendamment du nombre d'équipiers dans un bateau 
`
			<lua>nb_equipiers = GetNbEquipiers(BodyField('Code_bateau'));</lua>
			<if>(nb_equipiers == 1)<then>
			<horizontal h="0.4cm">
				<text w="20"><font bold="1"/>Bateau</text>
				<text w="30"><align h="left"/>(BodyField('Code_categorie')..' - '..GetEpreuve(BodyField('Code_categorie'),'Libelle_long'))</text>
				<text w="10"><align h="right"/>Point</text>
			<font border="0"/>
			</horizontal>
			</then><else>
			<horizontal h="(tostring(0.4*nb_equipiers)..'cm')">
				<vertical w="20">
					<for variable="equipier" start="1" stop="(nb_equipiers)">
						<text h="1"><font bold="1"/>(GetEquipier(BodyField('Code_bateau'),equipier,'Nom')..' '..GetEquipier(BodyField('Code_bateau'),equipier,'Prenom'))</text>
					</for>
				</vertical>
				<text w="30" ><align h="left"/>(BodyField('Code_categorie')..' - '..GetEpreuve(BodyField('Code_categorie'),'Libelle_long'))</text>
				<text w="10" ><align h="right"/>Point</text>
			<font border="0"/>
			</horizontal>

`  

 

