<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 14_WiFi_Bases_Securite/commandes.md -->

# Commandes - 14 - WiFi, bases et securite

## Regles d utilisation
- Lancez les commandes uniquement sur votre machine, votre lab, votre reseau personnel ou une cible explicitement autorisee.
- Notez la date, l interface, l adresse et le resultat.
- Une commande prouve un point precis; elle ne prouve pas toute la chaine reseau.

## 0. netsh wlan show interfaces

- **Plateforme** : Windows CMD
- **Syntaxe** : `netsh wlan show interfaces`
- **Explication** : netsh wlan show interfaces aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `netsh wlan show interfaces`
- **Sortie attendue** : SSID, signal, canal, radio type.
- **Erreurs frequentes** : Carte WiFi desactivee.
- **Cas d utilisation** : Diagnostiquer son WiFi local.

## 1. nmcli wifi

- **Plateforme** : Linux
- **Syntaxe** : `nmcli device wifi list`
- **Explication** : nmcli wifi aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `nmcli device wifi list`
- **Sortie attendue** : SSID visibles, canal, securite, signal.
- **Erreurs frequentes** : Interface geree par un autre outil.
- **Cas d utilisation** : Comparer canaux et signal.

## 2. iw dev

- **Plateforme** : Linux
- **Syntaxe** : `iw dev`
- **Explication** : iw dev aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `iw dev`
- **Sortie attendue** : Interfaces WiFi et etat.
- **Erreurs frequentes** : iw non installe.
- **Cas d utilisation** : Identifier l interface sans fil.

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
