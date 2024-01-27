# Server Setup

### UFW
```bash
sudo apt install ufw 

# allow ssh, http and https
sudo ufw limit in on eth0 from any to any port 22 proto tcp comment "ssh"
sudo ufw allow in on eth0 from any to any port 80 proto tcp comment "http"
sudo ufw allow in on eth0 from any to any port 443 proto tcp comment "https"

# This allows the prometheus container to access port 9100 on localhost for the node_exporter.
# 192.168.64.0/20 is the subnet of the docker network.
# For more info check https://superuser.com/a/1709175.
sudo ufw allow from 192.168.64.0/20 to any port 9100

sudo ufw enable
sudo systemctl enable ufw 
sudo ufw status

