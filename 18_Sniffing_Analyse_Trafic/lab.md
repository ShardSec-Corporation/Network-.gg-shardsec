<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 18_Sniffing_Analyse_Trafic/lab.md -->

# Lab - 18 - Capture et analyse de trafic defensive

## Objectif du lab
Mettre en pratique Capture et analyse de trafic defensive dans un environnement local, personnel ou explicitement autorise. Le lab vise la comprehension et le diagnostic defensif.

## Environnement recommande
- Un poste Windows, Linux ou une VM locale.
- Un terminal.
- Optionnel : Docker, Wireshark ou une VM selon le module.
- Aucun systeme tiers, aucune cible publique, aucun contournement.

## Materiel ou logiciels necessaires
- Commandes de base du systeme.
- Outils du module : tcpdump local, tshark lecture, nmap decouverte locale, ipconfig.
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
3. Executer : `sudo tcpdump -i lo -n port 8080`.
4. Relever les informations importantes.
5. Executer : `tshark -r lab_dns.pcapng`.
6. Comparer les resultats avec le schema du module.
7. Provoquer uniquement une variation sans danger si possible, par exemple changer de cible locale ou relancer le service de lab.
8. Refaire le test et noter la difference.

## Commandes
- `sudo tcpdump -i lo -n port 8080` : Observer un service local sans toucher a des tiers.
- `tshark -r lab_dns.pcapng` : Lire une capture hors ligne.
- `nmap -sn 192.168.56.0/24` : Inventaire defensif en lab ou reseau personnel autorise uniquement.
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
