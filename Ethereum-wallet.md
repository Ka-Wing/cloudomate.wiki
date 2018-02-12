# Ethereum wallet
The Ethereum wallet can be quite useful in case of doing small purchases or when purchase with bitcoin is not available.  without spending too much on transaction fees. Also, transactions confirmation time is smaller with Ethereum (15 seconds instead of 10 minutes). Cloudomate's Ethereum wallet is running without a node : you need to provide a link to a ethereum node and a private key. This has a lot of benefits with regard to disk-space usage and unnecessary computations that would take place in case the node was actually stored on the server which installs cloudomate.
The script can also create it's own private key and store it in a file (in ~/.config/ethereum_wallet_id.cfg) and it can give you access to an Infura remote node. You can use mainnet or testnet(Ropsten) for the transactions. 
## Command line Usage

    cloudomate wallet ethereum getbalance          #Get balance of the wallet.
    cloudomate wallet ethereum getaddress          #Get public address of the wallet.
    cloudomate wallet ethereum getprivatekey       #Get private key of the wallet.
    cloudomate wallet ethereum getfees             #Get average fees of the Ethereum network (for mainnet).


## Accessing more advanced functions