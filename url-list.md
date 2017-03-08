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

## Liste de mes clients : version complète

**/customers/full**
```php
$customers = $Api->get('/customers/full');
```
Retourne la même liste que la [version légère](#liste-de-mes-clients--version-légère) mais avec plus de détail concernant les domaines.

**retour**
* `$search->getCount()` : nombre de résultat
* `$search->getData()` : un tableau des résultats contenant, en plus des infos de la version légère, les données suivantes
```php
'domains' => [
    0 => [
        'id' => 1234,
        'title' => 'client.fr',
        'mailin' => [
            'servers' => [
                0 => [
                    'name' => 'd48',
                    'fqdn' => 'd48.altospam.com',
                    'priority' => 10,
                ],
                1 => [
                    'name' => 'u26',
                    'fqdn' => 'u26.altospam.net',
                    'priority' => 50,
                ],
            ],
            'dests' => [
                'servers' => [
                    0 => [
                        'port' => 25,
                        'fqdn' => 'mail1.reseller.com',
                        'ip' => [
                            'type' => 'A',
                            'ipv4' => '10.0.1.78',
                        ],
                        'email_filter' => 0,
                    ],
                    1 => [
                        'port' => 25,
                        'fqdn' => 'mail2.reseller.com',
                        'ip' => [
                            'type' => 'A',
                            'ipv4' => '10.0.1.79',
                        ],
                        'email_filter' => 0,
                    ],
                ],
                'randomize' => false,
                'byname' => false,
            ],
            'retention_status' => false,
        ],
    
        'mailout' => [
            'servers' => [
                0 => [
                    'name' => 'z07',
                    'fqdn' => 'z07.altospam.com',
                    'ip' => [
                        'type' => 'A',
                        'ipv4' => '163.172.6.78',
                    ],
                ],
                1 => [
                    'name' => 'z04',
                    'fqdn' => 'z04.altospam.com',
                    'ip' => [
                        'type' => 'A',
                        'ipv4' => '94.23.232.82',
                    ],
                ],
            ],
            'from' => [
                'ips' => [
                    0 => [
                        'ipv4' => '10.0.1.78',
                    ],
                    1 => [
                        'ipv4' => '10.0.1.79',
                    ],
                ],
            'retention_status' => false,
            ],
        ],
    ],
],
```
