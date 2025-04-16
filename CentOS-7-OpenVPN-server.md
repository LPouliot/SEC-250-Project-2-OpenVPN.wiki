My jump was on a Centos 7, so this is the documentation for installing an OpenVPN server on Centos 7

To start with, I needed to create a blanket allow-all rule on the DMZ-to-WAN firewall to allow Jump to download and install updates and packages

<img width="622" alt="Screenshot 2025-04-14 at 12 06 50 PM" src="https://github.com/user-attachments/assets/4ad1285e-bc70-45c1-b815-05b8c2415b1d" />

I followed this tutorial, but I will also document everything I do: https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-an-openvpn-server-on-centos-7

## Step 1: Installing OpenVPN

Update jump and install OpenVPM
- `sudo yum update -y`
- `sudo yum install epel-release -y`
- `sudo yum update -y`
- `sudo yum install -y openvpn wget`

Download easy-rsa with wget and extract the file
- `wget -O /tmp/easyrsa https://github.com/OpenVPN/easy-rsa-old/archive/2.3.3.tar.gz`
- `tar xfz /tmp/easyrsa`

Make a new directory for easy rsa: `sudo mkdir /etc/openvpn/easy-rsa`
 - Copy the extracted files: `sudo cp -rf easy-rsa-old-2.3.3/easy-rsa/2.0/* /etc/openvpn/easy-rsa`
 - Change ownership of the directory to your privledged non-root user: `sudo chown echadbourne /etc/openvpn/easy-rsa`

## Configuring OpenVPN

Getting the sample config file to the right spot:
 - `sudo cp /usr/share/doc/openvpn-2.4.12/sample/sample-config-files/server.conf /etc/openvpn`

Edit the config file: `sudo nano /etc/openvpn/server.conf`

In the sample config, set the DNS server to the edge firewall:
 - `push "dhcp-option DNS 172.16.150.2"` - I might need to change this later as I don't know if this is the correct address

Set up the DNS server forwarding, and uncomment this to redirect traffic through openvpn server

```
push "redirect-gateway def1 bypass-dhcp"
push "dhcp-option DNS 172.16.150.2" # I might need to change this later as I don't know if this is the correct address 
```

Uncomment these lines to run the openvpn server as user and group nobody (which is needed on linux servers) and direct the vpn to use a subnet. Addresses for the subnet can be configured below the topology option:

```
user nobody
group nobody
topology subnet
```

Add this line to direct the server to make sure client certificates are truly coming from a client
 - `remote-cert-eku "TLS Web Client Authentication"`

Finally, point the server towards an authentication key. Comment the first line, then add the second one below that:
```
;tls-auth ta.key 0
tls-crypt jump.tlsauth
```

## Generating keys and certificates

Easy-rsa includes a bunch of scripts to help with this. Make a directory for the keys to be in, then open the `vars` file to enter the default variables for certificates
```
sudo mkdir /etc/openvpn/easy-rsa/keys
sudo nano /etc/openvpn/easy-rsa/vars
```

The two most important variables are as follows:

```
KEY_CN: Here, enter the domain or subdomain that resolves to your server.
KEY_NAME: You should enter server here. If you enter something else, you would also have to update the configuration files that reference server.key and server.crt.
```

Save and close the file

Move into the easy-rsa directory and source in the variables you set in `vars`

```
cd /etc/openvpn/easy-rsa
source ./vars
```

Run `./clean-all` to clean old keys and certificates, then run `./build-ca` to build a ca. Then you can create a key and certificate with `./build-key-server server`. Finally generate a Diffie-Helman key exchange file with `./build-dh`

Once the key is finished generating, copy the server keys and certificates from `keys` to `openvpn`

```
cd /etc/openvpn/easy-rsa/keys
sudo cp dh2048.pem ca.crt server.crt server.key /etc/openvpn
```
Now, build another key for traveler, the client

```
cd /etc/openvpn/easy-rsa
./build-key traveler
```

Finally, remove the version from the openssl configuration file, as not doing so can result in an error where openssl cannot detect its version

```
cp /etc/openvpn/easy-rsa/openssl-1.0.0.cnf /etc/openvpn/easy-rsa/openssl.cnf
```

## Firewall on Jump

<img width="688" alt="Screenshot 2025-04-14 at 1 34 53 PM" src="https://github.com/user-attachments/assets/03bf6ce1-dc03-45fd-925d-0236f9b94b54" />

sudo firewall-cmd --zone=public --add-service openvpn
sudo firewall-cmd --zone=public --add-service openvpn --permanent

Check the services in that zone
 - `sudo firewall-cmd --list-services --zone=public`
