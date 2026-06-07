<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 13_HTTP_HTTPS_TLS/schemas.md -->

# Schemas - 13 - HTTP, HTTPS et TLS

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

## Schema specifique HTTP/TLS

~~~text
Client -> DNS -> IP du site
Client -> TCP 443 -> Serveur
Client <-> TLS handshake <-> Serveur
Client -> HTTP GET / sur canal chiffre
Serveur -> HTTP 200 + headers + corps
~~~

HTTPS n est pas un protocole totalement separe : c est HTTP transporte dans un tunnel TLS.

## Lecture conseillee du schema
- Identifier les equipements.
- Nommer les interfaces et reseaux.
- Preciser le sens du flux.
- Associer chaque etape a une commande de verification.
- Noter les hypotheses non prouvees.
