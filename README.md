 OpenStack DevStack Kurulum Rehberi

 OpenStack Nedir?
OpenStack, bilgisayarları bir araya getirip **kendi bulutunu** kurmanı sağlar.
Yani tıpkı Google Cloud veya AWS gibi, sen de kendi bilgisayarında “küçük bir bulut sistemi” oluşturabilirsin.

 Kurulum Komutları
```bash
sudo apt update && sudo apt upgrade -y
sudo useradd -s /bin/bash -d /opt/stack -m stack
echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack
sudo su - stack
git clone https://opendev.org/openstack/devstack.git
cd devstack
cat > local.conf <<EOF
[[local|localrc]]
ADMIN_PASSWORD=passw0rd
DATABASE_PASSWORD=\$ADMIN_PASSWORD
RABBIT_PASSWORD=\$ADMIN_PASSWORD
SERVICE_PASSWORD=\$ADMIN_PASSWORD
EOF
./stack.sh

