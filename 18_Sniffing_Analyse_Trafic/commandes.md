<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 18_Sniffing_Analyse_Trafic/commandes.md -->

# Commandes - 18 - Capture et analyse de trafic defensive

## Regles d utilisation
- Lancez les commandes uniquement sur votre machine, votre lab, votre reseau personnel ou une cible explicitement autorisee.
- Notez la date, l interface, l adresse et le resultat.
- Une commande prouve un point precis; elle ne prouve pas toute la chaine reseau.

## 0. tcpdump local

- **Plateforme** : Linux
- **Syntaxe** : `sudo tcpdump -i lo -n`
- **Explication** : tcpdump local aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `sudo tcpdump -i lo -n port 8080`
- **Sortie attendue** : Paquets locaux autorises.
- **Erreurs frequentes** : Capture sur mauvaise interface.
- **Cas d utilisation** : Observer un service local sans toucher a des tiers.

## 1. tshark lecture

- **Plateforme** : Tous
- **Syntaxe** : `tshark -r <capture.pcapng>`
- **Explication** : tshark lecture aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `tshark -r lab_dns.pcapng`
- **Sortie attendue** : Resume paquet par paquet.
- **Erreurs frequentes** : Fichier absent, droits.
- **Cas d utilisation** : Lire une capture hors ligne.

## 2. nmap decouverte locale

- **Plateforme** : Lab local autorise
- **Syntaxe** : `nmap -sn <reseau-lab>`
- **Explication** : nmap decouverte locale aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `nmap -sn 192.168.56.0/24`
- **Sortie attendue** : Hotes repondant dans le lab.
- **Erreurs frequentes** : Scanner un reseau non autorise est interdit.
- **Cas d utilisation** : Inventaire defensif en lab ou reseau personnel autorise uniquement.

## 3. ipconfig

- **Plateforme** : Windows CMD
- **Syntaxe** : `ipconfig /all`
- **Explication** : ipconfig aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `ipconfig /all`
- **Sortie attendue** : Adresse IPv4, masque, passerelle par defaut, DNS et bail DHCP.
- **Erreurs frequentes** : Carte inactive, adresse APIPA 169.254.x.x, DNS absent.
- **Cas d utilisation** : Verifier rapidement la configuration IP Windows.

## 4. ip addr

- **Plateforme** : Linux
- **Syntaxe** : `ip addr show`
- **Explication** : ip addr aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `ip addr show eth0`
- **Sortie attendue** : Interfaces, adresses IPv4/IPv6, etat UP/DOWN.
- **Erreurs frequentes** : Interface differente de eth0, droits insuffisants pour modifier.
- **Cas d utilisation** : Lire l adressage IP local sous Linux.

## 5. ping

- **Plateforme** : Tous
- **Syntaxe** : `ping <cible>`
- **Explication** : ping aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `ping 192.168.1.1`
- **Sortie attendue** : Reponses ICMP avec temps en ms ou pertes.
- **Erreurs frequentes** : ICMP filtre, cible eteinte, mauvaise passerelle.
- **Cas d utilisation** : Tester la joignabilite de base.

## 6. traceroute/tracert

- **Plateforme** : Tous
- **Syntaxe** : `traceroute <cible> ou tracert <cible>`
- **Explication** : traceroute/tracert aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `tracert 8.8.8.8`
- **Sortie attendue** : Sauts intermediaires jusqu a la cible.
- **Erreurs frequentes** : Etoiles si ICMP/UDP filtre, chemin asymetrique possible.
- **Cas d utilisation** : Localiser ou le chemin semble se bloquer.

## 7. nslookup

- **Plateforme** : Tous
- **Syntaxe** : `nslookup <nom>`
- **Explication** : nslookup aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `nslookup example.com`
- **Sortie attendue** : Serveur DNS interroge et adresses retournees.
- **Erreurs frequentes** : NXDOMAIN, timeout, mauvais serveur DNS.
- **Cas d utilisation** : Verifier une resolution DNS simple.

## Methode de lecture d une sortie
1. Reperer la cible testee.
2. Verifier l interface ou le contexte.
3. Lire les erreurs avant les lignes de succes.
4. Comparer avec le schema du module.
5. Conserver une sortie utile dans vos notes.
