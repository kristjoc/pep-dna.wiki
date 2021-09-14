## Introduction

In this last Tutorial we explain how to use PEP-DNA to enable the inter-domain communications between
two TCP applications over a RINA network. A minimal topology with 4 nodes is used in this tutorial.
\
Here we assume that IRATI stack provided with this repository and PEP-DNA have been already installed
as explained in <a href="https://github.com/kr1stj0n/pep-dna#build-instructions">Build instructions</a>.
For this scenario, both PEP-DNA deployed on the Client_Gateway and Server_Gateway MUST have been built
and installed with `--with-rina` flag.


## 4 nodes

Topology:    Client(eth0)-----(eth1)Client_GW(eth2)-----(eth3)Server_GW()-----(eth4)Server
\
In this scenario, two PEPs-DNA will be used, one PEP in TCP-RINA mode at the Client_Gateway and the
other PEP in RINA-TCP mode at the Server_Gateway.
First, load RINA modules at the Client_Gateway and Server_Gateway. `ipcmanager.conf` can be found at
https://github.com/kr1stj0n/pep-dna/tree/main/pepdna/configs
Copy the config files to `/etc/ipcmanager.conf` (Use `client.ipcmanager.conf` for the Client_Gateway
and `server.ipcmanager.conf` for the Server_Gateway)
\

  ```bash
  # iptable configurations at the Server_Gateway
  sudo iptables -t mangle -N DIVERT
  sudo iptables -t mangle -A PREROUTING -p tcp  -m socket -j DIVERT
  sudo iptables -t mangle -A DIVERT -j MARK --set-mark 1
  sudo iptables -t mangle -A DIVERT -j ACCEPT

  sudo ip rule add fwmark 1 lookup 100
  sudo ip route add local 0.0.0.0/0 dev lo table 100

  sudo sysctl -w net.ipv4.conf.all.route_localnet=1
  sudo sysctl -w net.ipv4.conf.all.forwarding=1
  sudo sysctl -w net.ipv4.ip_nonlocal_bind=1
  sudo sysctl -w net.ipv4.conf.enp0s9.rp_filter=0

  # Load IRATI kernel modules
  sudo modprobe 8021q
  sudo modprobe rinarp
  sudo ip link add link eth3 name eth3.110 type vlan id 110
  sudo ip link set dev eth3 up
  sudo ip link set dev eth3.110 up

  sudo modprobe rina-irati-core irati_verbosity=7
  sudo modprobe rina-default-plugin
  sudo modprobe normal-ipcp
  sudo modprobe shim-eth-vlan

  # Run IPC Manager
  sudo ipcm -c /etc/ipcmanager.conf &

  # Load PEP-DNA in RINA-to-TCP mode (enum value for RINA-to-TCP is 2)
  sudo modprobe pepdna port=9999 pepdna_mode=2
  sleep 3

  # Run flow-allocator server application which accepts the RINA flow allocation requests
  sudo flow-allocator -l -r -d normal.DIF
```

Apply the following commands at the Client_Gateway

  ```bash
  sudo modprobe 8021q
  sudo modprobe rinarp

  sudo ip link add link eth2 name eth2.110 type vlan id 110
  sudo ip link set dev eth2 up
  sudo ip link set dev eth2.110 up

  sudo modprobe rina-irati-core irati_verbosity=7
  sudo modprobe rina-default-plugin
  sudo modprobe normal-ipcp
  sudo modprobe shim-eth-vlan

  sudo iptables -t mangle -N DIVERT
  sudo iptables -t mangle -A PREROUTING -p tcp -m socket -j DIVERT
  sudo iptables -t mangle -A DIVERT -j MARK --set-mark 1
  sudo iptables -t mangle -A DIVERT -j ACCEPT

  sudo ip rule add fwmark 1 lookup 100
  sudo ip route add local 0.0.0.0/0 dev lo table 100

  sudo iptables -A PREROUTING -t mangle -p tcp --dport 8080 -j TPROXY --on-port 9999 --tproxy-mark 1

  sudo ipcm -c /etc/ipcmanager.conf &
  sleep 3

  sudo irati-ctl enroll-to-dif 2 normal.DIF 110

  sudo modprobe pepdna port=9999 pepdna_mode=1

  sudo sysctl -w net.ipv4.conf.all.route_localnet=1
  sudo sysctl -w net.ipv4.ip_nonlocal_bind=1
  sudo sysctl -w net.ipv4.conf.all.forwarding=1
  sudo sysctl -w net.ipv4.ip_forward=1
  sudo sysctl -w net.ipv4.conf.enp0s8.rp_filter=0
  sudo sysctl -w net.ipv4.conf.lo.rp_filter=0

  sudo flow-allocator -r -d normal.DIF
```

Once the configurations above are applied and PEP-DNA is loaded, run a TCP server application at the
server host listening on port 8080 (remove the --dport at TPROXY iptable for any TCP port) and connect
from the client using the IP and port of the server.
