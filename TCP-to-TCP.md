## Introduction

In this first Tutorial we explain how to use PEP-DNA to connect two TCP applications. We use two
different topologies with 2 nodes (this is used in the experiments described in the paper) and 3 nodes.
\
At this point we assume that PEP-DNA has been already installed as explained in
<a href="https://github.com/kr1stj0n/pep-dna#build-instructions">Build instructions</a>.

## 2 nodes

Topology:    Client(eth0)---------(eth1)Server
\
In this scenario, PEP-DNA will run at the same host as the server.
In order to achieve full transparency, iptables need to be configured at the host where PEP-DNA is
running. The client will establish a TCP connection using the IP and port of the server and will not
be aware of the existence of PEP-DNA.


Apply the following iptables configurations at the Router:

  ```bash
  # 1. Save conntrack CONNMARK on packets sent with MARK 333 (PEP-DNA connect)
  sudo iptables -t mangle -I PREROUTING -m mark --mark 333 -m comment --comment pepdna -j CONNMARK --save-mark

  # 2. Restore MARK on packets belonging to connections with conntrack CONNMARK 333.
  sudo iptables -t mangle -I OUTPUT -m connmark --mark 333 -m comment --comment pepdna -j CONNMARK --restore-mark

  sudo iptables -t mangle -N DIVERT
  sudo iptables -t mangle -A PREROUTING -p tcp -m socket -j DIVERT
  sudo iptables -t mangle -A DIVERT -j MARK --set-mark 1
  sudo iptables -t mangle -A DIVERT -j ACCEPT

  sudo ip rule add fwmark 1 lookup 100
  sudo ip route add local 0.0.0.0/0 dev lo table 100
  sudo ip rule add fwmark 333 lookup 200
  sudo ip route add local 0.0.0.0/0 dev lo table 200

  sudo iptables -A PREROUTING -t mangle -i eth1 -p tcp --dport 8080 -j TPROXY --on-port 9999 --tproxy-mark 1
  ```


Load PEP-DNA in mode 0 <TCP-TCP> (For this scenario, PEP-DNA MUST have been built and installed with
`--with-local-receiver` flag.
  ```bash
  sudo modprobe pepdna port=9999 pepdna_mode=0
  ```

Set sysctl variables to allow full transparency

  ```sh
  sudo sysctl -w net.ipv4.conf.all.route_localnet=1
  sudo sysctl -w net.ipv4.ip_forward=1
  sudo sysctl -w net.ipv4.ip_nonlocal_bind=1
  sudo sysctl -w net.ipv4.conf.all.forwarding=1
  sudo sysctl -w net.ipv4.conf.lo.rp_filter=0
  ```

Once the configurations above are applied and PEP-DNA is loaded, run a TCP server application at the
server host listening on port 8080 (remove the --dport at TPROXY iptable for any TCP port) and connect
from the client using the IP and port of the server.

## 3 nodes

Topology:    Client(eth0)-----(eth1)Router(eth2)-----(eth3)Server
\
IP addresses:
\
Client-eth0: 10.10.10.101
\
Router-eth1: 10.10.10.1
\
Router-eth2: 10.10.20.1
\
Server-eth3: 10.10.20.101

In this scenario, PEP-DNA will run at the Router host. In order to achieve full transparency,
iptables need to be configured at the host where PEP-DNA is running. The client will establish a TCP
connection using the IP and port of the server and will not be aware of the existence of PEP-DNA.


Apply the following iptables configurations at the Router:

  ```bash
  # PEP-DNA configurations for the outbounding traffic (WAN interface)
  sudo iptables -t mangle -N DIVERT
  sudo iptables -t mangle -A PREROUTING -p tcp -m socket -j DIVERT
  sudo iptables -t mangle -A DIVERT -j MARK --set-mark 1
  sudo iptables -t mangle -A DIVERT -j ACCEPT

  # Redirect marked packets to localhost
  sudo ip rule add fwmark 1 lookup 100
  sudo ip route add local 0.0.0.0/0 dev lo table 100

  # Redirect packets to the listening socket of PEP-DNA
  sudo iptables -t mangle -A PREROUTING -p tcp --dport 8080 -j TPROXY --tproxy-mark 1 --on-port 9999
  ```

Load PEP-DNA in mode 0 <TCP-TCP> (For this scenario, PEP-DNA MUST have NOT been built with
`--with-local-sender` nor `--with-local-receiver` flags.
  ```bash
  sudo modprobe pepdna port=9999 mode=0
  ```

Set sysctl variables to allow full transparency

  ```sh
  sudo sysctl -w net.ipv4.conf.all.route_localnet=1
  sudo sysctl -w net.ipv4.ip_forward=1
  sudo sysctl -w net.ipv4.ip_nonlocal_bind=1
  sudo sysctl -w net.ipv4.conf.all.forwarding=1
  sudo sysctl -w net.ipv4.conf.eth2.rp_filter=0
  ```

Add default routes at the client and server host so that they can reach each other.

  ```sh
  client# sudo route add default gw 10.10.10.1 eth0
  ```

  ```sh
  server# sudo route add default gw 10.10.20.1 eth3
  ```

Once the configurations above are applied and PEP-DNA is loaded, run a TCP server application at the
server host listening on port 8080 (remove the --dport at TPROXY iptable for any TCP port) and connect
from the client using the IP and port of the server.
