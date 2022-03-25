Here are a few ways to get up and running:
* [Install Jans on a VM](https://github.com/JanssenProject/jans/wiki/Install-Jans-on-a-VM)
* [Minikube and MicroK8s](https://github.com/JanssenProject/jans/wiki/Install-Jans-with-Minikube-and-microk8s-installation)
* [Rancher Marketplace](https://github.com/JanssenProject/jans/wiki/Install-Jans-on-Rancher-Marketplace)

# Install Jans on a VM

## System Requirements
* 4 GB RAM
* 2 CPU
* 20 GB Disk

## Supported Linux distributions
* CentOS 8
* Ubuntu 20
* SUSE 15

## Dynamic download
1. Download installer
```
curl https://raw.githubusercontent.com/JanssenProject/jans/main/jans-linux-setup/jans_setup/install.py > install.py
```

2. Execute installer
```    
python3 install.py
```

3. Uninstalling Janssen Server
```
python3 install.py -uninstall
```

## Install from package
- For el8
```
yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
yum module enable mod_auth_openidc
yum install curl
yum install -y https:$(curl -s -L https://api.github.com/repos/JanssenProject/jans/releases/latest | egrep -o '/.*el8.x86_64.rpm' | head -n 1)
sudo python3 /opt/jans/jans-setup/setup.py
```

- For Ubuntu 20
```
apt update
apt install wget curl
wget http:$(curl -s -L https://api.github.com/repos/JanssenProject/jans/releases/latest | egrep -o '/.*ubuntu20.04_amd64.deb' | head -n 1) -O /tmp/jans.ubuntu20.04_amd64.deb
apt install -y /tmp/jans.ubuntu20.04_amd64.deb
sudo python3 /opt/jans/jans-setup/setup.py
```

- For Suse
```
zypper install curl
zypper --no-gpg-checks install -y https:$(curl -s -L https://api.github.com/repos/JanssenProject/jans/releases/latest | egrep -o '/.*suse15.x86_64.rpm' | head -n 1)
sudo python3 /opt/jans/jans-setup/setup.py
```
