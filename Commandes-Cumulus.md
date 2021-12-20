# Configuration du réseau IPv4

#### Configure l’adresse IPv4 10.22.5.1/30 sur l’interface swp1

```sh
net add interface swp1 ip address 10.22.5.1/30
```

#### Ajoute une route statique vers le réseau10.22.6.0/24. Cette route indique d’acheminer les datagrammes IP vers le routeur avec l’interface 10.22.5.2

```sh
net add routing route10.22.6.0/24 10.22.5.2
```

#### Pour appliquer les modifications
```sh
net commit
```

# Configuration du réseau IPv6
#### Configure l’adresse IPv6 sur l’interface swp1.

```sh
net add interface swp1 ipv6 address 2001:db8:1::1/64
```
#### Ajoute une route statique vers le réseau 2001:db8:9::/64. Commande similaire à IPv4.

```sh
net add routing route 2001:db8:9::/64 2001:db8:1::2
```
#### Indique le préfixe IPv6 qui sera utilisé  dans  l’annonce  de  préfixe du routeur. Utilisé pour permettre l’autoconfiguration des interfaces IPv6 clients.
```sh
net add interface swp1 ipv6 nd prefix 2001:db8:1::/64
```
#### Active l’annonce des préfixes IPv6 du routeur. Notez bien que cette commande enlève (del) la fonction suppress-ra.
```sh
net del interface swp1 ipv6 nd suppress-ra
```

# Configuration de OSPFv2 pour IPv4
#### Doit spécifier explicitement un identifiant 32-bits unique pour le processus OSPFv2. Vous pouvez utiliser 0.0.0.1 pour R1, et 0.0.0.2 pour R2.
```sh
net add ospf router-id 0.0.0.1
```
#### OSPFv2 est configuré avec l’aire 0 sur les interface du routeur Cumulus VX. Vous devez activer OSPFv2 sur les interfaces swp1 et swp2.
```sh
net add interface swp1 ospf area 0.0.0.0
```

# Configuration de OSPFv3 pour IPv6
#### Doit spécifier explicitement un identifiant 32-bits unique pour le processus OSPFv3. Vous pouvez utiliser 0.0.0.1 pour R1, et 0.0.0.2 pour R2.
```sh
net add ospf6 router-id 0.0.0.1
```
#### OSPFv3 est configuré avec l’aire 0 sur les interfaces du routeur Cumulus VX. Vous devez activer OSPFv3 sur les interfaces swp1 et swp2.
```sh
net add ospf6 interface swp1 area 0.0.0.0
```