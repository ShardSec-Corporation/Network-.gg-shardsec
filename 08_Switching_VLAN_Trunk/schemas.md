<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 08_Switching_VLAN_Trunk/schemas.md -->

# Schemas - 08 - Switching, VLAN et trunk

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

## Schema specifique VLAN

~~~text
PC VLAN10 -- access --+
                      | Switch A == trunk 802.1Q == Switch B -- access -- PC VLAN10
PC VLAN20 -- access --+

Trunk : transporte plusieurs VLAN avec tags 802.1Q
Access : appartient a un seul VLAN non tague cote poste
~~~

Deux VLAN se comportent comme deux reseaux logiques distincts. Pour communiquer entre eux, il faut du routage inter-VLAN.

## Lecture conseillee du schema
- Identifier les equipements.
- Nommer les interfaces et reseaux.
- Preciser le sens du flux.
- Associer chaque etape a une commande de verification.
- Noter les hypotheses non prouvees.
