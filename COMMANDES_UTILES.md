<!-- NETWORK_LEARN_SHARDSEC_GENERATED: COMMANDES_UTILES.md -->

# Commandes utiles

Toutes les commandes doivent etre utilisees sur votre machine, votre lab, votre reseau personnel ou un environnement explicitement autorise. Pour chaque test, notez la cible, l heure, le resultat et la limite de l observation.

## Windows CMD
### `ipconfig /all`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `ipconfig /all`
- **Exemple** : `ipconfig /all`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `ping 192.168.1.1`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `ping 192.168.1.1`
- **Exemple** : `ping 192.168.1.1`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `tracert example.com`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `tracert example.com`
- **Exemple** : `tracert example.com`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `nslookup example.com`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `nslookup example.com`
- **Exemple** : `nslookup example.com`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `route print`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `route print`
- **Exemple** : `route print`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `arp -a`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `arp -a`
- **Exemple** : `arp -a`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `netstat -ano`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `netstat -ano`
- **Exemple** : `netstat -ano`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

## Windows PowerShell
### `Get-NetIPConfiguration`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `Get-NetIPConfiguration`
- **Exemple** : `Get-NetIPConfiguration`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `Test-NetConnection example.com -Port 443`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `Test-NetConnection example.com -Port 443`
- **Exemple** : `Test-NetConnection example.com -Port 443`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `Resolve-DnsName example.com`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `Resolve-DnsName example.com`
- **Exemple** : `Resolve-DnsName example.com`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `Get-NetRoute`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `Get-NetRoute`
- **Exemple** : `Get-NetRoute`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `Get-NetAdapter`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `Get-NetAdapter`
- **Exemple** : `Get-NetAdapter`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `Get-NetFirewallRule -Enabled True`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `Get-NetFirewallRule -Enabled True`
- **Exemple** : `Get-NetFirewallRule -Enabled True`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `New-NetFirewallRule -DisplayName LabHTTP -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8080`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `New-NetFirewallRule -DisplayName LabHTTP -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8080`
- **Exemple** : `New-NetFirewallRule -DisplayName LabHTTP -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8080`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

## Linux
### `ip addr show`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `ip addr show`
- **Exemple** : `ip addr show`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `ip route show`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `ip route show`
- **Exemple** : `ip route show`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `ping -c 4 192.168.1.1`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `ping -c 4 192.168.1.1`
- **Exemple** : `ping -c 4 192.168.1.1`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `traceroute example.com`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `traceroute example.com`
- **Exemple** : `traceroute example.com`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `ss -tulpen`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `ss -tulpen`
- **Exemple** : `ss -tulpen`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `resolvectl status`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `resolvectl status`
- **Exemple** : `resolvectl status`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `journalctl --since "1 hour ago"`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `journalctl --since "1 hour ago"`
- **Exemple** : `journalctl --since "1 hour ago"`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

## DNS
### `nslookup example.com`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `nslookup example.com`
- **Exemple** : `nslookup example.com`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `dig example.com A`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `dig example.com A`
- **Exemple** : `dig example.com A`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `dig example.com MX`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `dig example.com MX`
- **Exemple** : `dig example.com MX`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `Resolve-DnsName example.com -Type AAAA`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `Resolve-DnsName example.com -Type AAAA`
- **Exemple** : `Resolve-DnsName example.com -Type AAAA`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `resolvectl query example.com`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `resolvectl query example.com`
- **Exemple** : `resolvectl query example.com`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

## HTTP
### `curl -I https://example.com`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `curl -I https://example.com`
- **Exemple** : `curl -I https://example.com`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `curl -v http://localhost:8080`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `curl -v http://localhost:8080`
- **Exemple** : `curl -v http://localhost:8080`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `wget --spider https://example.com`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `wget --spider https://example.com`
- **Exemple** : `wget --spider https://example.com`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `openssl s_client -connect example.com:443 -servername example.com`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `openssl s_client -connect example.com:443 -servername example.com`
- **Exemple** : `openssl s_client -connect example.com:443 -servername example.com`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

## Wireshark et tshark
### `tshark -D`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `tshark -D`
- **Exemple** : `tshark -D`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `tshark -r capture.pcapng`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `tshark -r capture.pcapng`
- **Exemple** : `tshark -r capture.pcapng`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `tshark -Y "dns" -r capture.pcapng`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `tshark -Y "dns" -r capture.pcapng`
- **Exemple** : `tshark -Y "dns" -r capture.pcapng`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `tcpdump -i lo -n`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `tcpdump -i lo -n`
- **Exemple** : `tcpdump -i lo -n`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `tcpdump -i lo -w lab.pcapng icmp`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `tcpdump -i lo -w lab.pcapng icmp`
- **Exemple** : `tcpdump -i lo -w lab.pcapng icmp`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

## Docker network
### `docker network ls`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `docker network ls`
- **Exemple** : `docker network ls`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `docker network inspect bridge`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `docker network inspect bridge`
- **Exemple** : `docker network inspect bridge`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `docker network create labnet`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `docker network create labnet`
- **Exemple** : `docker network create labnet`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `docker run --rm --network labnet alpine ip addr`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `docker run --rm --network labnet alpine ip addr`
- **Exemple** : `docker run --rm --network labnet alpine ip addr`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `docker run --rm -p 8080:80 nginx`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `docker run --rm -p 8080:80 nginx`
- **Exemple** : `docker run --rm -p 8080:80 nginx`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

## Firewall
### `sudo ufw status verbose`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `sudo ufw status verbose`
- **Exemple** : `sudo ufw status verbose`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `sudo ufw allow 8080/tcp`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `sudo ufw allow 8080/tcp`
- **Exemple** : `sudo ufw allow 8080/tcp`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `sudo iptables -L -n -v`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `sudo iptables -L -n -v`
- **Exemple** : `sudo iptables -L -n -v`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `sudo firewall-cmd --list-all`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `sudo firewall-cmd --list-all`
- **Exemple** : `sudo firewall-cmd --list-all`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `Get-NetFirewallProfile`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `Get-NetFirewallProfile`
- **Exemple** : `Get-NetFirewallProfile`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

## Troubleshooting
### `ping <passerelle>`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `ping <passerelle>`
- **Exemple** : `ping 192.168.1.1`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `traceroute <cible>`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `traceroute <cible>`
- **Exemple** : `traceroute example.com`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `mtr <cible>`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `mtr <cible>`
- **Exemple** : `mtr example.com`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `pathping <cible>`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `pathping <cible>`
- **Exemple** : `pathping example.com`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `curl -v <url>`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `curl -v <url>`
- **Exemple** : `curl -v http://localhost:8080`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.

### `nc -vz <hote> <port>`
- **Description** : commande utile pour observer ou tester un element reseau.
- **Syntaxe** : `nc -vz <hote> <port>`
- **Exemple** : `nc -vz 127.0.0.1 8080`
- **Quand l utiliser** : lors d un diagnostic, d une verification de configuration ou d un lab local.
- **Interpretation rapide** : cherchez succes/echec, adresse, port, interface, latence, route ou message d erreur.
