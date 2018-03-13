Step by step for Debian:  
  
Step 1 : install the following tools as root  
`apt-get install screen git cmake libboost1.55-all-dev g++ gcc-4.9`

Step 2 : download git-repository  
	`git clone https://github.com/galax-money/galaxcoin.git`

Step 3 : create build folder and execute cmake  
    `cd galaxcoin && mkdir build && cd build && cmake ..`

Step 4 : build Daemon & simplewallet  
    `make Daemon && make SimpleWallet`
	
Step 5 : execute a screen session for convenience  
	`screen`
	
Step 6 : run Daemon (in the screen session)  
    `cd src`  
`./galaxd`
	
Step 7 : create new Window in screen session (Ctrl + a + [Space])  
Step 8 : execute simplewallet  
	`cd src`
	`./simplewallet`
  
Step 9 : answer with G for generating a new wallet  
Step 10 : when Prompted for password enter one, and dont forget it!!! It cannot be retrieved! Your coins will be lost!!!!  
Step 11 : save you wallet address and view key for later usage  
  
Now you are able to mine your first Galax coins!  
  
Option A : run "start_mining" in simplewallet to just start mining straight away.  
Option B : run "start_mining [your_wallet_address]" in the galaxd Daemon (so you could close your wallet)  
Option C : use XMR-stak or any other mining tool and mine against the [Mining Pool](http://eu.pool.galax.money)  