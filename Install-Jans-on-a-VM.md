# System Requirements
* 4 GB RAM
* 2 CPU
* 20 GB Disk

# Supported Linux distributions
* CentOS 8
* Ubuntu 18
* Ubuntu 20
* SUSE 15

# Dynamic download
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

# Install from package
- For el8
```
wget https://repo.gluu.org/jans/jans-1.0.0-el8.x86_64.rpm
sudo rpm -i jans-1.0.0-el8.x86_64.rpm
sudo python3 /opt/jans/jans-setup/setup.py
```

- For Ubuntu
```
wget https://repo.gluu.org/jans/jans_1.0.0~ubuntu20.04_amd64.deb
sudo dpkg -i jans_1.0.0~ubuntu20.04_amd64.deb
sudo apt-get -f install
sudo python3 /opt/jans/jans-setup/setup.py
```

- For Suse
```
wget https://repo.gluu.org/jans/jans-1.0.0-suse15.x86_64.rpm
sudo zypper install jans-1.0.0-suse15.x86_64.rpm
sudo python3 /opt/jans/jans-setup/setup.py
```
