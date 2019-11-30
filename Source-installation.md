# Ubuntu16.04/18.04
# Required tools and libraries

sudo apt install -y g++ libboost-all-dev cmake openssl libreadline-dev pkg-config libsodium-dev mysql-server libmysqld-dev<br>

#ubuntu16.04<br>
sudo apt install -y libssl-dev<br>
#ubuntu18.04<br>
sudo apt install -y libssl1.0-dev<br>


# git clone and build
git clone https://github.com/bigbangcore/BigDNSeed.git<br>
cd BigDNSeed<br>
./INSTALL.sh<br>
bigdnseed -help<br>