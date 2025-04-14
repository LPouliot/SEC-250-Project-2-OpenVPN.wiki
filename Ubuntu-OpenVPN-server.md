# [Set Up and Configure an OpenVPN Server on Jump (Ubuntu 22.04)](https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-an-openvpn-server-on-ubuntu-22-04)

## Create Snapshots First!!

## Set Up and Configure a Certificate Authority On Mgmt01 (Ubuntu 22.04)

A Certificate Authority (CA) is an entity responsible for issuing digital certificates to verify identities on the internet.

Building a private Certificate Authority will enable configuring, testing, and running programs that require encrypted connections between a client and a server. Private CA  can issue certificates for users, servers, or individual programs and services within the infrastructure.

Install the easy-rsa set of scripts on the CA Server. easy-rsa is a Certificate Authority management tool that will be used to generate a private key and public root certificate, which will then be used to sign requests from clients and servers that will rely on the CA.

```
sudo apt update
sudo apt install easy-rsa
```

### `Preparing a Public Key Infrastructure Directory`

It is time to create a skeleton Public Key Infrastructure (PKI) on the CA Server. Ensure login is the non-root user and create an easy-rsa directory. **Do not use sudo to run** any of the following commands since the normal user should manage and interact with the CA without elevated privileges.

```
mkdir ~/easy-rsa
```

This will create a new directory called easy-rsa in the home folder. Use this directory to create symbolic links pointing to the easy-rsa package files. These files are located in the /usr/share/easy-rsa folder on the CA Server.
* Create the symlinks with the ln command

```
ln -s /usr/share/easy-rsa/* ~/easy-rsa/
```

To restrict access to the new PKI directory, ensure that only the owner can access it using the chmod command

```
chmod 700 /home/[user]/easy-rsa
```

Initialize the PKI inside the easy-rsa directory:

```
cd ~/easy-rsa
./easyrsa init-pki
```

What should pop up once that is done:

![image](https://github.com/user-attachments/assets/6501c71d-1c52-4e33-81c5-80a1098f0f75)

### `Creating a Certificate Authority`

Before creating the CA’s private key and certificate, create and populate a file called vars with some default values. First, cd into the easy-rsa directory, then create and edit the vars file with nano or a preferred text editor

```
cd ~/easy-rsa
nano vars
```

Paste in the following lines and edit each highlighted value to reflect organization info. The important part here is to ensure that none of the values are blank

```
~/easy-rsa/vars
set_var EASYRSA_REQ_COUNTRY    "US"
set_var EASYRSA_REQ_PROVINCE   "Vermont"
set_var EASYRSA_REQ_CITY       "Burlington"
set_var EASYRSA_REQ_ORG        "Lab9.2"
set_var EASYRSA_REQ_EMAIL      "[Email]"
set_var EASYRSA_REQ_OU         "Community"
set_var EASYRSA_ALGO           "ec"
set_var EASYRSA_DIGEST         "sha512"
```

To create the root public and private key pair for the Certificate Authority, run the ./easy-rsa command again, this time with the build-ca option
* Include the nopass to avoid being prompted for a password every time 

A question will pop up to confirm the Common Name (CN) for the CA. The CN is the name used to refer to this machine in the context of the Certificate Authority. Any string of characters can be entered for the CA’s Common Name but for simplicity’s sake, press ENTER to accept the default name.

```
./easyrsa build-ca nopass
```

Output of the command

![image](https://github.com/user-attachments/assets/cc56e56c-7720-4ca5-8d76-e4f9e23aea02)

There are two important files — ~/easy-rsa/pki/ca.crt and ~/easy-rsa/pki/private/ca.key — which make up the public and private components of a Certificate Authority
* ca.crt is the CA’s public certificate file. Users, servers, and clients will use this certificate to verify that they are part of the same web of trust. 
* ca.key is the private key that the CA uses to sign certificates for servers and clients.


***

## `On Edge VM`

## Installing OpenVPN on Jump 

Create a blanket allow-all rule on the LAN-to-WAN firewall to allow Jump to download and install updates and packages

```
set firewall name LAN-to-WAN rule 999 action accept
set firewall name LAN-to-WAN rule 999 description "Blanket allow all to allow installation"
set firewall name LAN-to-WAN rule 999 source address [Jump IP]
```

![image](https://github.com/user-attachments/assets/136ad32a-c503-4f28-ba98-5212b28a3153)

## `On Jump VM`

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



































