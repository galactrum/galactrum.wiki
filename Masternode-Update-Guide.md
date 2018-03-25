***WARNING*** This guide is **only** for people who installed using the official install script. 

If you previously updated, remove the old script:

```rm update_masternode.sh```

To update your masternode to the latest version of Galactrum, run the following command as root (or user with sudo access):

```
wget https://raw.githubusercontent.com/galactrum/galactrum/master/contrib/masternode/update_masternode.sh && chmod +x update_masternode.sh && ./update_masternode.sh
```



After the update is complete, you can verify it worked by running:

``` galactrum-cli getinfo | grep '"version"'```

The output of that should be:

```  "version": 1010601,```