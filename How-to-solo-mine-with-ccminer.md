The best version of ccminer for solo mining is this for:

    https://github.com/nicehash/ccminer-nanashi

After you've compiled the Nanashi ccminer fork, you'll need to create an rpc user:

    cd galactrum # move into the project directory
    ./share/rpcuser/rpcuser.py miner

This will print out a line that starts:

    rpcauth=miner:some_long_string_of_letters_and_numbers

Copy that line into your galactrum.conf file and restart the node daemon.

Get a new wallet address from the node:
 
    galactrum-cli getnewaddress

The `rpcuser.py` command will have also printed out a password. Wait for the daemon to finish its initial sync and then you can run:

     ccminer --url=http://localhost:6269 -u miner -p <password-from-rpcuser.py> --coinbase-addr=<wallet address>
