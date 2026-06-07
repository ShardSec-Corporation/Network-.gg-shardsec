<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 14_WiFi_Bases_Securite/lab.md -->

# Lab - 14 - WiFi, bases et securite

## Objectif du lab
Mettre en pratique WiFi, bases et securite dans un environnement local, personnel ou explicitement autorise. Le lab vise la comprehension et le diagnostic defensif.

## Environnement recommande
- Un poste Windows, Linux ou une VM locale.
- Un terminal.
- Optionnel : Docker, Wireshark ou une VM selon le module.
- Aucun systeme tiers, aucune cible publique, aucun contournement.

## Materiel ou logiciels necessaires
- Commandes de base du systeme.
- Outils du module : netsh wlan show interfaces, nmcli wifi, iw dev, ipconfig.
- Un fichier de notes pour conserver les observations.

## Schema du lab

~~~text
[Votre poste] ---- [reseau local personnel ou loopback]
      |
      +---- commandes d observation
      +---- notes et captures locales si necessaire
~~~

## Etapes detaillees
1. Ouvrir un terminal.
2. Noter le systeme, l heure et le contexte du test.
3. Executer : `netsh wlan show interfaces`.
4. Relever les informations importantes.
5. Executer : `nmcli device wifi list`.
6. Comparer les resultats avec le schema du module.
7. Provoquer uniquement une variation sans danger si possible, par exemple changer de cible locale ou relancer le service de lab.
8. Refaire le test et noter la difference.

## Commandes
- `netsh wlan show interfaces` : Diagnostiquer son WiFi local.
- `nmcli device wifi list` : Comparer canaux et signal.
- `iw dev` : Identifier l interface sans fil.
- `ipconfig /all` : Verifier rapidement la configuration IP Windows.
- `ip addr show eth0` : Lire l adressage IP local sous Linux.

## Verifications
- Les commandes ciblent votre machine, loopback, une VM, un conteneur ou votre reseau personnel autorise.
- Les resultats sont notes avec suffisamment de contexte.
- Vous savez dire ce que chaque commande prouve et ce qu elle ne prouve pas.

## Questions de comprehension
1. Quel concept du module a ete observe directement ?
2. Quelle information reste inconnue apres les commandes ?
3. Quelle erreur frequente ce lab permet-il d eviter ?
4. Quelle preuve garderiez-vous dans une documentation ?

## Nettoyage du lab
- Fermer les terminaux de test.
- Arreter les services, conteneurs ou captures demarres pour le lab.
- Supprimer les fichiers temporaires non utiles.
- Conserver uniquement les notes et captures explicitement pedagogiques.

## Correction attendue
Une correction satisfaisante contient : contexte, commandes lancees, sorties importantes, interpretation, limite des tests et conclusion. Elle ne contient aucune action visant une cible non autorisee.
