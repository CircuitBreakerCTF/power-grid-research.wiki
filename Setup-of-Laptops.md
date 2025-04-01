```
# SETUP LAPTOP AT BHA2025

sudo apt update

# Install OpenModScan
cd ~/Downloads
(apt list | grep omodscan) || wget "https://github.com/sanny32/OpenModScan/releases/download/1.9.0/qt6-omodscan_1.9.0-1_amd64.deb"
(apt list | grep omodscan) || sudo apt install -y ./qt6-omodscan_1.9.0-1_amd64.deb

# Install pip3 if not installed
which pip3 || sudo apt install -y python3-pip 

# Install modbus-cli
which modbus || pip3 install modbus-cli

# Static route
sudo ip route add 192.168.77.0/24 via 192.168.99.1

# Test ping
echo -e "\e[1;34mSmart city\e[0m"
ping -c3 192.168.77.77
echo -e "\e[1;34mHMI\e[0m"
ping -c3 192.168.77.88
echo -e "\e[1;34mTestbench 1\e[0m"
ping -c3 192.168.99.55
echo -e "\e[1;34mTestbench 2\e[0m"
ping -c3 192.168.99.44
```