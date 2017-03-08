# Liste des requêtes disponibles

## Rechercher un client

**/customers/search**
```php
$search = $Api->post('/customers/search', ['query' => 'nom']);
```
Fait une recherche de "nom" dans  vos clients. Cette recherche s'effectue sur les champs suivants :
* Nom du client
* Nom du contact client

**retour**
* `$search->getCount()` : nombre de résultat
* `$search->getData()` : un tableau des résultats contenant
```php
[
    [ 
        'id' => 123, // Id du client
        'title' => "nom du client", // Nom du client
        'contact_name' => "Jean-Pierre Dupond", // Nom du contact
    ],
    [ ... ],
]
```

## Liste de mes clients : version légère

**/customers/lite**
```php
$customers = $Api->get('/customers/lite');
```
Retourne la liste de vos clients avec le minimum d'information

**retour**
* `$search->getCount()` : nombre de résultat
* `$search->getData()` : un tableau des résultats contenant
```php
[
    [ 
        'id' => 1234, // 
        'title' => "Nom du client", // Nom du client
        'contact_name' => 'Jean-Pierre Dupond', // Nom du contact
        'contact_email' => 'jp.dupont@client.fr', // email de contact 
        'contract_domains' => 3, // Nombre de domaine dans le contrat
        'contract_addresses' => 70, // Nombre d'adresse dans le contrat
        'contract_stop' => '2017-02-28', // Date de fin du contrat
        'has_mailin' => true, // A souscrit à l'offre Altospam
        'has_mailout' => true, // A souscrit à l'offre MailOut
        'has_pop' => false, // A souscrit à l'offre aMailOr
        'domains' => [
            0 => [
                'id' => 2, // Id du domaine
                'title' => 'client.fr', // Nom du domaine
            ],
            1 => [
                'id' => 45, // Id du domaine
                'title' => 'client.eu', // Nom du domaine
            ],
        ]
    ],
]
```

