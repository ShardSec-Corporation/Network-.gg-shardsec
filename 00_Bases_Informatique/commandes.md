<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 00_Bases_Informatique/commandes.md -->

# Commandes - 00 - Bases informatique

## Regles d utilisation
- Lancez les commandes uniquement sur votre machine, votre lab, votre reseau personnel ou une cible explicitement autorisee.
- Notez la date, l interface, l adresse et le resultat.
- Une commande prouve un point precis; elle ne prouve pas toute la chaine reseau.

## 0. Get-Location

- **Plateforme** : Windows PowerShell
- **Syntaxe** : `Get-Location`
- **Explication** : Get-Location aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `Get-Location`
- **Sortie attendue** : Chemin courant du terminal.
- **Erreurs frequentes** : Aucune erreur courante; attention au dossier actif.
- **Cas d utilisation** : Savoir ou l on travaille avant de lancer des commandes.

## 1. Get-ChildItem

- **Plateforme** : Windows PowerShell
- **Syntaxe** : `Get-ChildItem [-Force]`
- **Explication** : Get-ChildItem aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `Get-ChildItem -Force`
- **Sortie attendue** : Liste fichiers et dossiers, y compris caches avec -Force.
- **Erreurs frequentes** : Acces refuse sur certains dossiers systeme.
- **Cas d utilisation** : Explorer un dossier.

## 2. pwd et ls

- **Plateforme** : Linux/Bash
- **Syntaxe** : `pwd ; ls -la`
- **Explication** : pwd et ls aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `pwd puis ls -la`
- **Sortie attendue** : Chemin courant puis contenu detaille.
- **Erreurs frequentes** : Dossier inexistant, permissions.
- **Cas d utilisation** : Se reperer dans le terminal.

## 3. echo

- **Plateforme** : Tous
- **Syntaxe** : `echo <texte>`
- **Explication** : echo aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `echo Bonjour reseau`
- **Sortie attendue** : Affiche le texte fourni.
- **Erreurs frequentes** : Guillemets mal fermes.
- **Cas d utilisation** : Tester le terminal et rediriger du texte.

## 4. help/man

- **Plateforme** : Tous
- **Syntaxe** : `commande /? ou man commande`
- **Explication** : help/man aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `ping /? ; man ping`
- **Sortie attendue** : Aide integree de la commande.
- **Erreurs frequentes** : man non installe sur systemes minimaux.
- **Cas d utilisation** : Apprendre une option sans chercher au hasard.

## 5. ipconfig

- **Plateforme** : Windows CMD
- **Syntaxe** : `ipconfig /all`
- **Explication** : ipconfig aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `ipconfig /all`
- **Sortie attendue** : Adresse IPv4, masque, passerelle par defaut, DNS et bail DHCP.
- **Erreurs frequentes** : Carte inactive, adresse APIPA 169.254.x.x, DNS absent.
- **Cas d utilisation** : Verifier rapidement la configuration IP Windows.

## 6. ip addr

- **Plateforme** : Linux
- **Syntaxe** : `ip addr show`
- **Explication** : ip addr aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `ip addr show eth0`
- **Sortie attendue** : Interfaces, adresses IPv4/IPv6, etat UP/DOWN.
- **Erreurs frequentes** : Interface differente de eth0, droits insuffisants pour modifier.
- **Cas d utilisation** : Lire l adressage IP local sous Linux.

## 7. ping

- **Plateforme** : Tous
- **Syntaxe** : `ping <cible>`
- **Explication** : ping aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `ping 192.168.1.1`
- **Sortie attendue** : Reponses ICMP avec temps en ms ou pertes.
- **Erreurs frequentes** : ICMP filtre, cible eteinte, mauvaise passerelle.
- **Cas d utilisation** : Tester la joignabilite de base.

## Methode de lecture d une sortie
1. Reperer la cible testee.
2. Verifier l interface ou le contexte.
3. Lire les erreurs avant les lignes de succes.
4. Comparer avec le schema du module.
5. Conserver une sortie utile dans vos notes.
