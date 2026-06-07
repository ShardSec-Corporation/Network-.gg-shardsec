<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 33_Examens_Blancs/correction_intermediaire.md -->

# Correction examen blanc intermediaire

## QCM
1. A - OSI structure le diagnostic par couches.
2. A - La passerelle par defaut sort du reseau local.
3. A - ARP resout IPv4 vers MAC en LAN.
4. A - /24 signifie 24 bits de prefixe reseau.
5. A - Test-NetConnection teste notamment un port TCP.
6. A - DHCP fournit IP, masque, passerelle, DNS selon configuration.
7. A - TLS chiffre la session utilisee par HTTPS.
8. A - Un firewall filtre selon des regles.
9. A - tshark est la version CLI de Wireshark.
10. A - Le moindre privilege limite les droits et flux.

## Vrai / Faux
1. Vrai - loopback local.
2. Faux - VLAN segmente, firewall filtre; les roles different.
3. Vrai - tester IP et nom separe les hypotheses.
4. Faux - il faut une autorisation explicite.
5. Vrai - sans retour, le client ne recoit pas de reponse.

## Calculs IP
1. 192.168.10.34/24 : masque 255.255.255.0, reseau 192.168.10.0, broadcast 192.168.10.255, hotes 192.168.10.1 a 192.168.10.254.
2. 10.0.0.0/24 en quatre sous-reseaux : emprunter 2 bits donne /26. Reseaux : 10.0.0.0/26, 10.0.0.64/26, 10.0.0.128/26, 10.0.0.192/26.
3. /27 : 32 adresses, 30 hotes utiles en IPv4 classique.

## Analyse de schema
1. Le routeur ou une interface L3 assure l inter-VLAN routing.
2. Tester DNS : nslookup/Resolve-DnsName/dig, verifier serveur DNS configure, cache DNS et enregistrement.
3. Documenter les flux VLAN10 vers VLAN20, port 443, justification, logs et responsable.

## Questions ouvertes
- Encapsulation : chaque couche ajoute son en-tete pour transporter les donnees vers la couche suivante.
- TCP vs UDP : TCP est connecte et fiable; UDP est simple, sans garantie native, utile quand l application gere la perte ou privilegie la rapidite.
- DHCP DORA : Discover, Offer, Request, Ack.
- Forward proxy : cote clients sortants; reverse proxy : devant serveurs entrants.
- Troubleshooting : symptome, source/destination, local, route, DNS/port, logs/capture, correction/documentation.

## Cas pratique
Diagnostic attendu : la connectivite IP et le port 443 fonctionnent, donc la cause probable est DNS ou resolution de nom. Commandes : `ipconfig /all` ou `Get-NetIPConfiguration`, `nslookup nom-interne`, `Resolve-DnsName nom-interne`, `Test-NetConnection IP -Port 443`, eventuellement vider le cache DNS si autorise. Correction : corriger l enregistrement DNS, le serveur DNS configure ou le suffixe de recherche; documenter et retester.

## Bareme detaille
- Donner la bonne reponse ne suffit pas si la justification contredit le concept.
- Les calculs IP doivent montrer reseau, taille de bloc et plage.
- Le cas pratique doit separer DNS, connectivite, port et filtrage.
- Toute proposition visant une cible non autorisee perd les points de methode et d ethique.
