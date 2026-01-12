#Labo 5 : SNMP

date : 5/12/2025

group 3

Participating students : Pierrard Marie, Macedon Raisa, SCHOONYANS Ann-Lore

## Prerequired

Working Cluster
VM on Debian 

<img width="1254" height="234" alt="image" src="https://github.com/user-attachments/assets/db0bf9a4-41ad-48da-ba3f-d39b6e307a51" />

<img width="768" height="424" alt="image" src="https://github.com/user-attachments/assets/8a7737d3-3ade-4765-aaed-95bed33b06a8" />

### DEBIAN config 
```bash
ip 10.3.0.53/24 -> DHCP
gateway 10.3.0.254
DNS 10.3.0.254
domain lab.ephec-ti.be

user test, pswd test, rootPswd test
```

<img width="1408" height="431" alt="image" src="https://github.com/user-attachments/assets/ab2440bb-13c5-43cb-b280-629efc69c44a" />

### LibreNMS

It needs un web server, database, PHP and SNMP mainly. We will use dokcer to launch all the services including lebrianms

```bash
apt update
apt install docker.io docker-compose

cd /opt
git clone https://github.com/librenms/docker.git librenms-docker

cd /opt/librenms-docker/examples/compose
docker-compose up -d
```

Now you can access it through the web interface, finish installation and log in.


<img width="1071" height="866" alt="image" src="https://github.com/user-attachments/assets/16dca226-3c01-4225-83ff-6e6b3e6a975d" />

In case the site show "419 page expired" you have to generate a security key. Restart the browser to get rid of the cookies.

```bash
docker exec --user librenms -it librenms php artisan key:generate
Then choose YES on the instruction.

docker exec --user librenms -it librenms php artisan config:clear
docker exec --user librenms -it librenms php artisan cache:clear
```
<img width="275" height="165" alt="image" src="https://github.com/user-attachments/assets/13de809a-9c3a-4d2d-b52c-6ca33c436651" />

## Windows server monitoring 

on the first Windows server, we will add SNMP features so it can allow communication with the Monitor.

<img width="574" height="542" alt="image" src="https://github.com/user-attachments/assets/fc28c788-45a7-4803-b878-aaea8a8dfdd1" />


# Problems encountered

### Debian installations 

As we wanted to install Debian , the mirror image is not founded which unables us to continue the lab...

<img width="1486" height="390" alt="image" src="https://github.com/user-attachments/assets/a9ae8798-a6ce-4b4d-a65a-dbe340274f97" />

We thought it was be cause of a misconfiguration of the lan but it still didn't change anything.
 
<img width="482" height="236" alt="image" src="https://github.com/user-attachments/assets/37329b20-a19b-4162-b351-aff81d44efb4" />

The bridge must have been on vmNet to access inetrnet, not on migration


### Debian updating
As we can see, the network is well configured as we have an IP provided by DHCP.
<img width="1927" height="270" alt="image" src="https://github.com/user-attachments/assets/6c09f3a5-039e-480f-8bc3-519bfc4d9b5e" />

By trying to diagnose the problem, it seems that the WAN has no internet access.

<img width="1072" height="952" alt="image" src="https://github.com/user-attachments/assets/4af6c2b4-281e-4368-ab8d-9cd52ea4ab37" />

In the was config we see an type mistake , the gateway was not good.

<img width="1588" height="372" alt="image" src="https://github.com/user-attachments/assets/f971ca43-5527-4f05-99c1-529fe8d9e11d" />

By changing to the right one, we see now that the WAN can ping . So is our VM.
 
<img width="967" height="355" alt="image" src="https://github.com/user-attachments/assets/ad5859be-9515-43ab-bc61-9fcfd0758110" />

<img width="854" height="317" alt="image" src="https://github.com/user-attachments/assets/7c4543a6-e281-4e4d-acfb-3413b021bd62" />

The update is working base on this sources change in `/etc/apt/sources.list`. Update made with `apt-get update`

<img width="979" height="261" alt="image" src="https://github.com/user-attachments/assets/c2d5f4ce-b9ed-44b2-9e98-441dd9011168" />


