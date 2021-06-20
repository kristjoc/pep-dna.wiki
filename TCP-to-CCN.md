## Introduction

In this Tutorial, we explain how to use PEP-DNA to connect a TCP client application to a CCN relay. We use two different topologies with 2 nodes (this is used in the experiments described in the paper) and 3 nodes (two CCN relays running in different nodes).
\
Here we assume that ccn-lite provided with this repository and PEP-DNA have been already installed as explained in <a href="https://github.com/kr1stj0n/pep-dna#build-instructions">Build instructions</a>. 


## 2 nodes

Topology:    Client(eth0)---------(eth1)Server
\
In this scenario, PEP-DNA will run at the same host as the CCN relays. It will listen for incoming TCP connections, accept a connection and immediately forward the interest request to the CCN relay.

1. First, use`ccn-lite-mkC` to create an (unsigned) content object in a specified wire format,
subject to the maximum packet size of 4 KiB. `ccn-lite-mkC` currently supports
five wire formats, but we use only `ndn2013` in these tutorials.
`ccn-lite-mkC` converts input from stdin, so type something and press `Enter` after executing the following line:

```bash
server# $CCNL_HOME/build/bin/ccn-lite-mkC -s ndn2013 "/ndn/test/mycontent" > $CCNL_HOME/test/ndntlv/mycontent.ndntlv
```

2. Start the `ccn-lite-relay` for the `server` node

```bash
server# $CCNL_HOME/build/bin/ccn-lite-relay -v trace -s ndn2013 -u 8888
```

3. Send Interest for Name `/ndn/test/mycontent/` from the TCP client

```bash
client# http://127.0.0.1/9998 "/ndn/test/mycontent" \
  | $CCNL_HOME/build/bin/ccn-lite-pktdump
```



First, load RINA modules at the server host. ```ipcmanager.conf``` can be found at https://github.com/kr1stj0n/pep-dna/tree/main/configs
\
Copy the config file to ```/etc/ipcmanager.conf```.
  ```sh
  sudo modprobe 8021q;
  sudo modprobe rinarp;
  sudo modprobe rina-irati-core irati_verbosity=7;
  sudo modprobe rina-default-plugin;
  sudo modprobe normal-ipcp;
  sudo modprobe shim-eth-vlan;
  sudo ipcm -c /etc/ipcmanager.conf > /dev/null 2>&1 &
  ```

Apply the following iptables configurations at the Router:

  ```sh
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


Load PEP-DNA in mode 1 <TCP-CCN> (For this scenario, PEP-DNA MUST have been built and installed with ```--with-ccn``` flag.
  ```bash
  server# sudo modprobe pepdna port=9999 mode=2
  ```


Once the configurations above are applied and PEP-DNA is loaded, from the client using the IP address of eth1 interface and port configured at TPROXY iptable.

  ```sh
  client# myhttping -i http://IP_of_eth1_iface_server:8080/ndn/test/mycontent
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


First, load RINA modules at the server and router host. ```ipcmanager.conf``` can be found at https://github.com/kr1stj0n/pep-dna/tree/main/configs
\
Copy the config files to ```/etc/ipcmanager.conf``` (Use client.ipcmanager.conf for the Router and server.ipcmanager.conf for the Server)
  ```sh
  sudo modprobe 8021q;
  sudo modprobe rinarp;
  sudo modprobe rina-irati-core irati_verbosity=7;
  sudo modprobe rina-default-plugin;
  sudo modprobe normal-ipcp;
  sudo modprobe shim-eth-vlan;
  sudo ipcm -c /etc/ipcmanager.conf > /dev/null 2>&1 &
  ```

Apply the following iptables configurations at the Router:

  ```sh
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


Load PEP-DNA in mode 1 <TCP-RINA> (For this scenario, PEP-DNA MUST have been built with ```--with-rina``` flag.
  ```sh
  sudo modprobe pepdna port=9999 pepdna_mode=1
  ```
  
Enroll Router IPC to RINA DIF where Server is already member of.
  ```sh
  sudo irati-ctl enroll-to-dif 2 normal.DIF 110
  ```

Run flow-allocator app at the Router host which will allocate a flow to RINA server application (rinahttping)
  ```sh
  router# sudo flow-allocator -r -d normal.DIF --server-apn rinahttping > /dev/null 2>&1 &
  ```

Once the configurations above are applied and PEP-DNA is loaded, run RINA server application at the server host and connect from the client using the IP address of eth3 interface (add a default route at the client as in the 2-node scenario) and port configured at TPROXY iptable.
  ```sh
  server# rinahttping -s
  ```

  ```sh
  client# myhttping -c IP_of_eth3_iface_server -p 8080 -n 10
  ```