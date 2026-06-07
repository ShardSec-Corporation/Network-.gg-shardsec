<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 04_Adresses_IPv6/schemas.md -->

# Schemas - 04 - Adresses IPv6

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

## Schema specifique IPv6

~~~text
2001:0db8:0000:0000:0000:ff00:0042:8329
2001:db8::ff00:42:8329
|---- prefixe global ----|--- interface ID ---|

fe80::/10  -> link-local, valable sur le lien local
::1        -> loopback
ff00::/8   -> multicast
~~~

La compression supprime des zeros, mais elle ne change pas la valeur de l adresse.

## Lecture conseillee du schema
- Identifier les equipements.
- Nommer les interfaces et reseaux.
- Preciser le sens du flux.
- Associer chaque etape a une commande de verification.
- Noter les hypotheses non prouvees.
