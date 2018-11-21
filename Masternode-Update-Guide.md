***WARNING*** This guide is **only** for people who installed using the official install script. 


To update your masternode to the latest version of Galactrum, run the following command as root (or user with sudo access):

```
rm update_masternode.sh; wget https://raw.githubusercontent.com/galactrum/galactrum/master/contrib/masternode/update_masternode.sh -O update_masternode.sh && chmod +x update_masternode.sh && ./update_masternode.sh
```



After the update is complete, you can verify it worked by running:

``` galactrum-cli getinfo | grep '"version"'```

The output of that should be:

```  "version": 1020101,```