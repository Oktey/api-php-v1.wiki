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

## Détail d'un client

**/customer/<id>**
```php
$customer = $Api->get('/customer/1234');
```
Détail complet d'un client avec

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
    
    // Information sur les domaines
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
                
                // Serveurs MX actuellement configuré sur le DNS
                'mx' => [
                    'has_altospam' => true, // A un serveur altospam en MX
                    'has_external' => false, // A un serveur non altospam en MX
                    'has_cname' => false, // A un CNAME configuré en MX
                    'has_ip' => false, // A une IP directement dans le MX
                    'bad_server' => false, // A un mauvais serveur altospam configuré
                    'count_mx' => 1, // Nombre de MX configuré
                    'mx' => [
                        0 => [
                            'value' => 'a10.altospam.com', // enregistrement MX
                            'prio' => '10', // Priorité ou poid
                            'ip' => '62.210.143.122', // Adresse IP
                            'reverse' => 'a10.altospam.com', // Reverse de l'IP
                            'shortname' => 'a10', // Nom court
                            'is_altospam' => true, // Est un serveur altospam
                            'is_cname' => false, // Est un enregistrement CNAME
                        ],
                    ],
                ],
                
                // Liste des adresses emails connues
                'recipients' => [
                    // Adresses utilisées régulièrement
                    'used' => [
                        'mailbox1@client.fr',
                        'mailbox3@client.fr',
                    ],
                    // Toutes les adresses connues
                    'all' => [
                        'mailbox1@client.fr',
                        'mailbox2@client.fr',
                        'mailbox3@client.fr',
                    ],
                ],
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
                ],
                    
                // Est-ce que les mails sont explicitement refusé pour ce domaine
                'block_status' => false,
                
                // Liste des adresses expéditeurs connues
                'senders' => [
                    // Adresses utilisées régulièrement
                    'used' => [
                        'mailbox1@client.fr',
                        'mailbox3@client.fr',
                    ],
                    // Toutes les adresses connues
                    'all' => [
                        'mailbox1@client.fr',
                        'mailbox2@client.fr',
                        'mailbox3@client.fr',
                    ],
                ],
            ],
        ],
    ],
    
    // Paramètres du client
    'settings' => [],
    
    // Administrateurs 
    'admins' => 
        0 => [
            'id' => 2604,
            'name' => 'Henri MARTIN',
            'email' => 'support@client.fr',
            'acl' => [
                'super_admin' => true, // super admin
                'daf' => int 1, // Directeur administratif et financier
                'top_qty' => int 20, // nombre de mail affiché dans le classement "top"
                // paramètres altospam
                // 0 : pas d'accès
                // 1 : accès lecture
                // 2 : accès modification, détail ou libération
                'mailin' => [
                    'settings' => 2, // Paramètres
                    'logs' => 2, // Logs
                    'stats' => 1, // Statistiques
                    'top' => 1, // Classement
                    'queue' => 1, // File d'attente
                ],
                'mailout' => [
                    'settings' => 2, // Paramètres
                    'logs' => 1, // Logs
                    'stats' => 1, // Statistiques
                    'top' => 1, // Classement
                    'queue' => 1, // File d'attente
                ],
            ],
        ],
    ],
]
```

## Créer un compte client

**/customer/create**
```php
$response = $Api->post('/customer/create', $arguments = [] );
```
Création d'un compte client

**arguments de création**
Les lignes avec **\*** sont obligatoires
```php
$arguments = [ 
    'title' => "Nom du client", // * Nom du client
    'contact_name' => "Nom du contact", // * Nom du contact
    'contact_email' => "email@client.fr", // * Email du contact
    'contact_phone' => "01.23.45.67.89", // téléphone de contact
    'address1' => "10 rue de la liberté", // Adresses (une ligne)
    'address2' => "BP 123, CEDEX 9", // Complément d'adresse (une ligne)
    'postcode' => "12345", // Code postal
    'locality' => "Commune", // Commune
    'country' => "France", // Pays format textuel
    'infos' => "Texte libre d'information",  // Note revendeur
    'tva_number' => "FR760123456789", // Numéro TVA Intracommunautaire
];
```
**retour**
* `$response->getData()` : un tableau contenant l'identifiant du client créé
```php
var_dump($response->getData());
// [ 'id' => 12345 ]
```