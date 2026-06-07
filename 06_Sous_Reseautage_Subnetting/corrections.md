<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 06_Sous_Reseautage_Subnetting/corrections.md -->

# Corrections - 06 - Sous-reseautage et subnetting

Les corrections montrent une demarche possible. Si votre reponse est differente mais prouvee, comparez surtout le raisonnement et les limites.

## Correction F1 - Definir subnetting

### Raisonnement etapes par etapes
1. Reformuler le probleme : Vous devez expliquer subnetting a une personne debutante.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Definition, exemple, erreur a eviter. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction F2 - Identifier VLSM dans un schema

### Raisonnement etapes par etapes
1. Reformuler le probleme : Un schema contient client, serveur, passerelle et service.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Element identifie et justification. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction F3 - Associer vocabulaire et role

### Raisonnement etapes par etapes
1. Reformuler le probleme : Vous recevez cinq termes du module.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Table terme -> role. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction F4 - Lire une sortie de commande

### Raisonnement etapes par etapes
1. Reformuler le probleme : On vous donne une sortie simplifiee de `subnets ipaddress`.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Information extraite et conclusion limitee. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction F5 - Choisir le premier test

### Raisonnement etapes par etapes
1. Reformuler le probleme : Un utilisateur signale une panne liee a Sous-reseautage et subnetting.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Commande ou observation choisie avec raison. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction M1 - Diagnostiquer un symptome simple

### Raisonnement etapes par etapes
1. Reformuler le probleme : Le client ne communique plus avec le service attendu.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Sequence ordonnee avec interpretation possible. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction M2 - Construire un mini tableau

### Raisonnement etapes par etapes
1. Reformuler le probleme : Vous documentez subnetting, VLSM et decoupage reseau.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Tableau exploitable. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction M3 - Comparer deux solutions

### Raisonnement etapes par etapes
1. Reformuler le probleme : Deux configurations semblent possibles.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Choix justifie. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction M4 - Corriger une erreur commune

### Raisonnement etapes par etapes
1. Reformuler le probleme : Une personne confond subnetting et VLSM.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Difference claire, exemple, test. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction M5 - Documenter un incident

### Raisonnement etapes par etapes
1. Reformuler le probleme : Une panne a ete resolue apres modification.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Compte rendu lisible en 8 a 12 lignes. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction D1 - Concevoir un lab Sous-reseautage et subnetting

### Raisonnement etapes par etapes
1. Reformuler le probleme : Vous devez pratiquer sans risque.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Schema, etapes, tests, nettoyage. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction D2 - Depannage couche par couche

### Raisonnement etapes par etapes
1. Reformuler le probleme : Une panne implique plusieurs hypotheses.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Diagnostic ordonne avec conclusion. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction D3 - Analyse de coherence

### Raisonnement etapes par etapes
1. Reformuler le probleme : Un document contient une incoherence autour de plan d adressage.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Correction et justification. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction D4 - Plan de durcissement defensif

### Raisonnement etapes par etapes
1. Reformuler le probleme : Vous administrez un petit reseau.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Mesures, raison, verification. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction D5 - Post-mortem technique

### Raisonnement etapes par etapes
1. Reformuler le probleme : Un changement a cause une interruption.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Post-mortem structure. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction B1 - Challenge synthese

### Raisonnement etapes par etapes
1. Reformuler le probleme : Creer une fiche recto-verso du module.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Fiche claire avec commandes et pieges. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.

## Correction B2 - Challenge enseignement

### Raisonnement etapes par etapes
1. Reformuler le probleme : Expliquer Sous-reseautage et subnetting a un autre debutant.
2. Identifier le concept du module concerne : subnetting, VLSM, decoupage reseau.
3. Choisir une preuve observable : schema, sortie de commande, calcul ou journal.
4. Comparer l observation avec le fonctionnement attendu.
5. Conclure sans depasser ce que les preuves demontrent.

### Commandes ou calculs utiles
- Commande de depart possible : `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`
- Commande complementaire possible : `ip route get 10.0.0.50`
- Pour les modules d adressage, detaillez toujours reseau, masque, plage utile et broadcast quand cela s applique.

### Resultat attendu
Plan de lecon, schema, question finale. La reponse doit etre concise, mais elle doit citer au moins une preuve ou une verification.

### Erreurs possibles
- Confondre correlation et cause.
- Oublier le sens du flux retour.
- Ne pas preciser le contexte du test.
- Utiliser une cible non autorisee.

### Variante possible
Refaire l exercice avec une autre adresse, un autre port, une autre interface ou un autre service local pour verifier que la methode reste valable.
