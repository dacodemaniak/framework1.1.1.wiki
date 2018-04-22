# Définir une entité

## Entité simple

Une entité simple doit être nommée : NomdelatableEntity.class.php et étendre la classe \wp\Database\Entities\Entity
Par exemple, pour définir une entité sur une table de la base de données appelée "site", vous aller créer :

App/Entities/Site/SiteEntity.class.php

Le constructeur de la classe peut ressembler à :

`
    public function __construct(){
		$classPath = explode("\\", __CLASS__);
		$className = array_pop($classPath);
		
		$this->name(strtolower(substr($className,0, -6)))
			->alias(strtoupper(substr($this->name(),0,1)));
		
		$this->columns = new Columns();
		
		$this->setScheme();
	}
`

N'oubliez pas d'initialiser la collection des colonnes avant de pouvoir définir le schéma de l'entité.

La définition du schéma peut ressembler à :

`
	protected function setScheme(){
		$column = new Column();
		$column->name("id")
			->alias($this->name . "_" . $column->name())
			->type("int")
			->primary(true)
			->auto(true);
		$this->hydrate($column);

		$column = new Column();
		$column->name("content")
		->alias($this->name . "_" . $column->name())
		->type("longtext")
		->jsonObject("SiteContent");
		$this->hydrate($column);
		
	}
`

Une entité qui définit une colonne de type jsonObject() (ie. content dans l'exemple) doit implémenter la classe EntityContent.class.php pour pouvoir profiter de données stockées au format JSON.

Exemple de classe "content" (SiteContent.class.php) :

`
<?php
/**
* @name SiteContent.class.php Service de récupération des données JSON de l'entité "site"
* @author IDea Factory (dev-team@ideafactory.fr) - Jan. 2018
* @package App\Entities\Site
* @version 0.1.0
**/
namespace App\Entities\Site;

use \wp\Database\Entities\JSONContent\JSONContent as JSON;

class SiteContent extends JSON {
	
	public function __construct(string $content){
		$this->content($content);
	}
	
	/**
	 * Retourne le label associé à l'e-mail
	 * @return string
	 */
	public function getMailLabel(){
		return $this->mailLabel;
	}
	
	/**
	 * Retourne la légende associé à l'e-mail
	 * @return string
	 */
	public function getMailLegend(){
		return $this->mailLegende;
	}
}
`
Un contenu JSON d'une table ressemble à :

`
{
    "title": [
        {
            "language": "fr-FR",
            "content": "Stratégie Digitale et Mobile"
        }
    ],
    "slogan": [
        {
            "language": "fr-FR",
            "content": "<em>Partenaire</em> de votre <em>stratégie digitale</em>"
        }
    ],
    "accroche": [
        {
            "language": "fr-FR",
            "content": "Et si Internet vous aidait à trouver des <em>Prospects</em>, en faire des <em>Clients</em> et développer votre <em>business</em>"
        }
    ],
    "description": [
        {
            "language": "fr-FR",
            "content": "Business Strategy Partners vous accompagne dans la transformation digitale de votre entreprise et fait de vos outils numériques une force commerciale."
        }
    ],
    "keywords": [
        {
            "language": "fr-FR",
            "content": ["stratégie commerciale","économie numérique","outils numériques","transformation digitale","accompagnement, audit et consulting"]
        }
    ],
   "telephone": {
        "label": [
            {
                "language": "fr-FR",
                "content": "Tél."
            }
        ],
        "value": [
           {
                "language": "fr-FR",
                "content": "(+33)6 13 06 87 34"
            }
        ]
    },
    "logo": "logo.png",
    "badge": "identite.png",
    "icons": [
        {
            "platform": "std",
            "content": "favicon.ico"
        },
        {
            "platform": "apple",
            "content": "apple_touch_icon"
        }
    ],
   "mail": {
        "label": [
            {
                "language": "fr-FR",
                "content": "Mail"
            }
        ],
        "legende": [
            {
                "language": "fr-FR",
                "content": "Contact"
            }
        ],
        "value": [
           {
                "language": "fr-FR",
                "content": "contact@business-strategy-partners.com"
            }
        ],
        "subject": [
           {
                "language": "fr-FR",
                "content": "BSP - Demande de contact"
            }
        ]
    },
    "open": true
}
`

# Utiliser les Repository 

Dans un contrôleur, importez les packages nécessaires pour gérer les entités :

`
use \wp\Database\Entities\Repository;
use \App\Entities\Some\Entity as Entity;
`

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