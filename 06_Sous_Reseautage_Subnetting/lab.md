<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 06_Sous_Reseautage_Subnetting/lab.md -->

# Lab - 06 - Sous-reseautage et subnetting

## Objectif du lab
Mettre en pratique Sous-reseautage et subnetting dans un environnement local, personnel ou explicitement autorise. Le lab vise la comprehension et le diagnostic defensif.

## Environnement recommande
- Un poste Windows, Linux ou une VM locale.
- Un terminal.
- Optionnel : Docker, Wireshark ou une VM selon le module.
- Aucun systeme tiers, aucune cible publique, aucun contournement.

## Materiel ou logiciels necessaires
- Commandes de base du systeme.
- Outils du module : subnets ipaddress, ip route get, ipconfig, ip addr.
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
3. Executer : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`.
4. Relever les informations importantes.
5. Executer : `ip route get 10.0.0.50`.
6. Comparer les resultats avec le schema du module.
7. Provoquer uniquement une variation sans danger si possible, par exemple changer de cible locale ou relancer le service de lab.
8. Refaire le test et noter la difference.

## Commandes
- `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"` : Verifier un decoupage VLSM.
- `ip route get 10.0.0.50` : Verifier qu une adresse tombe dans le bon reseau.
- `ipconfig /all` : Verifier rapidement la configuration IP Windows.
- `ip addr show eth0` : Lire l adressage IP local sous Linux.
- `ping 192.168.1.1` : Tester la joignabilite de base.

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
