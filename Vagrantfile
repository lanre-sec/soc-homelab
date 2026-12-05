    Vagrant.configure("2") do |config|
    #M1 Core Firewall / Router
    config.vm.define "pfsense" do |pf|
    pf.vm.box = "local/pfsense"
    pf.vm.boot_timeout = 60
    pf.ssh.username = "admin"
    pf.ssh.insert_key = false
    pf.vm.synced_folder ".", "/vagrant", disabled: true

    # Internal networks (each line adds another VirtualBox NIC after Adapter 1)
    pf.vm.network "private_network", virtualbox__intnet: "LAN", ip: "192.168.50.1", auto_config: false
    pf.vm.network "private_network", virtualbox__intnet: "DMZ", ip: "192.168.20.1", auto_config: false
    pf.vm.network "private_network", virtualbox__intnet: "MNGT", ip: "192.168.10.1", auto_config: false
    pf.vm.network "private_network", virtualbox__intnet: "SOC", ip: "192.168.30.1", auto_config: false

    pf.vm.provider "virtualbox" do |vb|
      vb.gui = true
      vb.memory = 1024
      vb.cpus = 1
    end
  end
    
      #M2--Wazuh SIEM Config--
    config.vm.define "wazuh-manager" do |wazuh|
    wazuh.vm.box = "generic/ubuntu2204"
    wazuh.vm.network "private_network", virtualbox__intnet: "SOC", ip: "192.168.30.10", gateway: "192.168.30.1"
    wazuh.vm.network "forwarded_port", guest: 443, host: 9443
    wazuh.vm.network "forwarded_port", guest: 22, host: 2200, auto_correct: true, id: "ssh"
    
    wazuh.vm.provider "virtualbox" do |vb|
    vb.memory = 4096
    vb.cpus = 2
    end
    wazuh.vm.provision "shell", run: "always", inline: "ip route replace default via 192.168.30.1 dev eth1 metric 50"

    # wazuh.vm.provision "shell", inline: <<-SHELL
    # curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
    # sudo bash ./wazuh-install.sh -a -o
    # exit 0
    # SHELL
   end

  
#M3--Active Directory Config--
config.vm.define "dc01" do |dc|
    dc.vm.box = "gusztavvargadr/windows-server-2022-standard-core"
    dc.vm.network "private_network", virtualbox__intnet: "MNGT", ip: "192.168.10.20"
    dc.vm.communicator = "winrm"
    dc.winrm.transport = :negotiate
    dc.winrm.basic_auth_only = false

    dc.vm.provider "virtualbox" do |vb|
    vb.memory = "2048"
    vb.cpus = 2
    end
    dc.vm.provision "shell", privileged: true, inline: "Set-NetIPInterface -InterfaceAlias 'Ethernet 2' -InterfaceMetric 5; New-NetRoute -InterfaceAlias 'Ethernet 2' -DestinationPrefix 0.0.0.0/0 -NextHop 192.168.10.1"
  end
  



#M4--Windows Victim Config--
   config.vm.define "victim" do |victim|
    victim.vm.box = "gusztavvargadr/windows-10-22h2-enterprise"
    victim.vm.network "private_network", virtualbox__intnet: "LAN", ip: "192.168.50.30"
    victim.vm.communicator = "winrm"
    victim.vm.boot_timeout = 4200

        victim.vm.provider "virtualbox" do |vb|
        vb.gui = true
        vb.memory = "4048"
        vb.cpus = 2
    end
  victim.vm.provision "shell", privileged: true, inline: "Set-NetIPInterface -InterfaceAlias 'Ethernet 2' -InterfaceMetric 5; New-NetRoute -InterfaceAlias 'Ethernet 2' -DestinationPrefix 0.0.0.0/0 -NextHop 192.168.50.1"
  end
 


#M5--Juice Shop Website Config--
  config.vm.define "juice-shop" do |juice|
    juice.vm.box = "generic/ubuntu2204"
    juice.vm.network "private_network", virtualbox__intnet: "DMZ", ip: "192.168.20.40", gateway: "192.168.20.1"
    
    juice.vm.provider "virtualbox" do |vb|
      vb.gui = false   
      vb.name = "SOCLAB_juice-shop"
      vb.memory = "2048"    
      vb.cpus = 1
    end
    
    juice.vm.provision "shell", run: "always", inline: <<-SHELL
     ip route replace default via 192.168.20.1
    echo "nameserver 192.168.20.1" > /etc/resolv.conf
    SHELL

    juice.vm.provision "shell", inline: <<-SHELL
      sudo apt-get update
      sudo apt-get install -y docker.io
      sudo docker run -d -p 80:3000 bkimminich/juice-shop
    SHELL
  end



 #M6 -- Proxy Nginx Config 
  config.vm.define "proxy" do |proxy|
    proxy.vm.box = "ubuntu/focal64"
    proxy.vm.network "private_network", virtualbox__intnet: "DMZ", ip: "192.168.20.50", gateway: "192.168.20.1"
    
    proxy.vm.provider "virtualbox" do |vb|
      vb.gui = false
      vb.name = "SOCLAB_proxy"
      vb.memory = "1024"
      vb.cpus = 1
    end

    proxy.vm.provision "shell", run: "always", inline: <<-SHELL
      ip route replace default via 192.168.20.1
      echo "nameserver 192.168.20.1" > /etc/resolv.conf
    SHELL

    proxy.vm.provision "shell", inline: <<-SHELL
      sudo apt-get update
      sudo apt-get install -y nginx

      # Configure Nginx to pass traffic forward to the website's port
      sudo cat <<'EOF' > /etc/nginx/sites-available/default
server {
    listen 80;
    location / {
        proxy_pass http://192.168.20.40:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
EOF
      sudo systemctl restart nginx
    SHELL
  end


    #M7 Linux Attacker
  config.vm.define "attacker" do |attacker|
    attacker.vm.box = "kalilinux/rolling"
    attacker.vm.hostname = "attacker-box"

    attacker.vm.provider "virtualbox" do |vb|
      vb.gui = true
      vb.name = "SOCLAB_attacker"
      vb.memory = "4096"
      vb.cpus = 2
      vb.customize ["modifyvm", :id, "--natnet1", "10.0.9.0/24"]
      vb.customize ["modifyvm", :id, "--nic2", "natnetwork", "--nat-network2", "NatNetwork"]
    end

    attacker.vm.provision "shell", run: "always", inline: <<-SHELL
      nmcli -t -f NAME con show | grep -qx wan-nat || nmcli con add type ethernet con-name wan-nat ifname eth1
      nmcli con mod wan-nat connection.interface-name eth1 802-3-ethernet.mac-address "" ipv4.method manual ipv4.addresses 10.0.2.50/24 ipv4.gateway "" ipv4.routes "" ipv6.method link-local connection.autoconnect yes connection.autoconnect-priority 100
      nmcli con up wan-nat
    SHELL
  end

#M7&8 --- SOC Docker Host (Management Subnet) ---
config.vm.define "soc-docker-host" do |docker_host|
docker_host.vm.box = "ubuntu/jammy64"
docker_host.vm.hostname = "soc-docker-host"
docker_host.vm.provider "virtualbox" do |vb|
vb.memory = "8192"
vb.cpus = 2
end

# Attach to your Management internal network switch
docker_host.vm.network "private_network", virtualbox__intnet: "SOC", ip: "192.168.30.11", gateway: "192.168.30.1"
docker_host.vm.network "forwarded_port", guest: 9000, host: 9001, auto_correct: true
docker_host.vm.network "forwarded_port", guest: 3001, host: 3001, auto_correct: true
docker_host.vm.network "forwarded_port", guest: 3443, host: 3443, auto_correct: true
docker_host.vm.network "forwarded_port", guest: 5001, host: 5001, auto_correct: true
docker_host.vm.provision "shell", run: "always", inline: <<-SHELL
rm -f /etc/netplan/60-mngt-gateway.yaml
cat > /etc/netplan/60-mngt-gateway.yaml <<EOF
network:
  version: 2
  ethernets:
    enp0s8:
      routes:
        - to: 0.0.0.0/0
          via: 192.168.30.1
          metric: 50
EOF
chmod 600 /etc/netplan/60-mngt-gateway.yaml
netplan apply
SHELL
# 1. Install Native Docker Engine & Compose
docker_host.vm.provision "shell", inline: <<-SHELL
apt-get update && apt-get install -y ca-certificates curl gnupg
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
apt-get update && apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
usermod -aG docker vagrant
SHELL

# Ensure virtual memory limits are set for Elasticsearch
docker_host.vm.provision "shell", inline: <<-SHELL
sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" >> /etc/sysctl.conf
SHELL

docker_host.vm.provision "shell", inline: "mkdir -p /home/vagrant/soc-stack && cp /vagrant/docker-compose.yml /vagrant/application.conf /home/vagrant/soc-stack/ && cd /home/vagrant/soc-stack && docker compose up -d"

end
end 