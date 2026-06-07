<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 06_Sous_Reseautage_Subnetting/exemples.md -->

# Exemples - 06 - Sous-reseautage et subnetting

## Exemples tres simples
### Exemple 1 : nommer le concept
Contexte : vous voyez le terme **subnetting** dans une documentation.
Interpretation : identifiez sa definition, sa couche ou son role, puis reliez-le a un exemple concret.
Resultat attendu : vous pouvez expliquer subnetting en une phrase claire.

### Exemple 2 : verifier avant de modifier
Contexte : une connexion ne fonctionne pas.
Action : lancez une commande d observation adaptee au module, par exemple `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`.
Interpretation : si la sortie ne montre pas l element attendu, corrigez d abord cette base avant de tester plus loin.

### Exemple 3 : distinguer nom et adresse
Contexte : un service est appele par un nom.
Action : testez la resolution du nom puis l acces a l adresse obtenue.
Resultat : vous separez une panne DNS d une panne de connectivite ou de service.

## Exemples realistes
### Cas 1 : poste utilisateur
Un poste a une configuration qui semble correcte, mais l application echoue. On verifie successivement : configuration locale, passerelle, resolution, port du service, journal. Le module aide surtout sur : subnetting, VLSM, decoupage reseau, plan d adressage, exercices progressifs.

### Cas 2 : changement planifie
Avant d appliquer une modification, on note l etat initial, le changement prevu, le test de validation et la procedure de retour arriere. Ce reflexe evite de transformer une correction simple en panne multiple.

### Cas 3 : documentation incomplete
Une phrase comme "ouvrir le reseau" est insuffisante. Une demande exploitable precise source, destination, protocole, port, justification, duree et responsable.

## Exemple avec erreur commune
Erreur : conclure que le serveur est en panne parce qu un ping echoue.
Pourquoi c est faux : ICMP peut etre filtre alors que TCP fonctionne.
Correction : tester le port applicatif avec une commande adaptee, puis consulter le journal du service si vous en avez l autorisation.

## Exemple corrige
1. Symptome : acces impossible a un service local.
2. Test 1 : verifier l adresse et la route.
3. Test 2 : verifier le port local avec `python -c "import ipaddress; [print(s) for s in ipaddress.ip_network('10.0.0.0/24').subnets(new_prefix=26)]"`.
4. Test 3 : verifier le filtrage.
5. Conclusion : ecrire la cause prouvee et la correction appliquee.

## Exemples avances
- Construire une matrice de flux : source, destination, protocole, port, justification, controle.
- Comparer deux captures ou deux sorties avant/apres changement pour isoler la difference utile.
- Rediger une fiche d exploitation qui permet a une autre personne de refaire le lab.

## Interpretation des resultats
- Un succes local ne garantit pas un succes distant.
- Une erreur de resolution ne se corrige pas avec une route.
- Un port ferme peut venir du service, du firewall ou du chemin.
- Une latence elevee doit etre mesuree plusieurs fois avant conclusion.
