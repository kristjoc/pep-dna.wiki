## Introduction

In this second Tutorial we explain how to use PEP-DNA to connect a TCP client application to a RINA
server. We use two different topologies with 2 nodes (this is used in the experiments described in the paper)
and 3 nodes.
\
Here we assume that IRATI stack provided with this repository and PEP-DNA have been already installed
as explained in <a href="https://github.com/kr1stj0n/pep-dna#build-instructions">Build instructions</a>.
Also, the TCP and RINA applications should be compatible with each other. We provide some examples of
TCP applications at https://github.com/kr1stj0n/pep-dna/tree/main/pepdna/utils/apps/ and the respective
RINA applications (rinahttp and rinahttping) can be found at
https://github.com/kr1stj0n/pep-dna/tree/main/rina-stack/rina-tools/src/


## 2 nodes

Topology:    Client(eth0)---------(eth1)Server
\
In this scenario, PEP-DNA will run at the same host as the server. It will listen for incoming TCP
connections, and accept them after allocating a RINA flow to the RINA server application.

First, load RINA modules at the server host. `ipcmanager.conf` can be found at
https://github.com/kr1stj0n/pep-dna/tree/main/configs
\
Copy the config file to `/etc/ipcmanager.conf`.
  ```bash
  sudo modprobe 8021q;
  sudo modprobe rinarp;
  sudo modprobe rina-irati-core irati_verbosity=7;
  sudo modprobe rina-default-plugin;
  sudo modprobe normal-ipcp;
  sudo modprobe shim-eth-vlan;
  sudo ipcm -c /etc/ipcmanager.conf > /dev/null 2>&1 &
  ```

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

Set sysctl variables to allow full transparency

  ```sh
  sudo sysctl -w net.ipv4.conf.all.route_localnet=1
  sudo sysctl -w net.ipv4.ip_forward=1
  sudo sysctl -w net.ipv4.ip_nonlocal_bind=1
  sudo sysctl -w net.ipv4.conf.all.forwarding=1
  sudo sysctl -w net.ipv4.conf.eth1.rp_filter=0
  ```

Load PEP-DNA in mode 1 <TCP-RINA> (For this scenario, PEP-DNA MUST have been built and installed with
`--with-rina` flag.
  ```bash
  sudo modprobe pepdna port=9999 mode=1
  ```

Run flow-allocator app which will allocate a flow to RINA server application (rinahttping)
  ```sh
  sudo flow-allocator -r -d normal.DIF --server-apn rinahttping > /dev/null 2>&1 &
  ```

Once the configurations above are applied and PEP-DNA is loaded, run RINA server application at the
server host and connect from the client using the IP address of eth1 interface and port configured at
the TPROXY iptable.
  ```bash
  server# rinahttping -s
  ```

  ```bash
  client# myhttping -c IP_of_eth1_iface_server -p 8080 -n 10
  ```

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

In this scenario, PEP-DNA will run at the Router host.


First, load RINA modules at the server and router host. `ipcmanager.conf` can be found at
https://github.com/kr1stj0n/pep-dna/tree/main/pepdna/configs
\
Copy the config files to `/etc/ipcmanager.conf` (Use client.ipcmanager.conf for the Router and
server.ipcmanager.conf for the Server)
  ```bash
  sudo modprobe 8021q;
  sudo modprobe rinarp;
  sudo modprobe rina-irati-core irati_verbosity=7;
  sudo modprobe rina-default-plugin;
  sudo modprobe normal-ipcp;
  sudo modprobe shim-eth-vlan;
  sudo ipcm -c /etc/ipcmanager.conf > /dev/null 2>&1 &
  ```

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

Set sysctl variables to allow full transparency

  ```sh
  sudo sysctl -w net.ipv4.conf.all.route_localnet=1
  sudo sysctl -w net.ipv4.ip_forward=1
  sudo sysctl -w net.ipv4.ip_nonlocal_bind=1
  sudo sysctl -w net.ipv4.conf.all.forwarding=1
  sudo sysctl -w net.ipv4.conf.eth1.rp_filter=0
  ```


Load PEP-DNA in mode 1 <TCP-RINA> (For this scenario, PEP-DNA MUST have been built with `--with-rina`
flag.
  ```bash
  sudo modprobe pepdna port=9999 mode=1
  ```

Enroll Router IPC to RINA DIF where Server is already member of.
  ```bash
  sudo irati-ctl enroll-to-dif 2 normal.DIF 110
  ```

Run flow-allocator app at the Router host which will allocate a flow to RINA server application (rinahttping)
  ```bash
  router# sudo flow-allocator -r -d normal.DIF --server-apn rinahttping > /dev/null 2>&1 &
  ```

Once the configurations above are applied and PEP-DNA is loaded, run RINA server application at the
server host and connect from the client using the IP address of eth3 interface (add a default route
at the client as in the 2-node scenario) and port configured at the TPROXY iptable.
  ```bash
  server# rinahttping -s
  ```

  ```bash
  client# myhttping -c IP_of_eth3_iface_server -p 8080 -n 10
  ```
