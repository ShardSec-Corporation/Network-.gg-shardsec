<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 12_DNS_DHCP_NAT/schemas.md -->

# Schemas - 12 - DNS, DHCP et NAT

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

## Schema specifique DNS, DHCP, NAT

~~~text
DHCP DORA : Discover -> Offer -> Request -> Ack
DNS       : client -> resolver -> serveurs DNS -> reponse
NAT/PAT   : 192.168.1.10:51514 -> IP_publique:40001 -> Internet
~~~

DNS donne un nom, DHCP donne une configuration, NAT traduit des adresses pour sortir d un reseau prive.

## Lecture conseillee du schema
- Identifier les equipements.
- Nommer les interfaces et reseaux.
- Preciser le sens du flux.
- Associer chaque etape a une commande de verification.
- Noter les hypotheses non prouvees.
