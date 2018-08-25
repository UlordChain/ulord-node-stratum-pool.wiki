# I．Deploy the Ulord daemon
## 1. Compile

Please build under Ubuntu v16.04 and refer to [https://github.com/UlordChain/UlordChain](https://github.com/UlordChain/UlordChain) to complete the daemon compilation.

* Example 

1.1 Get ulord daemon source code
```
git clone https://github.com/UlordChain/UlordChain.git
```

1.2 Install the ulord daemon and operating environment

```
sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils
sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev
sudo apt-get install libminiupnpc-dev
sudo apt-get install libzmq3-dev
sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler    
sudo apt-get install libqrencode-dev
```

1.3 Compile the ulord daemon

```
cd UlordChain
./autogen.sh
./configure
make -j 4
```

1.4 Check

```
cd src
ls
```

Check whether the current directory has the ulord-cli and ulordd execution programs. If yes, the compilation is successful.


## 2. Configuration

2.1 In the root directory, create the ulord daemon configuration file.

```
cd 
mkdir .ulordcore
cd .ulordcore
vim ulord.conf 
```

2.2 Configure the ulord. conf parameter, save and exit.

```
testnet=0                       
rpcuser=ulordpool               
rpcpassword=ulordpool
txindex=1                        
addressindex=1                   
spentindex=1
timestampindex=1
reindex=0                       
maxconnections=9                 
rpcworkqueue=140                 
addnode=unode.ulord.one          
```


## 3. Start up

In the UlordChain/src directory, enter the `./ulordd &` command to start the daemon

```
cd ../UlordChain/src/
./ulordd &
```

## 4. Sync block data

In the UlordChain/src directory, enter `./ulord-cli getinfo` command to check blocks and connections.

Make sure that there are connections in the connections, the block data of the blocks is the same as that of the block browser, and the synchronization is completed.

You can also enter `tail -f ~/.ulordcore/debug.log` to view the sync block data status.

# II. Build a mining pool

Please refer to [https://github.com/UlordChain/ulord-node-stratum-pool](https://github.com/UlordChain/ulord-node-stratum-pool)  to complete the mining pool building.

* Example

## 1. Installation environment

1.1 Install version management tools nvm

```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
export NVM_DIR="$HOME/.nvm" [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

1.2 Install node.js

```
nvm install 4.8.7
```

1.3 Install redis
```
apt install redis-server
```


## 2. Download the source code

2.1 Clone the mining pool source code in the root directory

```
git clone https://github.com/UlordChain/ulord-node-stratum-pool.git ulord-node-stratum-pool
```

2.2 Update module

```
cd ulord-node-stratum-pool
npm update
```


## 3. Configuration

3.1  Generate the new address

In the UlordChain/src directory, enter `./ulord-cli getnewaddress` command to generate two new addresses.

```
cd
cd UlordChain/src
./ulord-cli getnewaddress
```

Two sample addresses generated:

* The main receiving address: URjKjkPiEUS5Fap98wAMMEQKGWqsejaX4B

* The commission address: UauKaSaWwXPRrzQBE8adpSG7JpsutacJBX


3.2 Modify the parameters

Open ulord.json , replace the main receiving address and the commission address in the file with the two new addresses just generated (use your own generated address).

Modify the IP address (in this example: 127.0.0.1) and the port (configured as 7100), save and exit.

```
cd
cd ulord-node-stratum-pool/pool_configs/
vim ulord.json
```

3.3 Copy the file

```
cd ulord-node-stratum-pool
cp -a config_example.json config.json
```


## 4. Operation

After the above command is configured, enter the `npm start` command in the ulord-node-stratum-pool directory to start the mining pool. 

```
npm start
```


# III. Mining

## 1. Explanation

This tutorial uses Linux mining software, Windows please visit [http://www.u1pool.com/statistics](http://www.u1pool.com/statistics) to view mining tutorials.

## 2. Introduction

Please visit [https://github.com/UlordChain/ulordrig](https://github.com/UlordChain/ulordrig) to view the mining software document.

## 3. Download

Please visit [https://github.com/UlordChain/ulordrig/release](https://github.com/UlordChain/ulordrig/release) to download the mining software.

## 4. Installation 

4.1 In the root directory, enter the following command to directly download and unzip the mining software 

```
wget https://github.com/UlordChain/ulordrig/releases/download/v1.0.0/ulordrig-linux-v1.0.0.tar.gz
tar xzvf ulordrig-linux-v1.0.0.tar.gz
```

4.2 Configuration parameter

Go to the ulordrig-linux-v1.0.0 directory, open config.json , configure the pool's url (example of this article is 127.0.0.1), and change user to its main receiving address.

```
cd 
cd ulordrig-linux-v1.0.0/
vim config.json
```

4.3 Help

Enter the command `./ulordrig -h` to view the instructions.  

```
./ulordrig -h
```


## 5. Operation

After completing the above steps, enter  `./ulordrig`  command to start the mining rig. 

```
 ./ulordrig
```

## 6. Conclusion 

If you still have questions, please submit them to [https://github.com/UlordChain](https://github.com/UlordChain) 。

For more information, please visit Ulord official website: [https://ulord.one/](https://ulord.one/) 。


