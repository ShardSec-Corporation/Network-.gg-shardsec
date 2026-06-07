<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 30_Labs_Pratiques/Lab_06_creer_mini_reseau_Docker.md -->

# Lab 06 - creer un mini reseau Docker

## Objectif
faire communiquer deux conteneurs sur un reseau dedie. Le lab reste strictement local, personnel ou explicitement autorise.

## Niveau
intermediaire

## Duree
75 min

## Prerequis
- Terminal Windows ou Linux.
- Notions de base IP, DNS et ports selon le lab.
- Autorisation sur tous les systemes testes.

## Schema ASCII

~~~text
[Votre poste]
   |
   +-- loopback / VM / conteneur / reseau personnel autorise
   |
[Notes de lab : commandes, sorties, interpretation]
~~~

## Etapes
1. Creer une section de notes avec date et objectif.
2. Verifier que la cible est locale ou autorisee.
3. Executer les commandes dans l ordre.
4. Noter les sorties utiles.
5. Expliquer ce que chaque sortie prouve.
6. Comparer le resultat attendu et le resultat observe.

## Commandes
- `docker network create shardsec_lab`
- `docker run --rm --network shardsec_lab --name web -d nginx`
- `docker run --rm --network shardsec_lab alpine wget -qO- http://web`

## Verifications
- Les commandes ne visent aucune cible publique non necessaire.
- Le resultat montre au moins une preuve technique.
- Vous pouvez expliquer une limite de chaque commande.

## Questions
1. Quelle information principale avez-vous observee ?
2. Quelle couche OSI/TCP-IP est la plus concernee ?
3. Quelle erreur de diagnostic ce lab evite-t-il ?
4. Quelle preuve ajouteriez-vous dans une documentation ?

## Correction
Une correction complete contient : objectif, perimetre autorise, commandes lancees, sorties significatives, interpretation et conclusion. Si un resultat differe, expliquez la difference au lieu de masquer l ecart.

## Nettoyage
- Arreter les services de test.
- Supprimer les conteneurs ou reseaux temporaires si le lab en a cree.
- Retirer les regles firewall temporaires.
- Conserver uniquement les notes utiles.
