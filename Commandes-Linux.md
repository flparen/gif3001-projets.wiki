# Utilisation des commandes [ifconfig](https://linux.die.net/man/8/ifconfig) et [_ip addr_](https://linux.die.net/man/8/ip)

## Visualiser la configuration des interfaces

#### ifconfig
```
$ifconfig -a 
```
- Pour déterminer si un câble est physiquement branché à l'interface, utiliser la commande [ethtool <interface>](https://linux.die.net/man/8/ethtool). 

#### ip addr
```
$ip addr show
```
- Pour déterminer si un câble est physiquement branché à l'interface, le flag LOWER_UP doit être présent. 


## Exemple: Assigner une adresse IPv4 sur l'interface eth0

#### ifconfig
```
$ifconfig eth0 inet 192.168.1.1/24 up
```


#### ip addr
```
$ip link set up dev eth0 
$ip addr add 192.168.1.1/24 dev eth0
```

## Vérifier l'état d'une interface Ethernet 

#### ethtool
Permet de vérifier la vitesse du lien, et si un signal est détecté sur le lien (Link detected). Utile pour savoir si on a branché le fil au bon endroit! 
```
$ethtool eth0 
Settings for eth0 :
        Supported ports: [ TP ]
        Supported link modes:   10baseT/Half 10baseT/Full
                                100baseT/Half 100baseT/Full
                                1000baseT/Full
        Supported pause frame use: No
        Supports auto-negotiation: Yes
        Advertised link modes:  1000baseT/Full
        Advertised pause frame use: No
        Advertised auto-negotiation: Yes
        Speed: 1000Mb/s
        Duplex: Full
        Port: Twisted Pair
        PHYAD: 0
        Transceiver: internal
        Auto-negotiation: on
        MDI-X: Unknown
        Supports Wake-on: pg
        Wake-on: d
        Current message level: 0x00000000 (0)

        Link detected: yes
```

# Utilisation des commandes [route](https://linux.die.net/man/8/route)/[netstat](https://linux.die.net/man/8/netstat) et [ip route](https://linux.die.net/man/8/ip)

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