# [Set Up and Configure an OpenVPN Server on Ubuntu 22.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-an-openvpn-server-on-ubuntu-22-04)

## Create Snapshots First!!










## Installing OpenVPN on Jump 

### `On Edge`

Create a blanket allow-all rule on the LAN-to-WAN firewall to allow Jump to download and install updates and packages

```
set firewall name LAN-to-WAN rule 999 action accept
set firewall name LAN-to-WAN rule 999 description "Blanket allow all to allow installation"
set firewall name LAN-to-WAN rule 999 source address [Jump IP]
```

![image](https://github.com/user-attachments/assets/136ad32a-c503-4f28-ba98-5212b28a3153)

### `Installing OpenVPN and Easy-RSA`

Install OpenVPN and Easy-RSA. Easy-RSA is a public key infrastructure (PKI) management tool that will be used on the OpenVPN Server to generate a certificate request that will verify and sign on the CA Server.

```
sudo apt update
sudo apt install openvpn easy-rsa
```

Create a new directory on the OpenVPN Server as the non-root user called ~/easy-rsa

```
mkdir ~/easy-rsa
```

Create a symlink from the easyrsa script that the package installed into the ~/easy-rsa directory
* This tutorial adopts a symlink approach. As a result, any updates to the easy-rsa package will be automatically reflected in the PKI’s scripts.

```
ln -s /usr/share/easy-rsa/* ~/easy-rsa/
```

Ensure the directory’s owner is the non-root sudo user and restrict access to that user using chmod

```
sudo chown [name] ~/easy-rsa
chmod 700 ~/easy-rsa
```


### `Creating a PKI for OpenVPN`

Before the OpenVPN server’s private key and certificate can be created, there needs to be a local Public Key Infrastructure directory on the OpenVPN server. This directory will be used to manage the server and clients’ certificate requests instead of making them directly on the CA server.

To build a PKI directory on the OpenVPN server, it needs to populate a file called _vars_ with some default values. First, _cd_ into the _easy-rsa_ directory, then create and edit the _vars_ file using nano or a preferred text editor.

```
cd ~/easy-rsa
nano vars
```

Once the file is opened, paste in the following two lines
* These are the only two lines that are needed in this vars file on the OpenVPN server since it will not be used as a Certificate Authority. They will ensure that your private keys and certificate requests are configured to use modern Elliptic Curve Cryptography (ECC) to generate keys and secure signatures for clients and OpenVPN server.
* When a client and server attempt to establish a shared symmetric key, they can use Elliptic Curve algorithms to do their exchange. Using ECC for a key exchange is significantly faster than using plain Diffie-Hellman with the classic RSA algorithm since the numbers are much smaller and the computations are faster.

```
set_var EASYRSA_ALGO "ec"
set_var EASYRSA_DIGEST "sha512"
```

After the vars file, proceed with creating the PKI directory. To do so, run the easyrsa script with the _init-pki_ option. Although you already ran this command on the CA server as part of the prerequisites, it’s necessary to run it here because your OpenVPN server and CA server have separate PKI directories

```
./easyrsa init-pki
```



































