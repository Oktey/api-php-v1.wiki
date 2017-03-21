# Utilisation de l'API Oktey

## Fonctionnalités
L'API permet à un revendeur de réaliser les opérations suivantes :

**en lecture**
* [[recherche d'un client|url-list#rechercher-un-client]]
* [[liste des clients|url-list#liste-de-mes-clients]]
* [[détail d'un client|url-list#détail-dun-client]]
 
**en écriture**
* [[création d'un client|url-list#créer-un-compte-client]]
* [[création d'une commande de test|url-list#créer-une-commande-de-test]]
* [[création d'un domaine|url-list#créer-un-domaine]]

## Exemple

Voici un fichier d'exemple permettant d'afficher la liste de vos clients

Vous trouverez vos identifiants sur votre interface revendeur : https://www.altospam.eu/rev/revendeur/settings.php

'apiId' et 'apiSecret' sont à remplacer par ces identifiants. 


```php
<?php
namespace App;

// Utiliser l'autoloader composer
require __DIR__ . '/vendor/autoload.php';

use Oktey\Api\Client;
use Exception;

// Afficher les erreurs en mode développement
ini_set('display_errors', 1); ini_set('html_errors', 1);

// Création de l'objet API
$Api = new Client('apiId', 'apiSecret');

try {
    // Requête sur l'api
    $response = $Api->get('/customers/lite');

    if ($response->success()) {
        // Récupération des données
        $customers = $response->getData();

        // affichage ;)
        var_dump($customers);
    } else {
        trigger_error(sprintf('Error %d : %s', $response->getStatus(), $response->getMessageError()), E_USER_WARNING);
    }
} catch(Exception $e) {
    // Oops !!!
    trigger_error(sprintf('Api Exception %d : %s', $e->getCode(), $e->getMessage()), E_USER_WARNING);
}
```

## Liste complète des urls
La liste complète des url's et leurs options se trouve sur cette page : [[Liste des URL's|url-list]]