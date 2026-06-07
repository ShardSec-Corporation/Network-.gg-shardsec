<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 07_Ethernet_MAC_ARP/schemas.md -->

# Schemas - 07 - Ethernet, MAC et ARP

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

## Schema specifique ARP

~~~text
PC A veut joindre 192.168.1.20
1. PC A diffuse : Who has 192.168.1.20 ?
2. PC B repond : 192.168.1.20 is at 00:11:22:33:44:55
3. PC A envoie ensuite une trame unicast vers cette MAC
~~~

ARP reste local au domaine de broadcast. Il ne traverse pas un routeur.

## Lecture conseillee du schema
- Identifier les equipements.
- Nommer les interfaces et reseaux.
- Preciser le sens du flux.
- Associer chaque etape a une commande de verification.
- Noter les hypotheses non prouvees.
