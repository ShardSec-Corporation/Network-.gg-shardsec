<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 06_Sous_Reseautage_Subnetting/schemas.md -->

# Schemas - 06 - Sous-reseautage et subnetting

## Topologie de reference

~~~text
[Client]
   |  trame / paquet / segment selon la couche
[Switch LAN] ---- [Serveur local]
   |
[Routeur / passerelle]
   |
[Internet ou reseau distant autorise]
~~~

Cette topologie sert de base mentale. Selon le module, le point important peut etre l adresse, le port, la route, le service, la regle de filtrage ou la capture.

## Flux client serveur

~~~text
Client                         Serveur
  | -- resolution / connexion --> |
  | -- requete -----------------> |
  | <-- reponse ---------------- |
  | -- fermeture ou maintien --> |
~~~

Un flux complet a un aller et un retour. Beaucoup de pannes viennent d un retour bloque, d une resolution incorrecte ou d un service absent.

## Schema specifique adressage

~~~text
Adresse : 192.168.10.34/24
Masque  : 255.255.255.0
Reseau  : 192.168.10.0
Hotes   : 192.168.10.1 a 192.168.10.254
Broadcast : 192.168.10.255
~~~

Le prefixe indique combien de bits appartiennent a la partie reseau. Le reste sert aux hotes.

## Lecture conseillee du schema
- Identifier les equipements.
- Nommer les interfaces et reseaux.
- Preciser le sens du flux.
- Associer chaque etape a une commande de verification.
- Noter les hypotheses non prouvees.
