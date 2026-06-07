<!-- NETWORK_LEARN_SHARDSEC_GENERATED: GLOSSAIRE.md -->

# Glossaire reseau

Ce glossaire contient 179 termes. Relisez-le regulierement et ajoutez vos exemples personnels dans vos notes.

## IP
Protocole d adressage et de routage qui permet d identifier des hotes et de transporter des paquets entre reseaux.

## IPv4
Version d IP sur 32 bits, ecrite en decimal pointe, encore tres utilisee.

## IPv6
Version d IP sur 128 bits, ecrite en hexadecimal, concue pour un espace d adressage massif.

## MAC
Adresse de couche liaison associee a une interface reseau Ethernet ou WiFi.

## ARP
Protocole qui associe une adresse IPv4 a une adresse MAC dans un LAN.

## DNS
Systeme de noms qui traduit des noms lisibles en adresses et autres enregistrements.

## DHCP
Service qui attribue automatiquement une configuration IP a un client.

## NAT
Traduction d adresses reseau, souvent entre reseau prive et public.

## PAT
Traduction de ports permettant a plusieurs hotes prives de partager une adresse publique.

## TCP
Protocole de transport fiable, oriente connexion, avec retransmission et controle.

## UDP
Protocole de transport sans connexion, simple et rapide, sans garantie native.

## ICMP
Protocole de controle utilise notamment par ping et certaines erreurs reseau.

## VLAN
Reseau local virtuel qui segmente logiquement un switch.

## Trunk
Lien transportant plusieurs VLAN, souvent avec tags 802.1Q.

## Switch
Equipement de couche liaison qui commute des trames selon les adresses MAC.

## Router
Equipement de couche reseau qui achemine des paquets entre reseaux.

## Gateway
Passerelle utilisee pour joindre les reseaux hors du lien local.

## Firewall
Systeme de filtrage qui autorise ou bloque des flux selon des regles.

## VPN
Tunnel chiffre permettant de relier un client ou un site a un reseau autorise.

## Proxy
Intermediaire qui relaie des requetes pour des clients ou vers des serveurs.

## MTU
Taille maximale d une unite transmise sur un lien.

## TTL
Champ limiteant la duree de vie d un paquet IP en nombre de sauts.

## Port
Identifiant numerique d un service au niveau transport.

## Socket
Combinaison adresse IP, port et protocole pour une communication.

## Subnet
Sous-reseau defini par une adresse reseau et un masque.

## CIDR
Notation prefixe comme /24 qui indique la taille de la partie reseau.

## Broadcast
Communication envoyee a tous les hotes d un domaine local IPv4.

## Multicast
Communication envoyee a un groupe d abonnes.

## Unicast
Communication d une source vers une destination unique.

## Anycast
Adresse partagee par plusieurs noeuds, le routage choisissant souvent le plus proche.

## Loopback
Interface locale de test, par exemple 127.0.0.1 ou ::1.

## TLS
Protocole de securisation des communications applicatives par chiffrement et authentification.

## HTTP
Protocole applicatif de requete reponse utilise par le Web.

## HTTPS
HTTP transporte dans TLS.

## SSH
Protocole d acces distant chiffre et d administration securisee.

## SNMP
Protocole de supervision et collecte d informations d equipements.

## Syslog
Format et mecanisme courant de journalisation systeme et reseau.

## NetFlow
Technologie de collecte de metadonnees de flux reseau.

## LAN
Reseau local limite a une maison, un bureau ou un site.

## WAN
Reseau etendu reliant plusieurs sites ou operateurs.

## MAN
Reseau metropolitain couvrant une ville ou zone urbaine.

## PAN
Reseau personnel de proximite, par exemple Bluetooth.

## PDU
Unite de donnees d une couche, comme trame, paquet ou segment.

## Encapsulation
Ajout d en-tetes en descendant les couches reseau.

## Decapsulation
Lecture et retrait des en-tetes en remontant les couches.

## Segment
PDU souvent associee a TCP.

## Datagramme
PDU souvent associee a UDP ou IP selon le contexte.

## Trame
PDU de couche liaison, par exemple Ethernet.

## Paquet
PDU de couche reseau, par exemple IPv4 ou IPv6.

## Bande passante
Capacite theorique ou disponible d un lien.

## Debit
Quantite de donnees transmise par unite de temps.

## Latence
Temps de trajet ou de reponse d un flux.

## Jitter
Variation de latence entre paquets.

## Perte de paquets
Paquets envoyes mais non recus ou non confirmes.

## Half duplex
Communication non simultanee dans les deux sens.

## Full duplex
Communication simultanee dans les deux sens.

## Collision
Conflit de transmission historique sur support partage Ethernet.

## Domaine de collision
Zone ou des collisions peuvent se produire.

## Domaine de broadcast
Zone recevant les diffusions de couche liaison.

## 802.1Q
Standard de marquage VLAN dans une trame Ethernet.

## Native VLAN
VLAN non tague sur un trunk 802.1Q selon certaines configurations.

## Access port
Port de switch affecte a un seul VLAN cote terminal.

## Inter-VLAN routing
Routage permettant a deux VLAN de communiquer.

## Route statique
Route configuree manuellement.

## Route par defaut
Route utilisee quand aucune route plus specifique ne correspond.

## Next-hop
Prochain routeur vers une destination.

## Metrie
Valeur utilisee pour comparer des chemins.

## Distance administrative
Preference locale entre sources de routes.

## Convergence
Etat ou les routeurs partagent une vision stable des chemins.

## RIP
Protocole de routage dynamique simple base sur le nombre de sauts.

## OSPF
Protocole de routage interne a etat de liens.

## BGP
Protocole de routage entre systemes autonomes, central pour Internet.

## AS
Systeme autonome, ensemble de reseaux sous une meme politique de routage.

## Handshake TCP
Etablissement TCP en SYN, SYN-ACK, ACK.

## SYN
Flag TCP d ouverture de connexion.

## ACK
Flag TCP d acquittement.

## FIN
Flag TCP de fermeture ordonnee.

## RST
Flag TCP de reinitialisation.

## MSS
Taille maximale de segment TCP utile.

## Fragmentation
Decoupage de paquets trop grands pour un chemin.

## PMTUD
Decouverte de MTU du chemin.

## A record
Enregistrement DNS associant un nom a une adresse IPv4.

## AAAA record
Enregistrement DNS associant un nom a une adresse IPv6.

## CNAME
Alias DNS vers un autre nom.

## MX
Enregistrement DNS indiquant les serveurs mail.

## TXT
Enregistrement DNS texte utilise pour verification et politiques.

## NS
Enregistrement DNS indiquant les serveurs autoritaires d une zone.

## TTL DNS
Duree de cache d une reponse DNS.

## Resolver
Client ou serveur qui resout les noms DNS.

## DORA
Sequence DHCP Discover, Offer, Request, Ack.

## Bail DHCP
Duree d attribution d une configuration DHCP.

## Port forwarding
Redirection d un port vers un hote ou service interne.

## GET
Methode HTTP de lecture de ressource.

## POST
Methode HTTP d envoi de donnees ou creation d action.

## PUT
Methode HTTP de remplacement ou creation idempotente.

## PATCH
Methode HTTP de modification partielle.

## DELETE
Methode HTTP de suppression demandee.

## Header HTTP
Metadonnee d une requete ou reponse HTTP.

## Cookie
Donnee stockee cote client et renvoyee au serveur selon des regles.

## Session
Etat applicatif associe a un utilisateur ou client.

## Certificat
Document numerique liant une identite a une cle publique.

## CA
Autorite de certification qui signe des certificats.

## SNI
Extension TLS indiquant le nom de serveur demande.

## SSID
Nom visible ou configure d un reseau WiFi.

## WPA2
Standard de securite WiFi largement deploye.

## WPA3
Standard WiFi plus recent avec ameliorations de securite.

## Canal WiFi
Portion de frequence radio utilisee par un point d acces.

## 2.4 GHz
Bande WiFi avec longue portee mais souvent encombrement eleve.

## 5 GHz
Bande WiFi avec plus de canaux et souvent meilleur debit a courte portee.

## 6 GHz
Bande WiFi recente selon pays et materiel compatible.

## ACL
Liste de controle d acces filtrant des flux selon criteres.

## Stateful
Filtrage tenant compte de l etat des connexions.

## Stateless
Filtrage applique paquet par paquet sans etat de session.

## Deny by default
Politique qui refuse par defaut et autorise explicitement.

## WireGuard
VPN moderne simple base sur des pairs et cles publiques.

## OpenVPN
Solution VPN utilisant TLS et configurations client serveur.

## IPsec
Suite de protocoles pour proteger IP, souvent utilisee en VPN site a site.

## Forward proxy
Proxy utilise par les clients pour sortir vers des ressources.

## Reverse proxy
Proxy place devant des serveurs pour publier et proteger des applications.

## Load balancer
Equipement ou logiciel repartissant des requetes vers plusieurs backends.

## Health check
Test regulier de disponibilite d un backend.

## Round robin
Repartition cyclique entre serveurs.

## Sticky session
Association persistante d un client au meme backend.

## TLS termination
Fin du chiffrement TLS sur un proxy ou load balancer.

## PCAP
Format de fichier de capture reseau.

## Wireshark
Analyseur graphique de paquets.

## tcpdump
Outil de capture en ligne de commande.

## tshark
Version ligne de commande de Wireshark.

## Filtre de capture
Filtre applique avant ou pendant la capture.

## Filtre d affichage
Filtre applique dans l outil pour visualiser une capture.

## NetworkManager
Service Linux de gestion reseau courant sur postes.

## systemd-networkd
Service Linux de configuration reseau systemd.

## resolv.conf
Fichier historique de configuration DNS Linux.

## Netsh
Outil Windows historique de configuration reseau.

## PowerShell
Shell Windows moderne avec cmdlets reseau.

## Test-NetConnection
Cmdlet PowerShell testant connectivite et port TCP.

## Resolve-DnsName
Cmdlet PowerShell de resolution DNS.

## IDS
Systeme de detection d intrusion oriente alerte.

## IPS
Systeme de prevention pouvant bloquer certains flux.

## Durcissement
Reduction de surface d attaque par configuration defensive.

## Moindre privilege
Principe accordant uniquement les droits necessaires.

## Segmentation
Decoupage du reseau pour limiter les flux et impacts.

## DMZ
Zone reseau exposee et controlee entre interne et externe.

## Haute disponibilite
Conception limitant les interruptions de service.

## Redondance
Presence de composants alternatifs en cas de panne.

## Sysadmin
Role d administration systeme.

## NOC
Centre operationnel reseau.

## SOC
Centre operationnel securite.

## SLA
Engagement de niveau de service.

## SLO
Objectif mesurable de niveau de service.

## SLI
Indicateur mesurant un niveau de service.

## MIB
Base d informations SNMP.

## OID
Identifiant d objet SNMP.

## Prometheus
Outil de collecte de metriques populaire.

## Grafana
Outil de tableaux de bord et visualisation.

## VPC
Reseau virtuel prive dans un cloud.

## VNet
Reseau virtuel Azure.

## Security group
Filtrage cloud attache a ressources ou interfaces.

## Route table
Table de routes associee a un sous-reseau ou ressource.

## NAT gateway
Service cloud de sortie NAT pour sous-reseaux prives.

## Docker bridge
Reseau Docker par defaut isolant les conteneurs avec NAT.

## Docker host network
Mode Docker utilisant directement la pile reseau de l hote.

## Docker overlay
Reseau multi-hotes pour orchestrateurs ou clusters.

## CNI
Interface standard de plugins reseau Kubernetes.

## Pod
Unite d execution Kubernetes partageant un reseau entre conteneurs.

## Service Kubernetes
Abstraction stable exposant des Pods.

## ClusterIP
Service Kubernetes accessible dans le cluster.

## NodePort
Service Kubernetes exposant un port sur les noeuds.

## Ingress
Ressource HTTP/HTTPS d entree vers des services Kubernetes.

## NetworkPolicy
Regles Kubernetes limitant les flux entre Pods.

## SMTP
Protocole d envoi de courrier electronique.

## POP3
Protocole de recuperation simple de mails.

## IMAP
Protocole de consultation de mails cote serveur.

## FTP
Ancien protocole de transfert de fichiers non chiffre par defaut.

## SFTP
Transfert de fichiers via SSH.

## NTP
Protocole de synchronisation de temps.

## LDAP
Protocole d annuaire.

## SMB
Protocole de partage de fichiers et services Windows.

## MQTT
Protocole de messagerie leger souvent utilise en IoT.
