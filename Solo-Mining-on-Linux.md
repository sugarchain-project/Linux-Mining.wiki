# Solo mining on Linux
This is a tutorial for solo mining on Linux. Please be aware that I am using Elementry OS, which is a branch of Ubuntu.

## Step 1: Running Wallet

1. Download Linux binary for Sugarchain Wallet: https://github.com/sugarchain-project/sugarchain/releases
2. Once downloaded, extract the file to any location (for example: /home/(user)/Documents/Sugarchain_Wallet/) **(Make sure there are no spaces in the file directory)**
3. Head to the location you extracted to and open sugarchain-0.16.3>>bin. Once there, copy the folder address. ![File address](https://i.imgur.com/lc7sI0p.jpg)
4. Open Terminal and type ```cd```, and in front of ```cd``` paste the location of the file. For example: 
```cd /home/salmaan/Documents/Sugarchain_Wallet/sugarchain-0.16.3/bin/```![Paste and execute](https://i.imgur.com/WBnA1qe.jpg)
5. Once completed, run ```./sugarchain-qt``` command. The wallet should have opened. **Important:** Do not close terminal if not wallet will close
6. Let wallet sync

## Step 2: Wallet Setup

1. Once the wallet has fully synced, go to Settings>>Options>>Open Configuration File. A text file should have opened.
2. In the text file, copy and paste the following:
```
server=1
rpcallowip=127.0.0.1
rpcuser=(anything you want)
rpcpassword=(anything you want)
```
![Opening configuration file](https://i.imgur.com/rITBvDs.jpg)
![](https://i.imgur.com/P7Cbaf4.jpg)
3. Close the text file and leave wallet running

## Step 3: Miner setup
1. Open new terminal window and type:
```
git clone https://github.com/cryptozeny/cpuminer-opt-sugarchain.git
```
![Cloning Miner](https://i.imgur.com/rQWP8xu.jpg)

2. The command should have cloned the git to /home/(user)
3. Open the folder and copy and paste the folder address into cd command (for example: /home/(user)/cpuminer-opt-sugarchain/):
```
cd /home/(user)/cpuminer-opt-sugarchain/
```

![Directory change to miner](https://i.imgur.com/lgJSV0u.png)

4. Once the directory has been set, paste the following into Terminal:
```
sudo apt-get install -y \
build-essential libssl-dev libcurl4-openssl-dev libjansson-dev libgmp-dev automake zlib1g-dev && \
git clone https://github.com/cryptozeny/cpuminer-opt-sugarchain.git && \
cd cpuminer-opt-sugarchain && \
./build-yespower.sh && \
./cpuminer --cputest
```

![Building CPU miner](https://i.imgur.com/4fBr6j9.png)

5. Let cpuminer build and wait until it is finished
6. Once finished, you are ready to start mining

## Step 4: Start Mining!

1. First, make sure the wallet is running **Important:** Wallet must be running and fully synced when mining, if not mining will stop.
2. In a new Terminal, type the following
```
./cpuminer -a yespower -o http://127.0.0.1:34229 --no-longpoll -u (same as rpcuser) -p (same as rpcpassword) --coinbase-addr=(your sugarchain address) -t1 (increase number to add more hashing power) --api-bind=127.0.0.1:4049
```

![Mining!!](https://i.imgur.com/r7RfcJS.jpg)

3. Congrats, you are now solo mining!