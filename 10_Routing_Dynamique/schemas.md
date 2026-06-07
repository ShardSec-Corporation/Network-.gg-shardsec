<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 10_Routing_Dynamique/schemas.md -->

# Schemas - 10 - Routing dynamique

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

## Schema specifique routage

~~~text
LAN A 10.0.1.0/24 -- R1 -- 10.0.12.0/30 -- R2 -- LAN B 10.0.2.0/24

Sur R1 : route vers 10.0.2.0/24 via R2
Sur R2 : route vers 10.0.1.0/24 via R1
~~~

Une route aller sans route retour produit une panne difficile a lire si l on ne verifie pas les deux sens.

## Lecture conseillee du schema
- Identifier les equipements.
- Nommer les interfaces et reseaux.
- Preciser le sens du flux.
- Associer chaque etape a une commande de verification.
- Noter les hypotheses non prouvees.
