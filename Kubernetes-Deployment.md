# Kubernetes deployment

This is the instructions on how to deploy a large amount of octoprint-companion applications using kubernetes clusters.  I will be using the k3s flavor of kubernetes as it is extremely lightweight and perfect for raspberry pis. You can find more information about k3s on their [site](https://k3s.io/)

## Master config

### Install Docker
Install docker on the master machine. This machine should have a fair amount of resources as it will be provisioning the child nodes. To install docker please follow [these](https://docs.docker.com/engine/install/ubuntu/) instructions or you can run the following instructions to install on ubuntu. Be aware they might be out of date upon you reading this.

```
sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```
### Install k3s
Install k3s on the master machine to manage the kubernetes deployment. You can find more information [here](https://rancher.com/docs/k3s/latest/en/installation/). You can also run the following commands.

`curl -sfL https://get.k3s.io | sh -`

## Agent Config

### Configure Hostname
Make sure the child has a unique hostname before joining it to the cluster.

### Install k3s
To install k3s on the Agent node you must first get the token from the master. To get the token run the following command on the master

`cat /var/lib/rancher/k3s/server/node-token`

Next run the following command on the node to join it to the cluster

`curl -sfL https://get.k3s.io | K3S_URL=https://myserver:6443 K3S_TOKEN=mynodetoken sh -`

