<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 32_Fiches_Revision/commandes.md -->

# Commandes - 32 - Fiches de revision

## Regles d utilisation
- Lancez les commandes uniquement sur votre machine, votre lab, votre reseau personnel ou une cible explicitement autorisee.
- Notez la date, l interface, l adresse et le resultat.
- Une commande prouve un point precis; elle ne prouve pas toute la chaine reseau.

## 0. ipconfig

- **Plateforme** : Windows CMD
- **Syntaxe** : `ipconfig /all`
- **Explication** : ipconfig aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `ipconfig /all`
- **Sortie attendue** : Adresse IPv4, masque, passerelle par defaut, DNS et bail DHCP.
- **Erreurs frequentes** : Carte inactive, adresse APIPA 169.254.x.x, DNS absent.
- **Cas d utilisation** : Verifier rapidement la configuration IP Windows.

## 1. ip addr

- **Plateforme** : Linux
- **Syntaxe** : `ip addr show`
- **Explication** : ip addr aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `ip addr show eth0`
- **Sortie attendue** : Interfaces, adresses IPv4/IPv6, etat UP/DOWN.
- **Erreurs frequentes** : Interface differente de eth0, droits insuffisants pour modifier.
- **Cas d utilisation** : Lire l adressage IP local sous Linux.

## 2. ping

- **Plateforme** : Tous
- **Syntaxe** : `ping <cible>`
- **Explication** : ping aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `ping 192.168.1.1`
- **Sortie attendue** : Reponses ICMP avec temps en ms ou pertes.
- **Erreurs frequentes** : ICMP filtre, cible eteinte, mauvaise passerelle.
- **Cas d utilisation** : Tester la joignabilite de base.

## 3. traceroute/tracert

- **Plateforme** : Tous
- **Syntaxe** : `traceroute <cible> ou tracert <cible>`
- **Explication** : traceroute/tracert aide a observer un element concret du reseau ou du systeme.
- **Exemple** : `tracert 8.8.8.8`
- **Sortie attendue** : Sauts intermediaires jusqu a la cible.
- **Erreurs frequentes** : Etoiles si ICMP/UDP filtre, chemin asymetrique possible.
- **Cas d utilisation** : Localiser ou le chemin semble se bloquer.

## 4. nslookup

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


---

<!-- NETWORK_LEARN_SHARDSEC_ENRICHMENT: 32_Fiches_Revision/Commandes.md -->

## Enrichissement Network Learn Shardsec

# Fiche de revision - Commandes

## Idee centrale
Cette fiche synthetise les points indispensables de Commandes. Elle sert a reviser vite, pas a remplacer les modules complets.

## Concepts cles
- Definition precise du sujet.
- Role dans un flux reseau.
- Commandes ou observations permettant de le verifier.
- Erreurs frequentes et limites.
- Bonnes pratiques defensives.

## Mini-schema

~~~text
Source -> couche/concept -> verification -> interpretation -> documentation
~~~

## Commandes utiles
- `ipconfig /all` ou `ip addr show` pour l etat local.
- `ping` pour une joignabilite de base.
- `traceroute` ou `tracert` pour le chemin.
- `nslookup`, `dig` ou `Resolve-DnsName` pour DNS.
- `ss`, `netstat`, `Test-NetConnection` ou `curl -v` pour ports et services.

## Checklist rapide
- [ ] Je sais definir le sujet en une phrase.
- [ ] Je sais le placer dans OSI/TCP-IP.
- [ ] Je connais une commande de verification.
- [ ] Je connais une panne typique.
- [ ] Je sais documenter le resultat.

## Erreurs a eviter
- Memoriser sans exemple.
- Confondre symptome et cause.
- Tester une cible non autorisee.
- Modifier sans noter l etat initial.

## Mini quiz
1. Quelle preuve technique confirme le concept ?
2. Quelle commande utiliser en premier ?
3. Quelle limite faut-il mentionner ?

## Reponses courtes
1. Une sortie de commande, un calcul ou une capture locale autorisee.
2. La plus simple et la moins intrusive selon le contexte.
3. Ce que le test ne prouve pas encore.
