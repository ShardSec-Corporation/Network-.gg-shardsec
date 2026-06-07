<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 02_Modeles_OSI_TCPIP/schemas.md -->

# Schemas - 02 - Modeles OSI et TCP/IP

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

## Schema specifique OSI/TCP-IP

~~~text
Application  | HTTP, DNS, DHCP        | Donnees
Presentation | encodage, TLS concept   | Donnees
Session      | dialogue logique        | Donnees
Transport    | TCP, UDP                | Segment/Datagramme
Reseau       | IP, routage             | Paquet
Liaison      | Ethernet, MAC, ARP      | Trame
Physique     | cable, radio, signal    | Bits
~~~

L encapsulation ajoute des informations de haut en bas. La decapsulation les lit de bas en haut a l arrivee.

## Lecture conseillee du schema
- Identifier les equipements.
- Nommer les interfaces et reseaux.
- Preciser le sens du flux.
- Associer chaque etape a une commande de verification.
- Noter les hypotheses non prouvees.
