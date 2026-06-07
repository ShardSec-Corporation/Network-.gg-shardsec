<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 32_Fiches_Revision/Securite_Defensive.md -->

# Fiche de revision - Securite Defensive

## Idee centrale
Cette fiche synthetise les points indispensables de Securite Defensive. Elle sert a reviser vite, pas a remplacer les modules complets.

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
