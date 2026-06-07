<!-- NETWORK_LEARN_SHARDSEC_GENERATED: LABS_LOCAUX.md -->

# Labs locaux et cadre de securite

## Regles absolues
- Uniquement votre machine, loopback, votre reseau personnel, vos VM, vos conteneurs ou un environnement explicitement autorise.
- Aucun scan externe.
- Aucune cible publique.
- Aucune intrusion, persistance, furtivite, vol d identifiants ou contournement.
- Les captures reseau doivent concerner votre trafic ou un lab controle.

## Labs faisables sans danger
- **Lab 01 - decouvrir son reseau local** : identifier IP, passerelle, DNS et routes de son poste
- **Lab 02 - diagnostiquer une panne DNS** : separer panne DNS et panne de connectivite
- **Lab 03 - calculer et tester des sous-reseaux** : calculer reseau, broadcast et plage utile
- **Lab 04 - capturer un ping avec Wireshark** : observer ICMP echo request/reply en local
- **Lab 05 - analyser une resolution DNS** : observer requete et reponse DNS
- **Lab 06 - creer un mini reseau Docker** : faire communiquer deux conteneurs sur un reseau dedie
- **Lab 07 - configurer un firewall local** : autoriser puis retirer une regle de lab
- **Lab 08 - simuler client serveur avec netcat en local** : observer une connexion TCP locale
- **Lab 09 - analyser HTTP local** : lancer un service HTTP local et inspecter headers/reponse
- **Lab 10 - documenter une architecture reseau** : produire schema, plan IP et matrice de flux

## Environnements recommandes
- Loopback : 127.0.0.1 et ::1.
- Deux terminaux locaux avec netcat.
- Docker pour isoler des services simples.
- Machines virtuelles sur reseau host-only.
- Wireshark/tcpdump pour captures locales.

## Nettoyage systematique
- Arreter les conteneurs.
- Supprimer les regles firewall temporaires.
- Fermer les serveurs de test.
- Archiver seulement les captures pedagogiques.
