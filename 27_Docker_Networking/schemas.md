<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 27_Docker_Networking/schemas.md -->

# Schemas - 27 - Docker networking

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

## Schema specifique Docker

~~~text
Host
  docker0 bridge 172.17.0.0/16
    |-- conteneur web :80
    |-- conteneur client
  Port publie : localhost:8080 -> conteneur web:80
~~~

Le port publie expose un service sur l hote. Le DNS interne fonctionne surtout entre conteneurs d un meme reseau utilisateur.

## Lecture conseillee du schema
- Identifier les equipements.
- Nommer les interfaces et reseaux.
- Preciser le sens du flux.
- Associer chaque etape a une commande de verification.
- Noter les hypotheses non prouvees.
