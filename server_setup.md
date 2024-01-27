# Server Setup

### UFW
```bash
sudo apt install ufw 
sudo ufw limit in on eth0 from any to any port 22 proto tcp comment "ssh"
sudo ufw allow in on eth0 from any to any port 80 proto tcp comment "http"
sudo ufw allow in on eth0 from any to any port 443 proto tcp comment "https"
sudo ufw enable
sudo systemctl enable ufw 
sudo ufw status

