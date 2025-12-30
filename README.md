# Configuration of the nat in a mikrotik router

The lab is made with the simulation tool gns3
## appliances needed

- a CHR Mikrotik router
- an ubuntu docker appliance (then docker must be installed on the machine)
- winbox if you want to have a graphical interface while configuring routers (even if you use winbox you just need to connect to the main router configure rommon and via ip neighbors you can also configure rommon on the other two routers to access them via the same session)

## presentation of the topology
We have a main router which is connected to the internet via a cloud nat network.
two other routers connected to the main router (of course in separate network as they are on two different interface and we don't use bridge in this router).
the end host(ubuntu machine will be connected on the two edge routers and we will test connectivity between them as well as to the internet.
For the exercice we use networks 192.168.10.0/29 and 192.168.10.8/29 as we dont need to many addresses for the host part. Note the two edge routers here are just consider as switches then we will also just bridge all the interfaces needed in them you can also add an ip address on this router if you want to administer them but of course in this case the ip address would be added to the bridge.
![topology](simple_nat_topology.png)

### Configure a dhcp servers on the main router
For the first connection on the CHR router, as in a physical one, the username is admin and there is no password then connect and change the password with a secure one. also don't forget to set a name for your router by default all have Mikrotik this can create confusion
As we are already connected to a cloud network, we can check with /ip address print and make sure we received an ip address. if the local real network has a dhcp server.
if it has received an ip address in the local area range (but specifically in the local default network range because the virbr0 created when gns3 is installed is just a bridge interface  and the local machine is just consider as being on that bridge with the default gateway ip address). if you do not have a dhcp server on your local network you need to add a static ip address to the interface connected to the cloud nat 
/ip address add address=<ip address/netmask> interface=ether<number> with this simple command or via winbox GUI. 
we give the last usable address of each networks to the interface connected to the main router which are 192.168.10.6 for the first network and 192.168.10.14 for the second network.
we set the dhcp servers /ip dhcp-server setup and just verify and answer question for simplicity but as i like to do things myself
i configure a pool, configure a dhcp-server and set that pool to it, configure a dhcp-network.
The docker container we launched by default dhclient is not installed and you need to set a static ip address first to connect to internet.

## Configure the bridge in the edge routers 
This is where we transform our edge router to switches with the magic bridge feature of the mikrotik routers
i create a bridge with all the interfaces needed to be in the same broadcast domain. This is a functionnality i found very much easier to implement in RouterOS than Cisco IOS where to do that you will need to add a few more configuration. But don't misunderstand me i love Cisco IOS.
![bridge configuration](edge_router_config.png)   

### Configure end hosts to connect via dhcp 

As in a simple ubuntu container when you start the nodes in the lab you can view the running containers via docker ps, then enter in one container with docker exec -it <container-name> /bin/bash (or sh) an set a static ip address in the range of the network it should be. This is why instead of using edge router as end host machines or even vpcs in the lab i always use when it is possible real vm machine. Whatever a linux one or a windows one. to also configure the network on end hosts in a regular way i would have done in production environment.
ip addr add 192.168.10.1/24 dev <interface-name>
Then i try to ping the default gateway which is the 192.168.10.6 in my case. This ping will normally pass.
Then ping something in the internet like the google dns which is often use for testing. This one won't work NETWORK UNREACHABLE
And if you used to configure networks you will configure the default router on the end host 
You can do that with ip route add default via 192.168.10.6 but even then the ping won't work. But you will notice something different not directly NETWORK UNREACHABLE LIKE BEFORE. if you know how to use wireshark or you can even just torch interfaces this is also when these troubleshooting tools become very useful and interesting you can open a scan on the connection of the two routers and you will be able to diagnose the problem. But this is not about wireshark then i will not talk too much about that here. 
THIS IS WHERE THE NAT COMES IN.
**we need to configure nat on the main router to allow the traffic to be translated with its inside global address when the traffic from another network connected to him needs to go out to the internet**
LET'S DO THAT

### Nat configuration (The reason of the nat thing)
On the main router 
just like we will do an ip nat inside, ip nat outside on interfaces, then ip nat inside source list ACL interface_name overload on a cisco router in global config mode , we can do 
``` /ip firewall nat add chain=srcnat out-interface=<interface connected to nat cloud> src-address=192.168.10.0/29 action=masquerade ``` 
the source address here acts just as an ACL in Cisco router then you can omit it and all the networks will be translated, the masquerade act as the overload it is a PAT. 

Try a ping again and everything will be fine now (TADAAAAAAAA).
A last interesting thing to do in this node is to also attempt a ping  a domain name. It won't work as i said before this is why i always prefer to use real OS instance for end hosts in the lab instead of just change the router's icon and use it like end hosts. Now you can try to also solve the dns problem on the local machine. Hint:  /etc/resolv.conf. 
nb: do not forget to update the package index list this simple thing take me time to fix. and it made me understand why it is even recommended to always do an sudo apt update before an install. It is a new container then the index package cache is really empty if you try to install anything it will simply fail.
you can now install the package isc-dhcp-client, remove the static one `ip addr flush dev interface` do a `dhclient` and see if you receive an ip address from the dhcp-server on the main_router.
![lease addresses](all_lease_addresses.png)
![leases](check_dhcp_lease.png)

As you can see in the wireshark capture a ping from client1 to 8.8.8.8 is translated to the ip 192.168.123.167 which is the ip address of the ether1 interface in the main router
![ip address of ether1 interface on main router](ether1_main_router_ip.png)
![wireshark icmp](ping_from_client1_translate_into_ether1_main_ip_router.png)

## Now we can configure the second network
do the same thing for the second network 
- configure a bridge on the edge router in the second network with ether1 and ether2.
- configure a static ip address on the host client3
- configure a default route
- add another nat rule for this network in the main router (This is why i specified the src-address in the first nat rule i wanted to separate the nat rules for the two networks) it is basically the same command except for the src-address=192.168.10.8/29 in my case.
- of course do not forget to update nameservers . a simple echo "nameserver 1.1.1.1" >> /etc/resolv.conf will do the job
- test connectivity to internet, update package list and install isc-dhcp-client 
- request a dhcp ip address from the dhcp-server in the main_router
- also configure a dhcp address in the client2 

## This is the end of this small project
It is very good because i leave it with something very interesting in fact if you ping a machine on network 1 from the network 2 and vice verca the ping will be successful which is totally normal. But if you are managing a lan maybe you don't want communication between those two networks or between only certain of the machine of each network and this introduce firewall rules which function just like ACL in cisco routers. Another beauty of the layer 3 filtering. You could also want to be able to access a specific machine maybe a machine hosting a web server or another service and then you will need to configure something like port forwarding which is similar to configure a static nat with port in Cisco routers. The thing i love in that is exactly how all these technologies implement in fact the same thing. And you can mix all these equipment together.
![client1 pinging](ping_from_client_one.png)
![client3 pinging](client3_pinging_client2.png)
