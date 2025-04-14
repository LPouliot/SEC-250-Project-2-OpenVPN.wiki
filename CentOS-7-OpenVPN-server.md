My jump was on a Centos 7, so this is the documentation for installing an OpenVPN server on Centos 7

To start with, I needed to create a blanket allow-all rule on the DMZ-to-WAN firewall to allow Jump to download and install updates and packages

<img width="622" alt="Screenshot 2025-04-14 at 12 06 50 PM" src="https://github.com/user-attachments/assets/4ad1285e-bc70-45c1-b815-05b8c2415b1d" />

I followed this tutorial, but I will also document everything I do: https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-an-openvpn-server-on-centos-7

Getting the sample config file to the right spot:
 - `sudo cp /usr/share/doc/openvpn-2.4.12/sample/sample-config-files/server.conf /etc/openvpn`

In the sample config, set the DNS server to the edge firewall:
 - `push "dhcp-option DNS 172.16.150.2"` - I might need to change this later as I don't know if this is the correct address

## Firewall on Jump

<img width="688" alt="Screenshot 2025-04-14 at 1 34 53 PM" src="https://github.com/user-attachments/assets/03bf6ce1-dc03-45fd-925d-0236f9b94b54" />

sudo firewall-cmd --zone=public --add-service openvpn
sudo firewall-cmd --zone=public --add-service openvpn --permanent

Check the services in that zone
 - `sudo firewall-cmd --list-services --zone=public`
