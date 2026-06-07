<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 22_Network_Troubleshooting/erreurs_frequentes.md -->

# Erreurs frequentes - 22 - Troubleshooting reseau

## Erreurs de comprehension
- Apprendre les mots sans savoir les placer dans un flux.
- Confondre methode OSI et diagnostic couche par couche.
- Penser qu une couche ou un outil explique toute la panne.
- Oublier que le retour du trafic est aussi important que l aller.

## Erreurs de configuration
- Changer plusieurs parametres en meme temps.
- Oublier la passerelle, le DNS, le masque, le port ou la politique firewall selon le contexte.
- Laisser une configuration de lab exposee apres l exercice.
- Ne pas sauvegarder l etat initial.

## Erreurs de commandes
- Lancer une commande sur la mauvaise interface.
- Tester un nom DNS quand on voulait tester une IP.
- Lire seulement la derniere ligne et ignorer les avertissements.
- Utiliser une option trouvee en ligne sans verifier l aide locale.

## Mauvais reflexes
- Conclure trop vite.
- Scanner ou capturer hors d un perimetre autorise.
- Effacer les logs avant de comprendre.
- Ne pas noter la correction appliquee.

## Comment diagnostiquer
1. Decrire le symptome avec source, destination, protocole et heure.
2. Verifier l etat local.
3. Tester la resolution ou l adressage si pertinent.
4. Tester le chemin et le port.
5. Lire les journaux disponibles.
6. Modifier un seul element.
7. Retester et documenter.

## Comment corriger
- Corriger la cause prouvee, pas l hypothese la plus bruyante.
- Prevoir un retour arriere.
- Valider par au moins un test fonctionnel et une observation technique.
- Mettre a jour la documentation du lab ou du reseau.
