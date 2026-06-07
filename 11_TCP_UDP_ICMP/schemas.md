<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 11_TCP_UDP_ICMP/schemas.md -->

# Schemas - 11 - TCP, UDP et ICMP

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

## Schema specifique TCP

~~~text
Client                         Serveur
  | -------- SYN ------------> |
  | <----- SYN, ACK ---------- |
  | -------- ACK ------------> |
  | ===== donnees TCP =======> |
~~~

UDP ne fait pas ce handshake. ICMP sert notamment aux messages de controle comme ping ou certaines erreurs.

## Lecture conseillee du schema
- Identifier les equipements.
- Nommer les interfaces et reseaux.
- Preciser le sens du flux.
- Associer chaque etape a une commande de verification.
- Noter les hypotheses non prouvees.
