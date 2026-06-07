<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 18_Sniffing_Analyse_Trafic/exercices.md -->

# Exercices - 18 - Capture et analyse de trafic defensive

Chaque exercice doit etre fait avant de lire la correction. Notez vos hypotheses, vos commandes et vos conclusions.

## F1 - Definir capture reseau

- **Niveau** : facile
- **Enonce** : Definir capture reseau.
- **Contexte** : Vous devez expliquer capture reseau a une personne debutante.
- **Objectif** : Produire une definition courte et un exemple.
- **Contraintes** : Pas de jargon non explique.
- **Resultat attendu** : Definition, exemple, erreur a eviter.
- **Indices progressifs** :
  1. Cherchez le role du concept.
  2. Ajoutez une analogie.
  3. Reliez-le a une commande ou un schema.

## F2 - Identifier paquets dans un schema

- **Niveau** : facile
- **Enonce** : Identifier paquets dans un schema.
- **Contexte** : Un schema contient client, serveur, passerelle et service.
- **Objectif** : Pointer ou intervient paquets.
- **Contraintes** : Utiliser uniquement le schema du module.
- **Resultat attendu** : Element identifie et justification.
- **Indices progressifs** :
  1. Suivez le flux de gauche a droite.
  2. Reperez l equipement ou la couche.
  3. Nommez l entree et la sortie.

## F3 - Associer vocabulaire et role

- **Niveau** : facile
- **Enonce** : Associer vocabulaire et role.
- **Contexte** : Vous recevez cinq termes du module.
- **Objectif** : Associer chaque terme a son role.
- **Contraintes** : Une phrase maximum par terme.
- **Resultat attendu** : Table terme -> role.
- **Indices progressifs** :
  1. Commencez par les termes les plus concrets.
  2. Utilisez les sections vocabulaire.
  3. Verifiez les confusions proches.

## F4 - Lire une sortie de commande

- **Niveau** : facile
- **Enonce** : Lire une sortie de commande.
- **Contexte** : On vous donne une sortie simplifiee de `tcpdump local`.
- **Objectif** : Trouver l information principale.
- **Contraintes** : Ne pas inventer ce qui n apparait pas.
- **Resultat attendu** : Information extraite et conclusion limitee.
- **Indices progressifs** :
  1. Cherchez adresse, port, interface ou etat.
  2. Ignorez les lignes non pertinentes.
  3. Dites ce qui reste inconnu.

## F5 - Choisir le premier test

- **Niveau** : facile
- **Enonce** : Choisir le premier test.
- **Contexte** : Un utilisateur signale une panne liee a Capture et analyse de trafic defensive.
- **Objectif** : Choisir le premier test raisonnable.
- **Contraintes** : Un seul test initial.
- **Resultat attendu** : Commande ou observation choisie avec raison.
- **Indices progressifs** :
  1. Commencez local.
  2. Evitez les changements.
  3. Choisissez un test reversible.

## M1 - Diagnostiquer un symptome simple

- **Niveau** : moyen
- **Enonce** : Diagnostiquer un symptome simple.
- **Contexte** : Le client ne communique plus avec le service attendu.
- **Objectif** : Proposer une sequence de trois tests.
- **Contraintes** : Tests locaux ou autorises uniquement.
- **Resultat attendu** : Sequence ordonnee avec interpretation possible.
- **Indices progressifs** :
  1. Configuration locale.
  2. Chemin reseau.
  3. Service ou protocole.

## M2 - Construire un mini tableau

- **Niveau** : moyen
- **Enonce** : Construire un mini tableau.
- **Contexte** : Vous documentez capture reseau, paquets et analyse defensive.
- **Objectif** : Creer un tableau concept, preuve, commande.
- **Contraintes** : Au moins trois lignes.
- **Resultat attendu** : Tableau exploitable.
- **Indices progressifs** :
  1. Une preuve doit etre observable.
  2. Une commande doit avoir une cible.
  3. Ajoutez une limite de l observation.

## M3 - Comparer deux solutions

- **Niveau** : moyen
- **Enonce** : Comparer deux solutions.
- **Contexte** : Deux configurations semblent possibles.
- **Objectif** : Comparer avantages, risques et verification.
- **Contraintes** : Rester dans le cadre defensif.
- **Resultat attendu** : Choix justifie.
- **Indices progressifs** :
  1. Listez les criteres.
  2. Ajoutez la reversibilite.
  3. Concluez avec le contexte.

## M4 - Corriger une erreur commune

- **Niveau** : moyen
- **Enonce** : Corriger une erreur commune.
- **Contexte** : Une personne confond capture reseau et paquets.
- **Objectif** : Expliquer la difference et donner un exemple.
- **Contraintes** : Ton pedagogique.
- **Resultat attendu** : Difference claire, exemple, test.
- **Indices progressifs** :
  1. Definissez chaque terme.
  2. Montrez ce qui change dans un flux.
  3. Donnez une commande de verification.

## M5 - Documenter un incident

- **Niveau** : moyen
- **Enonce** : Documenter un incident.
- **Contexte** : Une panne a ete resolue apres modification.
- **Objectif** : Rediger un compte rendu court.
- **Contraintes** : Inclure symptome, cause, preuve, correction.
- **Resultat attendu** : Compte rendu lisible en 8 a 12 lignes.
- **Indices progressifs** :
  1. Commencez par l impact.
  2. Ajoutez l horodatage.
  3. Finissez par prevention.

## D1 - Concevoir un lab Capture et analyse de trafic defensive

- **Niveau** : difficile
- **Enonce** : Concevoir un lab Capture et analyse de trafic defensive.
- **Contexte** : Vous devez pratiquer sans risque.
- **Objectif** : Decrire un lab local complet.
- **Contraintes** : Aucune cible publique, aucun scan externe.
- **Resultat attendu** : Schema, etapes, tests, nettoyage.
- **Indices progressifs** :
  1. Utilisez loopback, VM ou conteneurs.
  2. Prevoyez une verification.
  3. Prevoyez un retour arriere.

## D2 - Depannage couche par couche

- **Niveau** : difficile
- **Enonce** : Depannage couche par couche.
- **Contexte** : Une panne implique plusieurs hypotheses.
- **Objectif** : Appliquer une methode OSI/TCP-IP.
- **Contraintes** : Ne modifier qu un element a la fois.
- **Resultat attendu** : Diagnostic ordonne avec conclusion.
- **Indices progressifs** :
  1. Physique/logique local.
  2. Adressage/routage.
  3. Transport/application.

## D3 - Analyse de coherence

- **Niveau** : difficile
- **Enonce** : Analyse de coherence.
- **Contexte** : Un document contient une incoherence autour de limites legales.
- **Objectif** : Trouver l incoherence et proposer une correction.
- **Contraintes** : Justifier techniquement.
- **Resultat attendu** : Correction et justification.
- **Indices progressifs** :
  1. Relisez les definitions.
  2. Cherchez conflit entre schema et texte.
  3. Proposez une validation.

## D4 - Plan de durcissement defensif

- **Niveau** : difficile
- **Enonce** : Plan de durcissement defensif.
- **Contexte** : Vous administrez un petit reseau.
- **Objectif** : Proposer cinq mesures defensives liees au module.
- **Contraintes** : Pas de procedure offensive.
- **Resultat attendu** : Mesures, raison, verification.
- **Indices progressifs** :
  1. Moindre privilege.
  2. Journalisation.
  3. Documentation.

## D5 - Post-mortem technique

- **Niveau** : difficile
- **Enonce** : Post-mortem technique.
- **Contexte** : Un changement a cause une interruption.
- **Objectif** : Ecrire une analyse sans blame.
- **Contraintes** : Inclure cause racine et prevention.
- **Resultat attendu** : Post-mortem structure.
- **Indices progressifs** :
  1. Chronologie.
  2. Detection.
  3. Actions correctives.

## B1 - Challenge synthese

- **Niveau** : bonus
- **Enonce** : Challenge synthese.
- **Contexte** : Creer une fiche recto-verso du module.
- **Objectif** : Condenser l essentiel sans perdre la precision.
- **Contraintes** : Une page maximum.
- **Resultat attendu** : Fiche claire avec commandes et pieges.
- **Indices progressifs** :
  1. Selectionnez 10 notions.
  2. Ajoutez 5 commandes.
  3. Ajoutez 5 erreurs frequentes.

## B2 - Challenge enseignement

- **Niveau** : bonus
- **Enonce** : Challenge enseignement.
- **Contexte** : Expliquer Capture et analyse de trafic defensive a un autre debutant.
- **Objectif** : Construire une mini lecon de 10 minutes.
- **Contraintes** : Inclure un schema ASCII.
- **Resultat attendu** : Plan de lecon, schema, question finale.
- **Indices progressifs** :
  1. Commencez par une analogie.
  2. Ajoutez un exemple reel.
  3. Terminez par un quiz oral.
