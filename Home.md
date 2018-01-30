# Welcome to the zeppelin wiki!

## Install into a VM (Ubuntu)

> https://github.com/dylanmei/docker-zeppelin 

> docker pull dylanmei/zeppelin

> sudo docker run --rm -p 8080:8080 dylanmei/zeppelin attach

### Port forwarding, setup IPTABLES
> sudo iptables -t nat -A PREROUTING -i eth0 -p tcp -d <vm address> --dport 8080 -j DNAT --to <docker address>:8080

> sudo iptables -A FORWARD -p tcp -i eth0 -d <docker address> --dport 8080 -j ACCEPT

### Navigate to <vm address>:8080 in a web browser





