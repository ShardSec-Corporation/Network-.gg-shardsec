<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 15_Firewall_ACL/cours.md -->

# Cours - 15 - Firewall et ACL

## Explication simple
Firewall et ACL sert a comprendre une partie precise du chemin entre une application et le reseau. Imaginez une conversation organisee : chaque notion a un role, une place et des limites. Le but n est pas de memoriser des mots, mais de savoir quoi verifier quand une communication fonctionne, ralentit ou echoue.

Les notions principales sont : firewall, filtrage entrant, filtrage sortant, stateful, stateless, ACL, ports, politiques deny allow, ufw, iptables, Windows Firewall, bonnes pratiques. Lisez-les comme une carte : d abord le vocabulaire, ensuite les relations, enfin les commandes qui prouvent l etat reel.

## Explication technique
- **firewall** : notion a comprendre, a reconnaitre dans un schema, puis a utiliser dans un diagnostic simple.
- **filtrage entrant** : notion a comprendre, a reconnaitre dans un schema, puis a utiliser dans un diagnostic simple.
- **filtrage sortant** : notion a comprendre, a reconnaitre dans un schema, puis a utiliser dans un diagnostic simple.
- **stateful** : notion a comprendre, a reconnaitre dans un schema, puis a utiliser dans un diagnostic simple.
- **stateless** : notion a comprendre, a reconnaitre dans un schema, puis a utiliser dans un diagnostic simple.
- **ACL** : notion a comprendre, a reconnaitre dans un schema, puis a utiliser dans un diagnostic simple.
- **ports** : notion a comprendre, a reconnaitre dans un schema, puis a utiliser dans un diagnostic simple.
- **politiques deny allow** : notion a comprendre, a reconnaitre dans un schema, puis a utiliser dans un diagnostic simple.
- **ufw** : notion a comprendre, a reconnaitre dans un schema, puis a utiliser dans un diagnostic simple.
- **iptables** : notion a comprendre, a reconnaitre dans un schema, puis a utiliser dans un diagnostic simple.
- **Windows Firewall** : notion a comprendre, a reconnaitre dans un schema, puis a utiliser dans un diagnostic simple.
- **bonnes pratiques** : notion a comprendre, a reconnaitre dans un schema, puis a utiliser dans un diagnostic simple.

Une bonne analyse reseau se fait en trois temps :

1. **Observer** : relever l adresse, l interface, le port, le protocole, le chemin ou le journal utile.
2. **Interpreter** : comparer l observation avec le fonctionnement attendu du module.
3. **Verifier** : reproduire le test avec une commande simple, puis noter le resultat.

## Vocabulaire important
- **firewall** : concept numero 1 du module; retenez sa definition, son role, un exemple et une erreur classique.
- **filtrage entrant** : concept numero 2 du module; retenez sa definition, son role, un exemple et une erreur classique.
- **filtrage sortant** : concept numero 3 du module; retenez sa definition, son role, un exemple et une erreur classique.
- **stateful** : concept numero 4 du module; retenez sa definition, son role, un exemple et une erreur classique.
- **stateless** : concept numero 5 du module; retenez sa definition, son role, un exemple et une erreur classique.
- **ACL** : concept numero 6 du module; retenez sa definition, son role, un exemple et une erreur classique.
- **ports** : concept numero 7 du module; retenez sa definition, son role, un exemple et une erreur classique.
- **politiques deny allow** : concept numero 8 du module; retenez sa definition, son role, un exemple et une erreur classique.
- **ufw** : concept numero 9 du module; retenez sa definition, son role, un exemple et une erreur classique.
- **iptables** : concept numero 10 du module; retenez sa definition, son role, un exemple et une erreur classique.
- **Windows Firewall** : concept numero 11 du module; retenez sa definition, son role, un exemple et une erreur classique.
- **bonnes pratiques** : concept numero 12 du module; retenez sa definition, son role, un exemple et une erreur classique.

## Exemples concrets
- Un utilisateur dit "Internet ne marche plus" : on ne conclut pas trop vite; on teste d abord la configuration locale, la passerelle, le DNS, puis le service vise.
- Un serveur repond sur un port mais pas depuis un autre reseau : il faut distinguer service local, route, firewall et resolution de nom.
- Une capture montre des paquets mais pas de reponse : cela peut indiquer un filtrage, une route retour absente ou une cible inactive.
- Une documentation mentionne seulement "le routeur" : elle est incomplete si elle ne precise pas interface, reseau, passerelle et responsabilite.

## Analogies faciles
- Le reseau ressemble a un service postal : adresse, enveloppe, centre de tri, itineraire et accuse de reception jouent chacun un role.
- Les couches ressemblent a une equipe : chaque personne traite une responsabilite limitee et transmet un resultat propre.
- Les commandes sont les instruments de mesure : elles ne remplacent pas le raisonnement, elles le confirment.

## Cas d utilisation reels
- Un poste ne joint plus un service : on verifie firewall, puis on descend couche par couche.
- Une documentation reseau doit nommer clairement firewall, filtrage entrant, filtrage sortant pour eviter les interpretations.
- Un changement de configuration est valide par une commande, un test et une trace ecrite.
- En contexte securite, l analyse reste defensive : comprendre, limiter l exposition, journaliser et corriger.

## Pieges frequents
- Confondre symptome et cause.
- Tester un nom DNS alors que l on veut tester une IP.
- Oublier le sens du flux : client vers serveur, puis reponse serveur vers client.
- Modifier plusieurs elements a la fois et perdre la preuve de ce qui a corrige la panne.
- Supposer qu une commande sans erreur signifie que toute la chaine fonctionne.
- Ignorer les journaux et l horodatage des evenements.

## Bonnes pratiques
- Documenter l etat initial avant modification.
- Utiliser des tests locaux ou autorises uniquement.
- Nommer clairement interfaces, reseaux, ports et services.
- Garder les captures et sorties de commandes utiles avec la date.
- Revenir a une configuration connue si le test degrade la situation.
- Expliquer la correction avec la couche ou le concept concerne.

## Resume final
Ce module donne un vocabulaire et une methode. Vous devez savoir relier firewall, filtrage entrant, filtrage sortant, stateful a des observations concretes. Le progres se mesure a votre capacite a expliquer un flux et a prouver chaque etape avec une commande ou un schema.

## A retenir
- Un diagnostic fiable avance du simple vers le complexe.
- Une hypothese doit etre verifiee par une observation.
- Les labs restent locaux, personnels ou explicitement autorises.
- La documentation est une competence technique, pas une formalite.
