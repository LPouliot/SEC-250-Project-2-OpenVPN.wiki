# [Set Up and Configure an OpenVPN Server on Jump (Ubuntu 22.04)](https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-an-openvpn-server-on-ubuntu-22-04)

## Create Snapshots First!!

## Set Up and Configure a Certificate Authority (Ubuntu 22.04)

## `On Mgmt01 VM`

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

Create a blanket allow-all rule on the LAN-to-WAN firewall to allow Jump to download and install updates and packages

```
set firewall name LAN-to-WAN rule 999 action accept
set firewall name LAN-to-WAN rule 999 description "Blanket allow all to allow installation"
set firewall name LAN-to-WAN rule 999 source address [Jump IP]
```

![image](https://github.com/user-attachments/assets/136ad32a-c503-4f28-ba98-5212b28a3153)

## `On Jump VM`

## Installing OpenVPN on Jump 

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
* This adopts a symlink approach. As a result, any updates to the easy-rsa package will be automatically reflected in the PKI’s scripts.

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

After the vars file, proceed with creating the PKI directory. To do so, run the easyrsa script with the _init-pki_ option. This command was already run on the CA server as part of the prerequisites, it’s necessary to run it here because the OpenVPN server and CA server have separate PKI directories

```
./easyrsa init-pki
```

What should be seen after the command

![image](https://github.com/user-attachments/assets/699978fc-e05e-4e56-8948-743d3ede5942)

There is no need to create a Certificate Authority. The CA server is solely responsible for validating and signing certificates. The PKI on the VPN server is only used as a convenient and centralized place to store certificate requests and public certificates.

### `Creating an OpenVPN Server Certificate Request and Private Key`

The OpenVPN server has all the prerequisites installed, the next step is to generate a private key and Certificate Signing Request (CSR) on the OpenVPN server. After that, the request is sent over to the CA to be signed, creating the required certificate. Then, transfer it back to the OpenVPN server and install it for the server to use.

Navigate to the ~/easy-rsa directory on  the OpenVPN Server

```
cd ~/easy-rsa
```

Call the easyrsa with the gen-req option followed by a Common Name (CN) for the machine.

```
./easyrsa gen-req server nopass
```

Output 

![image](https://github.com/user-attachments/assets/e65a2b1b-494a-4748-b95e-7888d5bc2d05)

This will create a private key for the server and a certificate request file called server.req. Copy the server key to the /etc/openvpn/server directory

```
sudo cp /home/[user]/easy-rsa/pki/private/server.key /etc/openvpn/server/
```

### `Signing the OpenVPN Server’s Certificate Request`

The CA server needs to know about the server certificate and validate it. Once the CA validates and relays the certificate back to the OpenVPN server, clients that trust the CA will be able to trust the OpenVPN server as well.

On the OpenVPN server, use the SCP method to copy the server.req certificate request to the CA server for signing:

```
scp /home/[user]/easy-rsa/pki/reqs/server.req [user]@[mgmt01-IP]:/tmp
```

## `On Mgmt01 VM`

cd to the ~/easy-rsa directory where the PK was created, and then import the certificate request using the easyrsa script

```
cd ~/easy-rsa
./easyrsa import-req /tmp/server.req server
```

Output 

![image](https://github.com/user-attachments/assets/12460354-a083-4b82-8b6a-9cf05ca352ff)

Sign the request by running the easyrsa script with the sign-req option, followed by the request type and the Common Name. Be sure to use the server request type.

```
./easyrsa sign-req server server
```

There is a prompt to verify that the request comes from a trusted source. Type yes then press ENTER to confirm

![image](https://github.com/user-attachments/assets/0cd9a2fb-829c-4e29-9528-a8927a00d282)

As a result, there should be a signed OpenVPN server’s certificate request using the CA server’s private key. The resulting server.crt file contains the OpenVPN server’s public encryption key, as well as a signature from the CA server.


To finish configuring the certificates, copy the server.crt and ca.crt files from the CA server to the OpenVPN server

```
scp pki/issued/server.crt [user]@[Jump IP]:/tmp
scp pki/ca.crt [user]@[Jump IP]:/tmp
```

## `On Jump VM`

Copy the files from /tmp to /etc/openvpn/server

```
sudo cp /tmp/{server.crt,ca.crt} /etc/openvpn/server
```

### `Configuring OpenVPN Cryptographic Material`

For an additional layer of security, add an extra shared secret key that the server and all clients will use with OpenVPN’s tls-crypt directive. This option is used to obfuscate the TLS certificate that is used when a server and client connect to each other initially. It is also used by the OpenVPN server to perform quick checks on incoming packets.

To generate the tls-crypt pre-shared key, run the following on the OpenVPN server in the ~/easy-rsa directory

```
cd ~/easy-rsa
openvpn --genkey --secret ta.key
```

The result will be a file called ta.key. Copy it to the /etc/openvpn/server/ directory

```
sudo cp ta.key /etc/openvpn/server
```

### `Generating a Client Certificate and Key Pair`

Generate a single client key and certificate pair for this guide. If there is more than one client, repeat this process for each one. There will need to pass a unique name value to the script for every client. The first certificate/key pair is referred to as _client1_.

Create a directory structure within the home directory to store the client certificate and key files.

```
mkdir -p ~/client-configs/keys
```

lock down its permissions now as a security measure

```
chmod -R 700 ~/client-configs
```

Navigate back to the EasyRSA directory and run the easyrsa script with the gen-req and nopass options, along with the common name for the client

```
cd ~/easy-rsa
./easyrsa gen-req client1 nopass
```

Press ENTER to confirm the common name. Then, copy the client1.key file to the ~/client-configs/keys/ directory.

```
cp pki/private/client1.key ~/client-configs/keys/
```

Transfer the client1.req file to the CA Server using a secure method

```
scp pki/reqs/client1.req [user]@[mgmt01-IP]:/tmp
```

## `On MGMT01 VM`

Navigate to the EasyRSA directory and import the certificate request

```
cd ~/easy-rsa
./easyrsa import-req /tmp/client1.req client1
```

Output

![image](https://github.com/user-attachments/assets/0ee3a240-9370-4cb5-9c53-03908133f74b)

Sign the request the same way as the server, be sure to specify the client request type instead.
* Make sure to say yes when asked for the confirmation

```
./easyrsa sign-req client client1
```

Output 

![image](https://github.com/user-attachments/assets/714865ab-aa6c-4b25-a9a9-b3b6798d9559)

This will create a client certificate file named client1.crt. Transfer this file back to the server

```
scp pki/issued/client1.crt [user]@[Jump IP]:/tmp
```

## `On Jump VM`

Copy the client certificate to the ~/client-configs/keys/ directory

```
cp /tmp/client1.crt ~/client-configs/keys/
```

Copy the ca.crt and ta.key files to the ~/client-configs/keys/ directory as well, and set the appropriate permissions for the sudo user

```
cp ~/easy-rsa/ta.key ~/client-configs/keys/
sudo cp /etc/openvpn/server/ca.crt ~/client-configs/keys/
sudo chown [user].[user] ~/client-configs/keys/*
```

### `Configuring OpenVPN`

Copy the sample server.conf file as a starting point for the configuration file:

```
sudo cp /usr/share/doc/openvpn/examples/sample-config-files/server.conf /etc/openvpn/server/
```

Open the new file

```
sudo nano /etc/openvpn/server/server.conf
```

Find the HMAC section of the configuration by searching for the tls-auth directive. This line will be enabled by default. Comment it out by adding a ; to the beginning of the line. Then add a new line after it containing the value tls-crypt ta.key only

![image](https://github.com/user-attachments/assets/25b9cca9-7b94-44a2-8d9d-56761ac9ab58)

Find the section on cryptographic ciphers by looking for the cipher lines. The default value is set to AES-256-CBC, however, the AES-256-GCM cipher offers a better level of encryption, performance, and is well supported in up-to-date OpenVPN clients. Comment out the default value by adding a ; sign to the beginning of this line, and then add another line after it containing the updated value of AES-256-GCM
* Right under the added line, add an auth directive to select the HMAC message digest algorithm.

![image](https://github.com/user-attachments/assets/5802c8d6-a3a6-4b13-ae2a-f7992adec2e5)

Find the line containing a dh directive, which defines Diffie-Hellman parameters. Since the certificates are configured to use Elliptic Curve Cryptography, there is no need for a Diffie-Hellman seed file. Comment out the existing line that looks like dh dh2048.pem or dh dh.pem. The filename for the Diffie-Hellman key may be different than what is listed in the example server configuration file. Then add a line after it with the contents dh none

![image](https://github.com/user-attachments/assets/03ae307b-9cca-45f0-91cb-0d15da34d4c7)

OpenVPN should run with no privileges once it has started, to run with a user nobody and group nogroup. To enable this, find and uncomment the user nobody and group nogroup lines by removing the ; sign from the beginning of each line

![image](https://github.com/user-attachments/assets/22095262-b5cd-471a-813f-e6412e3c87d7)

OpenVPN server uses port 1194 and the UDP protocol to accept client connections. To change the UDP protocol, find the proto line below the port line and change the protocol from udp to tcp.

![image](https://github.com/user-attachments/assets/e7309dd1-46ef-40ac-8183-aa31301a4b40)

Now change the explicit-exit-notify directive’s value from 1 to 0, as this directive is only used by UDP. Find the explicit-exit-notify line at the end of the file and change the value to 0.

![image](https://github.com/user-attachments/assets/f6b9c50b-2dd2-4e6d-ba6b-849f5b9c5d05)

### `Adjusting the OpenVPN Server Networking Configuration`

The server’s networking configuration needs to be changed so that OpenVPN can correctly route traffic through the VPN. The first of these is IP forwarding, for determining where IP traffic should be routed. This is essential to the VPN functionality that the server will provide.

To adjust the OpenVPN server’s default IP forwarding setting, open the /etc/sysctl.conf file

```
sudo nano /etc/sysctl.conf
```

Add the following line at the bottom of the file

```
net.ipv4.ip_forward = 1
```

Save and close the file


```
sudo sysctl -w net.ipv4.ip_forward=1
```


With this, the OpenVPN server will be able to forward incoming traffic from one ethernet device to another, makes sure the server can direct traffic from clients that connect on the virtual VPN interface out over its other physical ethernet devices, and will route all web traffic from the client via the server’s IP address, and the client’s public IP address will effectively be hidden.


## `On edge VM`

### `Firewall Configuration`

```
set firewall name LAN-to-WAN rule 100 action accept
set firewall name LAN-to-WAN rule 100 description "Allow 1194/tcp from LAN to Traveler"
set firewall name LAN-to-WAN rule 100 destination port 1194
set firewall name LAN-to-WAN rule 100 destination address 10.0.17.2
set firewall name LAN-to-WAN rule 100 protocol tcp
```


```
set firewall name WAN-to-LAN rule 100 action accept
set firewall name WAN-to-LAN rule 100 description "Allow OpenVPN from Traveler to Jump"
set firewall name WAN-to-LAN rule 100 destination address 172.16.150.12
set firewall name WAN-to-LAN rule 100 destination port 1194
set firewall name WAN-to-LAN rule 100 protocol tcp
set firewall name WAN-to-LAN rule 100 source address 10.0.17.2
```



## `On the Jump VM`

### `Starting OpenVPN`

OpenVPN runs as a systemd service, so use systemctl to manage it. Configure OpenVPN to start up at boot to connect to the VPN at any time as long as the server is running.

To do this, enable the OpenVPN service by adding it to systemctl

```
cd

sudo systemctl -f enable openvpn-server@server.service
```

Then start the OpenVPN service

```
sudo systemctl start openvpn-server@server.service
```

Double check that the OpenVPN service is active

```
sudo systemctl status openvpn-server@server.service
```

***

## Troubleshooting 

I kept getting an error whenever I tried to run the openvpn-server@server.service 

![image](https://github.com/user-attachments/assets/cfb615cb-0d21-472a-a812-6d364cbe9beb)

So I used the command below to check the systemd’s detailed log

```
sudo journalctl -u openvpn-server@server.service -b
```

Through this, I located the problem. The OpenVPN couldn’t find the group nobody. Without being able to drop privileges correctly, OpenVPN bails out for security reasons.

![image](https://github.com/user-attachments/assets/e60e6de6-0b7b-4f0e-a181-2809c6cacd7e)

I had to change the server.conf file and change the nobody group 

```
user nobody
group nogroup
```

Then restart the service:

```
sudo systemctl restart openvpn-server@server

```

***

```
sudo systemctl status openvpn-server@server.service
```

![image](https://github.com/user-attachments/assets/b9c4a1ab-16cd-44a5-bcbc-807a58c10514)

### `Creating the Client Configuration Infrastructure`

Creating configuration files for OpenVPN clients can be somewhat involved, as every client must have its own config and each must align with the settings outlined in the server’s configuration file. First, create a “base” configuration file then build a script which will allow the generation of unique client config files, certificates, and keys as needed.

Create a new directory that will store client configuration files within the client-configs

```
mkdir -p ~/client-configs/files
```

Copy an example client configuration file into the client-configs directory to use as the base configuration

```
cp /usr/share/doc/openvpn/examples/sample-config-files/client.conf ~/client-configs/base.conf
```

Open this new file

```
nano ~/client-configs/base.conf
```

Locate the remote directive. This points the client to the OpenVPN server address, the public IP address of the OpenVPN server.

![image](https://github.com/user-attachments/assets/bdb3573d-7aa4-4eae-b395-f7775539a419)

Be sure that the protocol matches the value being used in the server configuration

![image](https://github.com/user-attachments/assets/f2205d66-c5f8-46d5-944f-14a79ce7d771)

Find the directives that set the ca, cert, and key. Comment out these directives

![image](https://github.com/user-attachments/assets/2be05c91-08b1-414c-8738-017a54efc3fc)

Comment out the tls-auth directive, as the add ta.key will be added directly into the client configuration file. The server is set up to use tls-crypt instead.

![image](https://github.com/user-attachments/assets/6eac1a0a-ff1f-487e-94b7-242f76fef1fe)

Mirror the cipher and auth settings that were set in the /etc/openvpn/server/server.conf file

![image](https://github.com/user-attachments/assets/b9b8f0a4-c01d-434a-b32c-3ad1643bc187)

Add the key-direction directive somewhere in the file. This must set this to “1” for the VPN to function correctly on the client machine

![image](https://github.com/user-attachments/assets/ca83e60d-d1c2-4c9b-b981-4df500b7a41f)

Add a few commented out lines to handle various methods that Linux based VPN clients will use for DNS resolution. Add two similar, but separate sets of commented out lines. 
* The first set is for clients that do not use systemd-resolved to manage DNS. These clients rely on the resolvconf utility to update DNS information for Linux clients.

![image](https://github.com/user-attachments/assets/33d2caa3-e36d-4b8e-b870-1bc77b2e18c7)

Now add another set of lines for clients that use systemd-resolved for DNS resolution

![image](https://github.com/user-attachments/assets/b551daa7-be2f-446a-ae33-66284136a981)

Save and close the file when you are finished.

Later, it will be determined how DNS resolution works on Linux clients and which section to uncomment.

Create a script that will compile the base configuration with the relevant certificate, key, and encryption files and then place the generated configuration in the ~/client-configs/files directory. Open a new file called make_config.sh within the ~/client-configs directory

```
nano ~/client-configs/make_config.sh
```

Add the following content

![image](https://github.com/user-attachments/assets/a23a3609-ff56-4f8b-a3dd-9346ac4306d9)

Save and close the file

Mark this file as executable

```
chmod 700 ~/client-configs/make_config.sh
```

This script will make a copy of the base.conf file, collect all the certificate and key files for the client, extract their contents, append them to the copy of the base configuration file, and export all of this content into a new client configuration file.
* Rather than having to manage the client’s configuration, certificate, and key files separately, all the required information is stored in one place.
* If there ever is a need to add a client in the future, run this script to quickly create a new config file and ensure that all the important information is stored in a single, easy-to-access location.
* * Will need to generate new keys and certificates for it before the script can be run


### `Generating Client Configurations`

Already created a client certificate and key named client1.crt and client1.key. With that, generate a config file for these credentials by moving into the ~/client-configs directory and running the recently made script at the end of the previous step

```
cd ~/client-configs
./make_config.sh client1
```

This will create a file named client1.ovpn in your ~/client-configs/files directory

```
ls ~/client-configs/files
```

Output

![image](https://github.com/user-attachments/assets/1db9aee3-92bd-4f7d-8cca-c3c4014800fc)

This file needs to be transferred to the device planned to use as the client.
* Which would be Traveler

## `On Traveler VM`

A dependable and secure method is to use SFTP (SSH file transfer protocol) or SCP (Secure Copy) on the backend. This will transport the client’s VPN authentication files over an encrypted connection.

Since powershell is being used, the command is going to look a little different

```
sftp [user]@[Jump IP]:client-configs/files/client1.ovpn C:\Users\[client user]\
```

Output

![image](https://github.com/user-attachments/assets/7006df1e-952d-41db-8258-9805d42ad7c8)

***

## Troubleshooting - Traveler will not sftp into Jump 

Will have to make a new firewall rule on 

### `EDGE VM`

```
set firewall name WAN-to-LAN rule 110 action accept
set firewall name WAN-to-LAN rule 110 description "Allow SSH from Traveler to Jump"
set firewall name WAN-to-LAN rule 110 destination address 172.16.150.12
set firewall name WAN-to-LAN rule 110 destination port 22
set firewall name WAN-to-LAN rule 110 protocol tcp
set firewall name WAN-to-LAN rule 110 source address 10.0.17.2
set firewall name WAN-to-LAN rule 110 state new enable
set firewall name WAN-to-LAN rule 110 state established enable
set firewall name WAN-to-LAN rule 110 state related enable
```

***

## `On Traveler VM`

### `Installing the Client Configuration`

The OpenVPN connection will have the name client1.ovpn. 

### Windows

Download the OpenVPN client application for Windows from [OpenVPN’s Downloads page](https://openvpn.net/index.php/open-source/downloads.html).
* Microsoft Windows Server 2019 (64-bit)


![image](https://github.com/user-attachments/assets/447fc996-4967-406d-9f46-e1d8c8173044)

![image](https://github.com/user-attachments/assets/f62c7da7-8288-4d7a-bc53-0ff210be49a8)


After installing OpenVPN, copy the .ovpn file to `C:\Program Files\OpenVPN\config`

```
Move-Item -Path "C:\Users\[client user]\client1.ovpn" -Destination "C:\Program Files\OpenVPN\config"
```

Now, start OpenVPNService to get it running

```
Get-Service OpenVPNService

Start-Service OpenVPNService
```

Adding the Client1 file 

![image](https://github.com/user-attachments/assets/b6cce04c-4b7f-4461-9aa4-1da67f14c94b)

![image](https://github.com/user-attachments/assets/f999d435-f3a9-4839-8c85-258f934aed71)

![image](https://github.com/user-attachments/assets/fe40540f-403b-497d-acae-72378a7c2392)

Then try and connect OpenVPN

![image](https://github.com/user-attachments/assets/51d45570-5a24-4337-bdf0-c5073a717005)


***

## Troubleshooting

![image](https://github.com/user-attachments/assets/226fa974-b494-4b30-8474-111ad335c535)

Keep getting an error `All TAP-Windows adapters on this system are currently in use`

Had to install TAP-Windows for OpenVPN 
* The Installation for tap 9.21.2 on powershell and placing it within the downloads folder

```
Invoke-WebRequest -Uri "https://swupdate.openvpn.org/community/releases/tap-windows-9.21.2.exe" -OutFile "C:\Users\[user]\Downloads\tap-windows-9.21.2.exe"
```

Then, to start the installer, go to \Users\[client user]\Downloads\
* Find tap-windows-9.21.2.exe
* Click on it to run Administrator before installing 

Then try and connect again 

![image](https://github.com/user-attachments/assets/36cd1c90-5c36-4685-a3c3-7f146fb0e070)

should now be green

![image](https://github.com/user-attachments/assets/b8ced458-b3ce-43c5-86a0-e85b4d8f0883)

***

### `Connecting`

Click the GUI and apply run as Administor 

Launching the OpenVPN client application only puts the applet in the system tray so that it can connect and disconnect the VPN as needed; it does not actually make the VPN connection.

Once OpenVPN is started, initiate a connection by going into the system tray applet and right-clicking on the OpenVPN applet icon. This opens the context menu. Select client1 at the top of the menu and choose Connect.

A status window will open showing the log output while the connection is established, and a message will show once the client is connected.

### `Disconnect`

Go into the system tray applet, right-click the OpenVPN applet icon, select the client profile and click Disconnect.


