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

