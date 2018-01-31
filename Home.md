# Welcome to the zeppelin wiki!

## Install into a VM (Ubuntu)

> https://github.com/dylanmei/docker-zeppelin 

> docker pull dylanmei/zeppelin

> sudo docker run --rm -p 8080:8080 dylanmei/zeppelin attach

### Port forwarding, setup IPTABLES
> sudo iptables -t nat -A PREROUTING -i eth0 -p tcp -d <vm address> --dport 8080 -j DNAT --to <docker address>:8080

> sudo iptables -A FORWARD -p tcp -i eth0 -d <docker address> --dport 8080 -j ACCEPT

### Navigate to <vm address>:8080 in a web browser

## Installation instructions for running Zeppelin on GCP

> https://cloudacademy.com/blog/big-data-using-apache-spark-and-zeppelin-on-google-cloud-dataproc/
 
> gcloud dataproc clusters create spark-zeppelin --initialization-actions gs://cloudacademy-kt/zeppelin.sh --initialization-action-timeout 15m --master-machine-type=n1-standard-2 --worker-machine-type=n1-standard-2

> gcloud compute ssh spark-zeppelin-m

> gcloud auth login

### set up an ssh tunnel running in windows 10 (CMD)
gcloud compute ssh --ssh-flag="-D 31337" --ssh-flag="-N" --ssh-flag="-n" spark-zeppelin-m



