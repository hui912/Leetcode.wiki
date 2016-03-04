    sudo aptitude update
    sudo aptitude install fail2ban
    sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
    sudo vim /etc/fail2ban/jail.local
    sudo service fail2ban restart
    sudo aptitude install ufw
    sudo vim /etc/default/ufw
    sudo ufw disable
    sudo ufw default deny incoming
    sudo ufw default deny outgoing
    sudo ufw allow ssh
    sudo ufw allow 53
    sudo ufw allow 443
    sudo ufw allow 4080
    sudo ufw allow 3000
    sudo ufw allow out 3000
    sudo ufw allow out 4080
    sudo ufw allow out 443
    sudo ufw allow out 53
    sudo ufw allow out 22
    sudo ufw allow out 80/udp
    sudo ufw status verbose
    sudo ufw enable
    sudo ufw status verbose
    sudo vim /etc/ssh/sshd_config
    sudo service fail2ban status
    sudo ufw status verbose
    sudo poweroff
    sudo bash
    sudo service fail2ban status
    sudo ufw status verbose
    sudo aptitude update
    sudo aptitude upgrade
    sudo aptitude autoclean

