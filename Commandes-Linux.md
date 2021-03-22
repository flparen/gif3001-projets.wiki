# Configuration IP d'une interface réseau: [ifconfig](https://linux.die.net/man/8/ifconfig) et [_ip addr_](https://linux.die.net/man/8/ip)

## Visualiser la configuration des interfaces

#### ifconfig
```sh
$ ifconfig -a 
```
- Pour déterminer si un câble est physiquement branché à l'interface, utiliser la commande [ethtool <interface>](https://linux.die.net/man/8/ethtool). 

#### ip addr
```
$ ip addr show
```
- Pour déterminer si un câble est physiquement branché à l'interface, le flag LOWER_UP doit être présent. 


## Exemple: Assigner une adresse IPv4 (ex: 192.168.1.1) sur l'interface eth0

#### ifconfig
```
$ ifconfig eth0 inet 192.168.1.1/24 up
```


#### ip addr
```
$ ip link set up dev eth0 
$ ip addr add 192.168.1.1/24 dev eth0
```


# Configuration de la table de routage: [route](https://linux.die.net/man/8/route)/[netstat](https://linux.die.net/man/8/netstat) et [ip route](https://linux.die.net/man/8/ip)

## Visualiser la table de routage IPv4 et IPv6
#### netstat
```
$ netstat -nr 
$ netstat -6nr 
```

#### ip route
```
$ ip route
$ ip -6 route
```

## Ajouter une route statique IPv4 et IPv6
#### route
```
$ route add -net <ip_network_CIDR> gw <ip_gateway> 
$ route -A inet6 add <ipv6_network_CIDR> gw <ipv6_gateway> 
```

#### ip route
```
$ ip route add <ip_network_CIDR> via <ip_gateway>
$ ip -6 route add <ipv6_network_CIDR> via <ipv6_gateway>
```
#### route par défaut

Si le mot _default_ est utilisé pour <ip_network_CIDR>, une route par défaut est alors créée vers le routeur indiqué dans <ip_gateway>. Peut être utilisé pour IPv4 et IPv6.