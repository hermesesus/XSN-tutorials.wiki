# How to build Stakenet XSN Core wallet on Ubuntu  & Debian

`Tested on Ubuntu 20.04 LTS`

## Install the required dependencies
```
sudo apt update && sudo apt full-upgrade -y
```
```
sudo apt install git unzip build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3 libboost-all-dev libminiupnpc-dev libzmq3-dev libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev
```

## Get Berkeley DB 4.8
```
cd

git clone https://github.com/bitcoin/bitcoin.git

cd ~/bitcoin/

./contrib/install_db4.sh `pwd`
```

## Build XSN Core wallet
```
cd

git clone https://github.com/X9Developers/XSN.git

cd ~/XSN/

./autogen.sh

export BDB_PREFIX='/path/to/bitcoin/db4'
```
> Replace `/path/to/bitcoin/db4` by the actual path to the folder `db4` inside the `bitcoin` directory
>
> e.g. `/home/username/bitcoin/db4`
```
./configure BDB_LIBS="-L${BDB_PREFIX}/lib -ldb_cxx-4.8" BDB_CFLAGS="-I${BDB_PREFIX}/include" --disable-tests --disable-bench

make

sudo make install
```