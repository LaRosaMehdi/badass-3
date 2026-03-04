# RR

/usr/lib/frr/watchfrr -d -F traditional zebra bgpd ospfd isisd

vtysh <<'EOF'
config t
hostname _mlarosa-1
no ipv6 forwarding

interface eth0
 ip address 10.1.1.1/30
 ip ospf area 0
!
interface eth1
 ip address 10.1.1.5/30
 ip ospf area 0
!
interface eth2
 ip address 10.1.1.9/30
 ip ospf area 0
!
interface lo
 ip address 1.1.1.1/32
 ip ospf area 0
!

router bgp 1
 neighbor ibgp peer-group
 neighbor ibgp remote-as 1
 neighbor ibgp update-source lo
 bgp listen range 1.1.1.0/29 peer-group ibgp
!
 address-family l2vpn evpn
  neighbor ibgp activate
  neighbor ibgp route-reflector-client
 exit-address-family
!
router ospf
!
end
write
EOF


# R-_fbardeau-2

/usr/lib/frr/watchfrr -d -F traditional zebra bgpd ospfd isisd

brctl addbr br0 2>/dev/null || true
ip link set br0 up

ip link del vxlan10 2>/dev/null
ip link add vxlan10 type vxlan id 10 dstport 4789 local 1.1.1.2 nolearning
ip link set vxlan10 up

brctl addif br0 vxlan10
brctl addif br0 eth1

vtysh <<'EOF'
config t
hostname _fbardeau-2
no ipv6 forwarding

interface eth0
 ip address 10.1.1.2/30
 ip ospf area 0
!
interface lo
 ip address 1.1.1.2/32
 ip ospf area 0
!

router bgp 1
 neighbor 1.1.1.1 remote-as 1
 neighbor 1.1.1.1 update-source lo
!
 address-family l2vpn evpn
  neighbor 1.1.1.1 activate
  advertise-all-vni
 exit-address-family
!
router ospf
!
end
write
EOF



# R-_fbardeau-3

/usr/lib/frr/watchfrr -d -F traditional zebra bgpd ospfd isisd

brctl addbr br0 2>/dev/null || true
ip link set br0 up

ip link del vxlan10 2>/dev/null
ip link add vxlan10 type vxlan id 10 dstport 4789 local 1.1.1.3 nolearning
ip link set vxlan10 up

brctl addif br0 vxlan10
brctl addif br0 eth0

vtysh <<'EOF'
config t
hostname _fbardeau-3
no ipv6 forwarding

interface eth1
 ip address 10.1.1.6/30
 ip ospf area 0
!
interface lo
 ip address 1.1.1.3/32
 ip ospf area 0
!

router bgp 1
 neighbor 1.1.1.1 remote-as 1
 neighbor 1.1.1.1 update-source lo
!
 address-family l2vpn evpn
  neighbor 1.1.1.1 activate
  advertise-all-vni
 exit-address-family
!
router ospf
!
end
write
EOF


# _mlarosa-4

if ! ip link show eth2 >/dev/null 2>&1 && ip link show eth1 >/dev/null 2>&1; then
  ip link set eth1 down
  ip link set eth1 name eth2
  ip link set eth2 up
fi

/usr/lib/frr/watchfrr -d -F traditional zebra bgpd ospfd isisd

brctl addbr br0 2>/dev/null || true
ip link set br0 up

ip link del vxlan10 2>/dev/null
ip link add vxlan10 type vxlan id 10 dstport 4789 local 1.1.1.4 nolearning
ip link set vxlan10 up

brctl addif br0 vxlan10
brctl addif br0 eth0


vtysh <<'EOF'
config t
hostname _mlarosa-4
no ipv6 forwarding

interface eth2
 ip address 10.1.1.10/30
 ip ospf area 0
!
interface lo
 ip address 1.1.1.4/32
 ip ospf area 0
!

router bgp 1
 neighbor 1.1.1.1 remote-as 1
 neighbor 1.1.1.1 update-source lo
!
 address-family l2vpn evpn
  neighbor 1.1.1.1 activate
  advertise-all-vni
 exit-address-family
!
router ospf
!
end
write
EOF

# HOSTS

ip link set eth0 down
ip link set eth0 name eth1
ip link set eth1 up
ip addr flush dev eth1
ip addr add 20.1.1.1/24 dev eth1

ip link set eth0 up
ip addr flush dev eth0
ip addr add 20.1.1.2/24 dev eth0

ip link set eth0 up
ip addr flush dev eth0
ip addr add 20.1.1.3/24 dev eth0