Comme nous n'avons pas racontré de problème majeur lors de la réalisation des TP, après en avoir discuté avec notre professeure, nous avons décidé de nous baser sur un troubleshooting de l'année dernière. [SITUATION](https://moodle.ephec.be/pluginfile.php/432743/mod_folder/content/0/Labo-Admin-I-2021-troubleshooting-dns-1.gns3project?forcedownload=1)

Dans cette situation, le poste “Client-1” se plaint de ne plus pouvoir aller sur internet depuis la mise à jour du réseau.

# Etape du troubleshooting : 

* On a d’abord essayé de ping google.com. L’output était : “Temporary failure in name resolution”. Suite à cela nous en avons déduit que l’erreur venait du résolveur car celui-ci n’arrivait pas à trouver l’adresse ip liée à “google.com”
* Ensuite nous avons regardé si le client possédait une adresse ip (ifconfig). L’output nous disait que le Client-1 possédait une adresse ip. 
* Nous avons alors essayé de voir si le ping partait au moins de notre poste “client-1” (traceroute google.com). Et l’output nous mentionnait : “Command not found”.
* Alors, nous avons décidé d’essayer de trouver l’ip de google via son nom de domaine (dig google.com || nslookup google.com) : “Time out”. Donc notre poste ne pouvait bel et bien pas aller sur internet.
* On lance une capture wireshark entre le client-1 et le switch.
* Depuis le poste client, on renouvelle le bail dhcp (dhclient -r; dhclient).
![screen](https://github.com/Zwarmex/admin-II/assets/101929037/7281a732-074b-4eb6-a6b8-4c49f1d3d21c)

Sur la capture wireshark, on peut observer que sur la trace du ACK (DORA), on ne retrouve pas “l’option(6) : DOMAIN NAME SERVER”, ce qui signifie que le client ne peut pas communiqué avec le résolveur dns, et il ne peut donc pas accéder à internet.

# Proposition de solution : 
- Ajout de la ligne “option domain-name-servers 192.168.0.1” dans le dhcp.

Donc la solution reste la même il faut donc rajouter “option domain-name-servers 192.168.0.1” dans le fichier de configuration (/etc/dhcp/dhcpd.conf) afin d’annoncer le résolveur aux postes clients vio le dhcp.
![image](https://github.com/Zwarmex/admin-II/assets/92597536/bdae5fc0-7e73-4f2f-a23e-7cd3a74bf8e4)
