# Демоэкзамен: шпаргалка по модулям

**Как пользоваться**

- Всё под root. Вставка в терминал: `Ctrl+Shift+V`.
- Один блок = одна вставка. После интерактивных команд (`adduser`, `vtysh`, `mysql`, `ssh`, `su`, `visudo`) сначала дождаться приглашения, потом вставлять следующий блок.
- ✍️ = правится руками.

**Содержание:** [Модуль 1](#модуль-1) · [Модуль 2](#модуль-2) · [Модуль 3](#модуль-3)

---

# МОДУЛЬ 1

## Задание 0. Подготовка (на всех ВМ)

Имя (на каждой машине своя строка):

**ISP**
```bash
hostnamectl set-hostname isp.au-team.irpo; exec bash
```
**HQ-RTR**
```bash
hostnamectl set-hostname hq-rtr.au-team.irpo; exec bash
```
**BR-RTR**
```bash
hostnamectl set-hostname br-rtr.au-team.irpo; exec bash
```
**BR-FW**
```bash
hostnamectl set-hostname br-fw.au-team.irpo; exec bash
```
**HQ-SRV**
```bash
hostnamectl set-hostname hq-srv.au-team.irpo; exec bash
```
**BR-SRV**
```bash
hostnamectl set-hostname br-srv.au-team.irpo; exec bash
```
**HQ-CLI**
```bash
hostnamectl set-hostname hq-cli.au-team.irpo; exec bash
```

Закомментировать первую строку репозиториев (все ВМ):
```bash
sed -i '1s/^/#/' /etc/apt/sources.list
```

DNS (**кроме HQ-CLI и ISP**):
```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

## Задание 1. Сеть, sysctl, nftables

### /etc/network/interfaces

**ISP**
```bash
cat > /etc/network/interfaces <<'EOF'
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto ens3
iface ens3 inet dhcp

auto ens4
iface ens4 inet static
  address 172.16.1.1/28

auto ens5
iface ens5 inet static
  address 172.16.2.1/28
  post-up nft -f /etc/nftables.conf
EOF
```

**HQ-RTR**
```bash
cat > /etc/network/interfaces <<'EOF'
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
  address 172.16.1.2/28
  gateway 172.16.1.1

auto ens4
iface ens4 inet static
  address 192.168.100.1/27

auto ens5
iface ens5 inet static
  address 192.168.200.1/28

auto ens6
iface ens6 inet static
  address 192.168.99.1/29
  post-up nft -f /etc/nftables.conf
  post-up ip link set gre0 up
  post-up ip link set hq-sw up
EOF
```

**BR-RTR**
```bash
cat > /etc/network/interfaces <<'EOF'
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
  address 172.16.2.2/28
  gateway 172.16.2.1

auto ens4
iface ens4 inet static
  address 172.16.10.1/30
  post-up nft -f /etc/nftables.conf
  post-up ip link set gre0 up
EOF
```

**BR-FW**
```bash
cat > /etc/network/interfaces <<'EOF'
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
  address 172.16.10.2/30
  gateway 172.16.10.1

auto ens4
iface ens4 inet static
  address 172.16.20.1/28
  post-up nft -f /etc/nftables.conf
EOF
```

**HQ-SRV**
```bash
cat > /etc/network/interfaces <<'EOF'
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
  address 192.168.100.2/27
  gateway 192.168.100.1
EOF
```

**BR-SRV**
```bash
cat > /etc/network/interfaces <<'EOF'
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
  address 172.16.20.2/28
  gateway 172.16.20.1
EOF
```

**HQ-CLI**
```bash
cat > /etc/network/interfaces <<'EOF'
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto ens3
iface ens3 inet dhcp
EOF
```

### IP forwarding (ISP, HQ-RTR, BR-RTR, BR-FW)
```bash
echo "net.ipv4.ip_forward=1" >> /etc/sysctl.d/sysctl.conf
sysctl --system
```

### nftables (ISP, HQ-RTR, BR-RTR, BR-FW)
```bash
cat >> /etc/nftables.conf <<'EOF'

table ip nat {
  chain postrouting {
    type nat hook postrouting priority 100; policy accept;
    meta l4proto { gre, ipip, ospf } counter return
    masquerade
  }
}
EOF
```
```bash
systemctl enable nftables
```

### Применить (все ВМ)
```bash
systemctl restart networking
ip -br a
```
Если нет интернета:
```bash
systemctl restart networking
systemctl restart NetworkManager
```
Совсем не помогает: `reboot`.

### Пакеты

**HQ-RTR**
```bash
apt update && apt install -y openvswitch-switch frr isc-dhcp-server openssh-server
```
**BR-RTR и BR-FW**
```bash
apt update && apt install -y frr openssh-server
```
**HQ-SRV**
```bash
apt update && apt install -y dnsmasq openssh-server
```
**BR-SRV**
```bash
apt update && apt install -y openssh-server
```

## Задание 2. Пользователи

### HQ-SRV и BR-SRV
Пароль `P@ssw0rd`:
```bash
adduser --uid 2027 sshuser
```
```bash
usermod -aG sudo sshuser
```
```bash
visudo
```
✍️ в самый конец:
```
sshuser ALL=(ALL:ALL) NOPASSWD:ALL
```

### HQ-RTR и BR-RTR
```bash
adduser net_admin
```
```bash
usermod -aG sudo net_admin
```
```bash
visudo
```
✍️ в самый конец:
```
net_admin ALL=(ALL:ALL) NOPASSWD:ALL
```

### Проверка
```bash
su - sshuser
```
```bash
sudo -i
```

### Если ошибся
```bash
pkill -9 -u sshuser
userdel -r sshuser
```
Если завис visudo: `pkill -9 visudo`, `pkill -9 nano`.

## Досрочно: домен на BR-SRV (чтобы импорт не ждать)

```bash
apt update && apt install -y samba samba-ad-dc samba-ad-provision smbclient winbind libnss-winbind krb5-user net-tools
```
В синих окнах: `AU-TEAM.IRPO`, `br-srv.au-team.irpo`, `br-srv.au-team.irpo`

```bash
timedatectl set-timezone Asia/Krasnoyarsk
wget http://192.168.227.92:8081/Additional.iso -O /root/Additional.iso
mkdir -p /mnt/add
mount -o loop /root/Additional.iso /mnt/add
```
```bash
mv /etc/samba/smb.conf /etc/samba/smb.conf.bak
systemctl disable --now smbd nmbd winbind
systemctl stop samba-ad-dc
```
Жать Enter до `Administrator password:` → `P@ssw0rd`
```bash
samba-tool domain provision --use-rfc2307 --interactive
```
```bash
cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
systemctl unmask samba-ad-dc
systemctl enable --now samba-ad-dc
```
```bash
samba-tool domain passwordsettings set --min-pwd-length=8 --account-lockout-threshold=5 --account-lockout-duration=0 --reset-account-lockout-after=30
```
```bash
samba-tool group add hq
samba-tool user create hquser1 P@ssw0rd
samba-tool user create hquser2 P@ssw0rd
samba-tool user create hquser3 P@ssw0rd
samba-tool user create hquser4 P@ssw0rd
samba-tool user create hquser5 P@ssw0rd
samba-tool group addmembers hq hquser1,hquser2,hquser3,hquser4,hquser5
```
```bash
cd /mnt/add
bash import.sh
```

## Задание 3. VLAN + OVS (HQ-RTR)

```bash
ovs-vsctl add-br hq-sw
ovs-vsctl add-port hq-sw ens4 tag=100
ovs-vsctl add-port hq-sw ens5 tag=200
ovs-vsctl add-port hq-sw ens6 tag=999
```
```bash
ovs-vsctl add-port hq-sw vlan100 tag=100 -- set interface vlan100 type=internal
ovs-vsctl add-port hq-sw vlan200 tag=200 -- set interface vlan200 type=internal
ovs-vsctl add-port hq-sw vlan999 tag=999 -- set interface vlan999 type=internal
```

Переписать interfaces (адреса переезжают на VLAN):
```bash
cat > /etc/network/interfaces <<'EOF'
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
  address 172.16.1.2/28
  gateway 172.16.1.1

auto ens4
iface ens4 inet manual

auto ens5
iface ens5 inet manual

auto ens6
iface ens6 inet manual

auto vlan100
iface vlan100 inet static
  address 192.168.100.1/27

auto vlan200
iface vlan200 inet static
  address 192.168.200.1/28

auto vlan999
iface vlan999 inet static
  address 192.168.99.1/29
  post-up nft -f /etc/nftables.conf
  post-up ip link set gre0 up
  post-up ip link set hq-sw up
EOF
```
```bash
systemctl restart networking
ip -br a
```
Если на ens4/5/6 остались адреса:
```bash
ip addr flush dev ens4
ip addr flush dev ens5
ip addr flush dev ens6
```

### Проверка
```bash
ovs-vsctl show
ping -c 3 192.168.100.2
```
С **HQ-SRV**:
```bash
ssh net_admin@192.168.99.1
```
(`ping 192.168.200.5` — уже после DHCP)

### Если ошибся
Не тот tag:
```bash
ovs-vsctl set port ens4 tag=100
```
Не тот порт или мост:
```bash
ovs-vsctl del-port hq-sw ens4
ovs-vsctl add-port hq-sw ens4 tag=100
```
Ошибка в имени коммутатора (удалить и заново):
```bash
ovs-vsctl del-br hq-sw
```

## Задание 4. GRE (HQ-RTR и BR-RTR)

✍️ `nmtui` → Добавить → Туннель IP:

| Поле | HQ-RTR | BR-RTR |
|---|---|---|
| Имя | gre | gre |
| Устройство | tun1 | tun1 |
| Режим | GRE | GRE |
| Родительский | ens3 | ens3 |
| Локальный IP | 172.16.1.2 | 172.16.2.2 |
| Удалённый IP | 172.16.2.2 | 172.16.1.2 |
| IPv4 (вручную) | 10.10.10.1/30 | 10.10.10.2/30 |

**Обязательно TTL, иначе OSPF не заработает:**
```bash
systemctl restart networking
nmcli connection modify gre ip-tunnel.ttl 64
nmcli connection down gre
nmcli connection up gre
ip link set tun1 up
```
Проверка: с HQ-RTR
```bash
ping -c 3 10.10.10.2
```
с BR-RTR
```bash
ping -c 3 10.10.10.1
```

## Задание 5. OSPF

**HQ-RTR, BR-RTR, BR-FW**
```bash
sed -i 's/ospfd=no/ospfd=yes/' /etc/frr/daemons
systemctl enable --now frr
systemctl restart frr
```
```bash
vtysh
```

**HQ-RTR** (внутри vtysh)
```
conf t
router ospf
router-id 1.1.1.1
passive-interface default
network 192.168.100.0/27 area 0
network 192.168.200.0/28 area 0
network 192.168.99.0/29 area 0
network 10.10.10.0/30 area 0
exit
interface tun1
no ip ospf passive
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
exit
exit
wr
exit
```

**BR-RTR** (внутри vtysh)
```
conf t
router ospf
router-id 2.2.2.2
passive-interface default
network 172.16.10.0/30 area 0
network 10.10.10.0/30 area 0
exit
interface tun1
no ip ospf passive
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
exit
interface ens4
no ip ospf passive
exit
exit
wr
exit
```

**BR-FW** (внутри vtysh)
```
conf t
router ospf
router-id 3.3.3.3
passive-interface default
network 172.16.10.0/30 area 0
redistribute connected
exit
interface ens3
no ip ospf passive
exit
exit
wr
exit
```

**HQ-RTR и BR-RTR** после настройки:
```bash
ip link set tun1 down && sleep 2 && ip link set tun1 up
```

### Проверка (обязательно, без этого Модуль 2 не заработает)
На всех трёх:
```bash
vtysh -c "show ip ospf neighbor"
```
**HQ-RTR**:
```bash
vtysh -c "show ip route 172.16.20.0/28"
```
Нет маршрута, `inactive` или не идёт пинг:
```bash
systemctl restart NetworkManager
sleep 3
systemctl restart frr
```
С **HQ-SRV** (и HQ-CLI после DHCP):
```bash
ping -c 3 172.16.20.2
```
С **BR-SRV**:
```bash
ping -c 3 192.168.100.2
```

## Задание 6. DHCP

### HQ-RTR
```bash
sed -i 's/INTERFACESv4=""/INTERFACESv4="vlan200"/' /etc/default/isc-dhcp-server
```
```bash
sed -i 's/^option domain-name .*/option domain-name "au-team.irpo";/' /etc/dhcp/dhcpd.conf
sed -i 's/^option domain-name-servers.*/option domain-name-servers 192.168.100.2;/' /etc/dhcp/dhcpd.conf
sed -i 's/^#authoritative;/authoritative;/' /etc/dhcp/dhcpd.conf
```
```bash
cat >> /etc/dhcp/dhcpd.conf <<'EOF'

subnet 192.168.200.0 netmask 255.255.255.240 {
  range 192.168.200.2 192.168.200.14;
  option routers 192.168.200.1;
}

host hq-cli {
  option dhcp-client-identifier "hq-cli";
  fixed-address 192.168.200.5;
}
EOF
```
```bash
systemctl restart isc-dhcp-server
```

### HQ-CLI
Если apt не находит репозитории (DNS ещё не настроен):
```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
```bash
apt update && apt install -y isc-dhcp-client openssh-server
```
```bash
echo 'send dhcp-client-identifier "hq-cli";' >> /etc/dhcp/dhclient.conf
```
✍️ `nmtui` → удалить интерфейс.
```bash
systemctl restart networking
ip -br a
```
Должен быть `192.168.200.5`. Если нет, на **HQ-RTR** `systemctl restart isc-dhcp-server` и повторить.

## Задание 7. SSH (HQ-SRV и BR-SRV)

```bash
cat >> /etc/ssh/sshd_config <<'EOF'

Port 2027
AllowUsers sshuser
MaxAuthTries 2
Banner /etc/ssh_banner
EOF
```
```bash
echo "Authorized access only" > /etc/ssh_banner
systemctl restart ssh
```
Проверка с **HQ-CLI**:
```bash
ssh sshuser@192.168.100.2 -p 2027
```

## Задание 8. DNS (HQ-SRV)

```bash
cat >> /etc/dnsmasq.conf <<'EOF'

interface=ens3
server=8.8.8.8
domain=au-team.irpo
listen-address=192.168.100.2
no-resolv
no-hosts
server=/au-team.irpo/172.16.20.2

address=/hq-rtr.au-team.irpo/192.168.100.1
address=/hq-srv.au-team.irpo/192.168.100.2
address=/hq-cli.au-team.irpo/192.168.200.5
address=/br-rtr.au-team.irpo/172.16.10.1
address=/br-fw.au-team.irpo/172.16.20.1
address=/br-srv.au-team.irpo/172.16.20.2
address=/docker.au-team.irpo/172.16.2.1
address=/web.au-team.irpo/172.16.1.1

ptr-record=2.100.168.192.in-addr.arpa,hq-srv.au-team.irpo
ptr-record=2.20.16.172.in-addr.arpa,br-srv.au-team.irpo
EOF
```
```bash
dnsmasq --test
```
```bash
echo "nameserver 127.0.0.1" > /etc/resolv.conf
systemctl restart dnsmasq
```
**HQ-RTR, BR-RTR, BR-FW, BR-SRV**
```bash
echo "nameserver 192.168.100.2" > /etc/resolv.conf
```
Проверка (со всех узлов):
```bash
ping -c 3 hq-srv.au-team.irpo
```

## Задание 9. Часовой пояс (все)
```bash
timedatectl set-timezone Asia/Krasnoyarsk
```

---

# МОДУЛЬ 2

## Задание 0. Подготовка

**ISP**
```bash
apt update && apt install -y chrony nginx apache2-utils
```
**HQ-RTR и BR-RTR**
```bash
apt install -y chrony
```
**HQ-CLI** (сначала вернуть DNS)
```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
```bash
apt install -y chrony realmd sssd sssd-tools libnss-sss libpam-sss adcli packagekit krb5-user samba-common nfs-common winbind libnss-winbind
```
В синих окнах: `AU-TEAM.IRPO`, `br-srv.au-team.irpo`, `br-srv.au-team.irpo`

**BR-SRV**
```bash
apt install -y chrony ansible sshpass docker.io docker-compose
```
**HQ-SRV**
```bash
apt install -y chrony nfs-kernel-server apache2 mariadb-server mariadb-client php8.4 php8.4-mysql atop fail2ban cups
```

### Образ (HQ-SRV)
```bash
wget http://192.168.227.92:8081/Additional.iso -O /root/Additional.iso
mkdir -p /mnt/add
mount -o loop /root/Additional.iso /mnt/add
```

### Критический шаг: DNS клиентам — BR-SRV (HQ-RTR)
```bash
sed -i 's/domain-name-servers 192.168.100.2/domain-name-servers 172.16.20.2/' /etc/dhcp/dhcpd.conf
systemctl restart isc-dhcp-server
```
**HQ-CLI**
```bash
systemctl restart networking
```

## Задание 1. Samba DC

**HQ-CLI** (пароль `P@ssw0rd`)
```bash
realm join -U administrator au-team.irpo
```
```bash
pam-auth-update --enable mkhomedir
realm permit --all
```
```bash
echo '%hq@au-team.irpo ALL=(ALL) /usr/bin/cat, /usr/bin/grep, /usr/bin/id' > /etc/sudoers.d/hq-users
chmod 440 /etc/sudoers.d/hq-users
visudo -c
```
Проверка (`sudo id` работает, `sudo ls` нет):
```bash
su - hquser1@au-team.irpo
```
```bash
realm list
```
**BR-SRV**
```bash
systemctl status samba-ad-dc
samba-tool user list
```

## Задание 2. Chrony

**ISP**
```bash
sed -i 's/^pool/#pool/' /etc/chrony/chrony.conf
cat >> /etc/chrony/chrony.conf <<'EOF'

server ntp1.vniiftri.ru iburst prefer
local stratum 5
allow 0.0.0.0/0
EOF
systemctl restart chronyd
```
**HQ-RTR, HQ-SRV, HQ-CLI**
```bash
sed -i 's/^pool/#pool/' /etc/chrony/chrony.conf
echo "server 172.16.1.1 iburst" >> /etc/chrony/chrony.conf
systemctl restart chronyd
```
**BR-RTR и BR-SRV**
```bash
sed -i 's/^pool/#pool/' /etc/chrony/chrony.conf
echo "server 172.16.2.1 iburst" >> /etc/chrony/chrony.conf
systemctl restart chronyd
```
Проверка:
```bash
chronyc sources
```

## Задание 3. Ansible

**HQ-CLI и BR-FW** (пароль `P@ssw0rd`)
```bash
adduser sshuser
```
```bash
usermod -aG sudo sshuser
systemctl restart ssh
```

**BR-SRV**
```bash
mkdir -p /etc/ansible
cat > /etc/ansible/ansible.cfg <<'EOF'
[defaults]
host_key_checking = False
EOF
```
```bash
cat > /etc/ansible/hosts <<'EOF'
[all]
hq-rtr ansible_host=192.168.100.1 ansible_user=net_admin ansible_password=P@ssw0rd
hq-srv ansible_host=192.168.100.2 ansible_user=sshuser ansible_password=P@ssw0rd ansible_port=2027
hq-cli ansible_host=192.168.200.5 ansible_user=sshuser ansible_password=P@ssw0rd
br-rtr ansible_host=172.16.10.1 ansible_user=net_admin ansible_password=P@ssw0rd
br-fw ansible_host=172.16.10.2 ansible_user=sshuser ansible_password=P@ssw0rd

[all:vars]
ansible_python_interpreter=/usr/bin/python3.13
ansible_become_password=P@ssw0rd
EOF
```
```bash
ansible all -m ping
```

## Задание 4. Docker (BR-SRV)

```bash
mkdir -p /root/testapp && cd /root/testapp
docker load -i /mnt/add/docker/site_latest.tar
docker load -i /mnt/add/docker/mariadb_latest.tar
docker images
```
Имена и теги в `docker images` должны совпадать с `image:` в compose.

Если `compose.yaml` есть в образе:
```bash
cp /mnt/add/compose.yaml /root/testapp/
```
Если нет:
```bash
cat > compose.yaml <<'EOF'
services:
  testapp:
    image: site:latest
    container_name: testapp
    restart: always
    depends_on:
      - db
    ports:
      - "8080:8000"
    environment:
      DB_TYPE: maria
      DB_HOST: db
      DB_NAME: testdb
      DB_PORT: "3306"
      DB_USER: test
      DB_PASS: Passw0rd
  db:
    image: mariadb:10.11
    container_name: db
    restart: always
    environment:
      MARIADB_DATABASE: testdb
      MARIADB_USER: test
      MARIADB_PASSWORD: Passw0rd
      MARIADB_ROOT_PASSWORD: Passw0rd
    volumes:
      - /root/testapp/db_data:/var/lib/mysql
volumes:
  db_data:
EOF
```
```bash
docker compose up -d
docker ps
```
Проверка в браузере на HQ-CLI: `http://172.16.20.2:8080`

## Задание 5. Веб-приложение (HQ-SRV)

```bash
cp /mnt/add/web/dump.sql /tmp/
```
```bash
mysql -u root
```
```sql
CREATE DATABASE webdb;
CREATE USER 'web'@'localhost' IDENTIFIED BY 'P@ssw0rd';
GRANT ALL PRIVILEGES ON webdb.* TO 'web'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
```bash
mysql -u root webdb < /tmp/dump.sql
```
```bash
mkdir -p /var/www/html
cp /mnt/add/web/index.php /var/www/html/
cp /mnt/add/web/logo.png /var/www/html/
chown -R www-data:www-data /var/www/html
chmod -R 755 /var/www/html
rm -f /var/www/html/index.html
```
```bash
nano /var/www/html/index.php
```
✍️ проверить:
```php
$servername = "localhost";
$username = "web";
$password = "P@ssw0rd";
$dbname = "webdb";
```
```bash
systemctl restart apache2
```
Проверка в браузере на HQ-CLI: `http://192.168.100.2`

## Задание 6. Проброс портов

**HQ-RTR**
```bash
cat >> /etc/nftables.conf <<'EOF'

table ip nat {
  chain prerouting {
    type nat hook prerouting priority 0; policy accept;
    iifname "ens3" tcp dport 8080 dnat to 192.168.100.2:80
    iifname "ens3" tcp dport 2027 dnat to 192.168.100.2:2027
  }
}
EOF
systemctl restart nftables
```
**BR-RTR**
```bash
cat >> /etc/nftables.conf <<'EOF'

table ip nat {
  chain prerouting {
    type nat hook prerouting priority 0; policy accept;
    iifname "ens3" tcp dport 8080 dnat to 172.16.20.2:8080
    iifname "ens3" tcp dport 2027 dnat to 172.16.20.2:2027
  }
}
EOF
systemctl restart nftables
```
Проверка:
```bash
nft list ruleset
```
С **ISP**:
```bash
ssh sshuser@172.16.1.2 -p 2027
```
```bash
ssh sshuser@172.16.2.2 -p 2027
```
В браузере: `http://172.16.1.2:8080` и `http://172.16.2.2:8080`

## Задание 7. Яндекс Браузер (HQ-CLI)

```bash
wget -O Yandex.deb "https://browser.yandex.ru/download?os=linux"
```
```bash
apt install -y ./Yandex.deb
```
```bash
yandex-browser-stable --no-sandbox &
```
Дальше в браузере дождаться и нажать кнопку «Скопировать».

---

# МОДУЛЬ 3

## Задание 0. Подготовка

**ISP**
```bash
apt install -y openssl openssh-server
```
**HQ-SRV**
```bash
apt install -y atop cups printer-driver-cups-pdf fail2ban sshfs
```
```bash
wget https://hndl.urbackup.org/Server/latest/urbackup-server_amd64.deb -O /tmp/urbackup-server.deb
```
В синем меню указать `/backup`
```bash
apt install -y /tmp/urbackup-server.deb
```
```bash
wget "https://hndl.urbackup.org/Client/2.5.29/UrBackup%20Client%20Linux%202.5.29.sh" -O /tmp/urbackup-client.sh
```
**HQ-CLI**
```bash
apt install -y cups-client libnss3-tools
mkdir -p /backup
```

## Задание 1. Импорт пользователей

**BR-SRV** (DNS-записи сайтов в домене)
```bash
samba-tool user list
```
```bash
samba-tool dns add 127.0.0.1 au-team.irpo web A 172.16.1.1 -U administrator
```
```bash
samba-tool dns add 127.0.0.1 au-team.irpo docker A 172.16.2.1 -U administrator
```
**HQ-CLI** (без этой строки доменный вход выдаёт системную ошибку; она должна попасть в секцию `[domain/au-team.irpo]`)
```bash
echo "ad_gpo_access_control = permissive" >> /etc/sssd/sssd.conf
cat /etc/sssd/sssd.conf
```
```bash
systemctl restart sssd
```
```bash
su - egoff@au-team.irpo
```

## Задание 2. Reverse proxy (ISP)

```bash
rm -f /etc/nginx/sites-enabled/default
cat > /etc/nginx/sites-available/proxy <<'EOF'
server {
  listen 80;
  server_name web.au-team.irpo;
  location / {
    proxy_pass http://172.16.1.2:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }
}

server {
  listen 80;
  server_name docker.au-team.irpo;
  location / {
    proxy_pass http://172.16.2.2:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }
}
EOF
```
```bash
ln -s /etc/nginx/sites-available/proxy /etc/nginx/sites-enabled/
sed -i 's/# server_names_hash_bucket_size 64;/server_names_hash_bucket_size 64;/' /etc/nginx/nginx.conf
nginx -t && systemctl restart nginx
```
Проверка на HQ-CLI: `http://docker.au-team.irpo` и `http://web.au-team.irpo`
```bash
yandex-browser-stable --no-sandbox &
```

## Задание 3. Basic-авторизация (ISP)

```bash
htpasswd -bc /etc/nginx/.htpasswd WEB P@ssw0rd
```
```bash
nano /etc/nginx/sites-enabled/proxy
```
✍️ под `server_name web.au-team.irpo;`:
```nginx
  auth_basic "Restricted Access";
  auth_basic_user_file /etc/nginx/.htpasswd;
```
```bash
systemctl restart nginx
```
Проверка на HQ-CLI: `http://web.au-team.irpo` → логин `WEB`, пароль `P@ssw0rd`.

## Задание 4. Сертификаты

**HQ-SRV**
```bash
mkdir -p /root/ca && cd /root/ca
```
```bash
openssl req -x509 -newkey rsa:2048 -keyout ca.key -out ca.crt -days 30 -nodes -subj "/CN=au-team.irpo"
```
```bash
openssl req -newkey rsa:2048 -keyout web.key -out web.csr -nodes -subj "/CN=web.au-team.irpo" -addext "subjectAltName=DNS:web.au-team.irpo"
openssl x509 -req -in web.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out web.crt -days 30 -sha256 -copy_extensions copy
```
```bash
openssl req -newkey rsa:2048 -keyout docker.key -out docker.csr -nodes -subj "/CN=docker.au-team.irpo" -addext "subjectAltName=DNS:docker.au-team.irpo"
openssl x509 -req -in docker.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out docker.crt -days 30 -sha256 -copy_extensions copy
```
**ISP** (временно пускаем root)
```bash
mkdir -p /etc/nginx/ssl
sed -i 's/^#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
sed -i 's/^#PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config
systemctl restart ssh
```
**HQ-SRV**
```bash
scp /root/ca/web.crt /root/ca/web.key /root/ca/docker.crt /root/ca/docker.key root@172.16.1.1:/etc/nginx/ssl/
```
```bash
scp /root/ca/ca.crt sshuser@192.168.200.5:/tmp/
```
**ISP** (закрываем root обратно)
```bash
sed -i 's/^PermitRootLogin yes/#PermitRootLogin yes/' /etc/ssh/sshd_config
systemctl restart ssh
```
**ISP** (итоговый конфиг: HTTPS + авторизация + sub_filter)
```bash
cat > /etc/nginx/sites-available/proxy <<'EOF'
server {
  listen 443 ssl;
  server_name web.au-team.irpo;
  auth_basic "Restricted Access";
  auth_basic_user_file /etc/nginx/.htpasswd;
  ssl_certificate /etc/nginx/ssl/web.crt;
  ssl_certificate_key /etc/nginx/ssl/web.key;
  location / {
    proxy_pass http://172.16.1.2:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }
}

server {
  listen 443 ssl;
  server_name docker.au-team.irpo;
  ssl_certificate /etc/nginx/ssl/docker.crt;
  ssl_certificate_key /etc/nginx/ssl/docker.key;
  location / {
    proxy_pass http://172.16.2.2:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header Accept-Encoding "";
    sub_filter 'http://docker.au-team.irpo' 'https://docker.au-team.irpo';
    sub_filter_once off;
  }
}
EOF
```
```bash
nginx -t && systemctl restart nginx
```
**HQ-CLI**
```bash
mkdir -p /root/.pki/nssdb
certutil -d sql:/root/.pki/nssdb -A -t "C,," -n "au-team.irpo" -i /tmp/ca.crt
cp /tmp/ca.crt /usr/local/share/ca-certificates/au-team.crt
update-ca-certificates
```
Проверка: полностью закрыть браузер, открыть снова:
```bash
yandex-browser-stable --no-sandbox &
```
`https://web.au-team.irpo` (WEB / P@ssw0rd) и `https://docker.au-team.irpo`

## Задание 5. atop (HQ-SRV)
```bash
sed -i 's/^LOGINTERVAL=.*/LOGINTERVAL=420/' /etc/default/atop
systemctl restart atop
systemctl enable atop
```
Проверка:
```bash
systemctl status atop
grep LOGINTERVAL /etc/default/atop
```

## Задание 6. CUPS

**HQ-SRV**
```bash
sed -i 's/^Listen localhost:631/Listen 0.0.0.0:631/' /etc/cups/cupsd.conf
```
```bash
nano /etc/cups/cupsd.conf
```
✍️ блоки под `# Restrict access to the server` привести к виду:
```
<Location />
  Order allow,deny
  Allow all
</Location>

<Location /admin>
  Order allow,deny
  Allow all
</Location>
```
```bash
systemctl restart cups
systemctl enable cups
lpstat -p -d
```
**HQ-CLI**
```bash
lpadmin -p PDF -E -v ipp://192.168.100.2:631/printers/PDF
lpadmin -d PDF
lpstat -d
```
Должно быть: назначение по умолчанию `PDF`.

## Задание 7. Инвентаризация (BR-SRV)
```bash
mkdir -p /etc/ansible/PC-INFO
cp /mnt/add/playbook/get_hostname_address.yml /etc/ansible/
ansible-playbook -i /etc/ansible/hosts /etc/ansible/get_hostname_address.yml
```
```bash
ls -l /etc/ansible/PC-INFO/
cat /etc/ansible/PC-INFO/hq-srv.yml
cat /etc/ansible/PC-INFO/hq-cli.yml
```

## Задание 8. fail2ban (HQ-SRV)
```bash
cat > /etc/fail2ban/jail.local <<'EOF'
[sshd]
enabled = true
port = 2027
maxretry = 3
bantime = 1m
EOF
```
```bash
systemctl restart fail2ban
systemctl enable fail2ban
systemctl status fail2ban
```
Если служба не стартует из-за отсутствия лога, добавить:
```bash
echo "backend = systemd" >> /etc/fail2ban/jail.local
systemctl restart fail2ban
```
Проверка с **HQ-CLI** (три раза неверный пароль):
```bash
ssh sshuser@192.168.100.2 -p 2027
```
**HQ-SRV**
```bash
fail2ban-client status sshd
```

## Задание 9. UrBackup

**HQ-CLI**
```bash
mkdir -p /backup
chmod 777 /backup
sed -i 's/^#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
systemctl restart ssh
```
**HQ-SRV** (первый вход: принять ключ и выйти)
```bash
ssh root@192.168.200.5
```
```bash
exit
```
```bash
systemctl stop urbackupsrv
mkdir -p /backup
```
```bash
sshfs root@192.168.200.5:/backup /backup -o allow_other -o default_permissions -o uid=$(id -u urbackup) -o gid=$(id -g urbackup)
```
```bash
systemctl start urbackupsrv
```

**HQ-CLI, браузер:** `http://192.168.100.2:55414`
1. Настройки → Пользователи → Создать: `irpoadmin`, пароль `P@ssw0rd`, права администратора.
2. «+ Добавить новую группу»: `irpo` → Сохранить.
3. Настройки → Сервер: путь хранения бэкапов `/backup`.

**HQ-SRV** (ввести `5`, Enter)
```bash
bash /tmp/urbackup-client.sh
```

**HQ-CLI, браузер:**
1. Статус → «+ Добавить клиента».
2. Нижняя радиокнопка «Discover new local/passive client across networks», IP `192.168.100.2` → Добавить.
3. Настройки → Настройки клиента: клиент `hq-srv.au-team.irpo`, Member of group → `irpo`.
4. Файловые бэкапы → каталоги по умолчанию: `/etc` → Сохранить.
5. Статус → галочка у `hq-srv.au-team.irpo` → стрелочка → Полный файловый бэкап.

Проверка на **HQ-CLI** (новая вкладка `Ctrl+Shift+T`), должно быть «итого 20»:
```bash
ls -la /backup/
```
