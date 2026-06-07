<!-- NETWORK_LEARN_SHARDSEC_GENERATED: 33_Examens_Blancs/examen_intermediaire.md -->

# Examen blanc intermediaire

## Perimetre
modules 00 a 23. Duree conseillee : 2 heures. Notez vos calculs et justifications.

## Bareme
- QCM : 20 points.
- Vrai/Faux : 10 points.
- Calculs IP : 20 points.
- Analyse de schema : 15 points.
- Questions ouvertes : 20 points.
- Cas pratique : 15 points.

## QCM
1. Quel modele aide a diagnostiquer couche par couche ? A OSI B JPEG C RAID D HTML
2. Que designe une passerelle par defaut ? A sortie vers autres reseaux B nom DNS C cable D navigateur
3. Quel protocole associe IPv4 et MAC en LAN ? A ARP B DNS C SMTP D TLS
4. Que represente /24 ? A 24 bits reseau B 24 hotes C port 24 D VLAN 24 obligatoire
5. Quel outil teste un port TCP sous PowerShell ? A Test-NetConnection B Format-Table C Get-Date D cd
6. Quel protocole fournit une configuration IP automatique ? A DHCP B HTTP C IMAP D NTP
7. Quel protocole chiffre HTTP ? A TLS B ARP C RIP D ICMP
8. Que fait un firewall ? A filtre des flux B augmente toujours le debit C remplace DNS D supprime IP
9. Quel outil lit une capture en CLI ? A tshark B notepad C calc D explorer
10. Quel principe securite limite les droits ? A moindre privilege B tout autoriser C NAT obligatoire D broadcast global

## Vrai / Faux
1. Une adresse 127.0.0.1 teste la machine locale.
2. Un VLAN remplace toujours un firewall.
3. DNS peut echouer alors que l IP fonctionne.
4. Scanner une cible publique sans autorisation est acceptable si c est pour apprendre.
5. Une route retour est necessaire pour une communication complete.

## Calculs d IP
1. Pour 192.168.10.34/24, donnez reseau, broadcast, premiere et derniere adresse utile.
2. Decoupez 10.0.0.0/24 en quatre sous-reseaux egaux.
3. Combien d hotes utiles dans un /27 IPv4 classique ?

## Analyse de schema

~~~text
PC1 VLAN10 -- Switch -- Routeur -- Serveur VLAN20
DNS local ----/
~~~

Questions :
1. Quel equipement permet la communication entre VLAN10 et VLAN20 ?
2. Quels tests lancer si PC1 joint l IP du serveur mais pas son nom ?
3. Quelle regle defensive documenteriez-vous ?

## Questions ouvertes
1. Expliquez l encapsulation.
2. Comparez TCP et UDP.
3. Decrivez DHCP DORA.
4. Expliquez la difference entre proxy forward et reverse proxy.
5. Donnez une methode de troubleshooting en 7 etapes.

## Cas pratique
Un utilisateur peut joindre la passerelle mais pas un site interne par son nom. L IP du site repond sur le port 443. Proposez un diagnostic, les commandes, la cause probable et une correction defensive.
