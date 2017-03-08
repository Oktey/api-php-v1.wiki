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

## Liste de mes clients

**/customers**
```php
$customers = $Api->get('/customers');
```
Retourne la liste de mes clients des informations sur le contrat et les domaines.

**retour**
* `$search->getCount()` : nombre de résultat
* `$search->getData()` : un tableau des résultats contenant des informations contrat et domaine
```php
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
            'id' => 1234, // Id du domaine
            'title' => 'client.fr', // Nom de domaine
            // Information mailin / Altospam
            'mailin' => [
                // Serveurs Altospam assignés à ce client
                'servers' => [
                    0 => [
                        'name' => 'd48', // Nom court
                        'fqdn' => 'd48.altospam.com', // Nom fqdn
                        'priority' => 10, // Priorité à appliquer
                    ],
                    1 => [
                        'name' => 'u26',
                        'fqdn' => 'u26.altospam.net',
                        'priority' => 50,
                    ],
                ],
                // Options et Serveurs où Altospam renvoi les emails
                'dests' => [
                    'servers' => [
                        0 => [
                            // Nom FQDN du serveur
                            'fqdn' => 'mail1.reseller.com',
                            
                            // Port de renvoi
                            'port' => 25,
                            
                            // Statut du filtrage destinataire
                            // 0 : non connu
                            // 1 : activé
                            // -1 : désactivé
                            'email_filter' => 0, 
                        ],
                        1 => [
                            'port' => 25,
                            // Serveur au format adresse IP
                            'ipv4' => '10.0.1.79',
                            'email_filter' => 1,
                        ],
                    ],
                    // Envoi les emails aléatoirement sur l'un ou l'autre des serveurs
                    'randomize' => false,
                ],
                // Est-ce que les mails sont en rétention forcée sur nos serveurs
                'retention_status' => false,
            ],
        
            // Information mailout / Mailout
            'mailout' => [
                // Serveurs Mailout attribués au client
                'servers' => [
                    0 => [
                        'name' => 'z07', // Nom court
                        'fqdn' => 'z07.altospam.com', // Nom FQDN
                    ],
                    1 => [
                        'name' => 'z04',
                        'fqdn' => 'z04.altospam.com',
                    ],
                ],
                
                'from' => [
                    // adresses IP autorisées à nous envoyer des emails pour ce domaine
                    'ips' => [
                        0 => [
                            'ipv4' => '10.0.1.78',
                        ],
                        1 => [
                            'ipv4' => '10.0.1.79',
                        ],
                    ],
                // Est-ce que les mails sont explicitement refusé pour ce domaine
                'block_status' => false,
                ],
            ],
        ],
    ],
]
```
