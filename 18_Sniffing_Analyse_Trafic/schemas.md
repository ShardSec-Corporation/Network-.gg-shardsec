<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 18_Sniffing_Analyse_Trafic/schemas.md -->

# Schemas - 18 - Capture et analyse de trafic defensive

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

## Schema specifique du module

~~~text
Observation -> Hypothese -> Test local autorise -> Interpretation -> Documentation
~~~

Ce cycle evite les changements au hasard et rend le diagnostic reproductible.

## Lecture conseillee du schema
- Identifier les equipements.
- Nommer les interfaces et reseaux.
- Preciser le sens du flux.
- Associer chaque etape a une commande de verification.
- Noter les hypotheses non prouvees.
