<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 16_VPN_Tunnels/schemas.md -->

# Schemas - 16 - VPN et tunnels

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

## Schema specifique VPN

~~~text
Client distant == tunnel chiffre == Passerelle VPN -- Reseau interne autorise
           IP virtuelle       routes VPN          controles d acces
~~~

Un VPN n est pas une permission universelle : il doit rester limite par routes, authentification et filtrage.

## Lecture conseillee du schema
- Identifier les equipements.
- Nommer les interfaces et reseaux.
- Preciser le sens du flux.
- Associer chaque etape a une commande de verification.
- Noter les hypotheses non prouvees.
