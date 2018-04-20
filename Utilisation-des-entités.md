# Définir une entité

## Entité simple

Une entité simple doit être nommée : NomdelatableEntity.class.php et étendre la classe \wp\Database\Entities\Entity
Par exemple, pour définir une entité sur une table de la base de données appelée "site", vous aller créer :

App/Entities/Site/SiteEntity.class.php

Le constructeur de la classe peut ressembler à :

`	public function __construct(){
		$classPath = explode("\\", __CLASS__);
		$className = array_pop($classPath);
		
		$this->name(strtolower(substr($className,0, -6)))
			->alias(strtoupper(substr($this->name(),0,1)));
		
		$this->columns = new Columns();
		
		$this->setScheme();
	}`
N'oubliez pas d'initialiser la collection des colonnes avant de pouvoir définir le schéma de l'entité.


Utiliser les Repository 

Dans un contrôleur, importez les packages nécessaires pour gérer les entités :

`use \wp\Database\Entities\Repository;
use \App\Entities\Some\Entity as Entity;`

Puis, dans une des méthodes de votre contrôleur :

`
		$repository = Repository::getRepository(new Entity());
		$repository->id = 1;
		$repository->selectBy();
		$site = $repository->get();
`

Repository::getRepository(new Entity())
Retourne une instance de "dépôt" de données à partir de l'entité définie.

Le "dépôt" dispose des méthodes : selectAll() ou selectBy() qui génèrent automatiquement une requête vers la base de données à partir des informations définies dans l'entité.

Vous pouvez définir une restriction (i.e $repository->id = 1) pour contraindre le "selectBy()" à ne retourner que certaines lignes de la table (en l'occurrence, la ligne dont la colonne "id" est égale à 1).

La méthode "get()" permet de récupérer la collection des données lues dans la base de données, ou l'enregistrement actif si la requête ne retourne qu'une seule ligne.

Vous pouvez utiliser le résultat dans une boucle "foreach" si la données retournées est une Collection, ou directement exploiter les données :

`
		echo "<br>id : " . $site->id; // Directement par le nom de la colonne (ou son alias)
		echo "<br>Téléphone : " . $site->telephoneValue; // Par l'attribut complexe d'un objet JSON
		echo "<br>Titre : " . $site->title; // Par un attribut d'un objet JSON simple
		echo "<br>E-Mail :" . $site->getMailLegend(); // Par une méthode spécifique définie dans la gestion des contenus JSON d'une entité
`