# Spécifications TD conception d’applications : CMDB

L’objectif ici est de coder une API REST permettant d’intéragir avec les données d’un parc serveur. Vous implémenterez les fonctionnalités CRUD sur l’ensemble des ressources que vous concevrez. L’objectif est d’intéragir avec une liste de serveurs et leurs composants, dont voici les spécifications :

* Un serveur est soit virtualisé, soit physique ;
* Il dispose de ressources matérielles (RAM, CPUs etc…) ;
* Il dispose d’un hostname qui lui est propre ;
* Il dispose d’un système de stockage :
 * Des disques durs, disposant chacun d’une capacité de stockage ;
 * Des partitions issues de ces disques ;
 * Les disques peuvent être aggrégés en tableaux RAID ;
* Il dispose de fonctionnalités réseaux :
 * Des interfaces réseaux ;
  * Chacune possédant une IP ;
 * Une passerelle par défaut ;
 * Une table de routage ;
* Il dispose de règles de sécurités :
 * L’IP de son firewall
 * Une liste de règles IPTables ;

## Exemples de requêtes http possibles

`GET http://tonappli.com/v1/servers`

```
Response :
Data: [
	{
	Id: 123,
	Type: ‘virtuel’,
	Hostname: ‘coucou.local’
},
{
	Id: 124,
	Type: ‘Physique’,
	Hostname: ‘toto.local’
}
]
```


 
`GET http://tonappli.com/v1/servers/123`

```
Response : 
Data: {
	Id: 123,
	Type: ‘virtuel’,
	Hostname: ‘coucou.local’
}
```

`GET http://tonappli.com/v1/servers/123/disks`

```
Response :
Data: [
	{
		Id: 234,
		Format: ‘ssd’,
		Size: ‘512G’
},
{
		Id: 235,
		Format: ‘hdd’,
		Size: ‘2048G’
}
]
```

`GET http://tonappli.com/v1/servers/123/nics`

```
Response :
Data: [
	{
		Id: 345,
		Ip: ’10.0.0.1’,
		mask: ‘255.255.255.0’
},
{
		Id: 346,
		ip: ’10.0.0.2’,
		mask: ‘255.255.255.0’
}
]
```


`POST http://tonappli.com/v1/servers`
```
Body: 

{
	Type: ‘virtual’,
	Hostname: ‘titi.local’
}
```


L’objectif est d’implémenter le CRUD pour chacune des ressources que vous décidez de créer, et de les imbriquer.


## Critères de notation

* Utilisation des notions de POO correspondant aux principes SOLID (héritage, classes abstraites, interfaces, composition etc…)
* Rédaction de tests unitaires
* Utilisation d’une Factory
* Utilisation de PR et de reviews
* Lisibilité et maintenabilité du code
* Description (en utilisant une librairie ou uniquement de commentaires) :
 * Clauses d’invariances
 * Contraintes de types
 * Pré et postconditions
* Non-violation des principes SOLID (analyser les sources de changements possibles)
* Bonus : tests d’intégration avec PostMan ou cURL


Note de groupe : cohérence et propreté du code, couverture de tests, démonstration

Note individuelle : commits, participation à différents aspects du projet, reviews des PR


## Conseils
* N’hésitez pas à utiliser des frameworks
* Vous pouvez communiquer entre groupes, partager du code
* Notez les problématiques auxquelles vous êtes confrontés, et surtout comment vous les avez résolues
