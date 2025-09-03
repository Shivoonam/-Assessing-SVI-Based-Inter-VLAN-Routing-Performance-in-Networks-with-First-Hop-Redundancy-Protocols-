MLS1#sh run
Building configuration...
!
hostname MLS1
!
track 1 interface GigabitEthernet0/2 line-protocol
!
interface GigabitEthernet0/0
 switchport access vlan 10
 switchport mode access
 negotiation auto
!
interface GigabitEthernet0/1
 switchport access vlan 20
 switchport mode access
 negotiation auto
!
interface GigabitEthernet0/2
 no switchport
 ip address 10.2.0.2 255.255.255.0
 negotiation auto
!
interface GigabitEthernet0/3
 negotiation auto
!
interface GigabitEthernet1/0
 shutdown
 negotiation auto
!
interface GigabitEthernet1/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 negotiation auto
!
interface GigabitEthernet1/2
 negotiation auto
!
interface GigabitEthernet1/3
 negotiation auto
!
interface Vlan10
 ip address 10.10.0.1 255.255.255.0
 standby 10 ip 10.10.0.10
 standby 10 priority 113
 standby 10 preempt
 standby 10 track 1 decrement 20
!
interface Vlan20
 ip address 10.20.0.1 255.255.255.0
 standby 20 ip 10.20.0.20
 standby 20 priority 110
 standby 20 preempt
!
!
router eigrp 100
 network 10.2.0.0 0.0.0.255
 network 10.10.0.0 0.0.0.255
 network 10.20.0.0 0.0.0.255
!
end
