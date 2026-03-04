https://www.notion.so/Note-pour-mimi-26243952eaa48016b6c5ea8ce2dc1813\?showMoveTo\=true\&saveParent\=true

### Host 1

```
ip link set eth0 down
ip link set eth0 name eth1
ip link set eth1 up
ip addr add 30.1.1.1/24 dev eth1
ip route add default via 30.1.1.3
```

### Host 2

```
ip link set eth0 down
ip link set eth0 name eth1
ip link set eth1 up
ip addr add 30.1.1.2/24 dev eth1
ip route add default via 30.1.1.4
```

### Routeur 1

```
ip addr add 10.1.1.1/24 dev eth0
ip addr add 30.1.1.3/24 dev eth1
ip link add name br0 type bridge
ip link set br0 up
ip link add vxlan10 type vxlan id 10 dstport 4789 group 239.1.1.1 dev eth0 ttl auto
ip link set vxlan10 up
ip link set vxlan10 master br0
ip link set eth1 master br0
```

### Routeur 2

```
ip addr add 10.1.1.2/24 dev eth0
ip addr add 30.1.1.4/24 dev eth1
ip link add name br0 type bridge
ip link set br0 up
ip link add vxlan10 type vxlan id 10 dstport 4789 group 239.1.1.1 dev eth0 ttl auto
ip link set vxlan10 up
ip link set vxlan10 master br0
ip link set eth1 master br0
```