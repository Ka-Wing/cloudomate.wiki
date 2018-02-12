# Ethereum wallet
The Ethereum wallet can be quite useful in case of doing small purchases or when purchase with bitcoin is not available.  without spending too much on transaction fees. Also, transactions confirmation time is smaller with Ethereum (15 seconds instead of 10 minutes). Cloudomate's Ethereum wallet is running without a node : you need to provide a link to a ethereum node and a private key. This has a lot of benefits with regard to disk-space usage and unnecessary computations that would take place in case the node was actually stored on the server which installs cloudomate.
The script can also create it's own private key and store it in a file (in ~/.config/ethereum_wallet_id.cfg) and it can give you access to an Infura remote node. You can use mainnet or testnet(Ropsten) for the transactions. 

You will need to send some Ether to the public address to make purchase.

## Command line Usage

Use this command to get the balance of the wallet (in Ether) :
 
    cloudomate wallet ethereum getbalance          

Use this command to get the public address of the wallet :

    cloudomate wallet ethereum getaddress          

Use this command to get the private key of the wallet (do not share it!) :

    cloudomate wallet ethereum getprivatekey       

Use this command to get the average gas price (in Gwei) of the Ethereum network (for mainnet).:

    cloudomate wallet ethereum getfees             

## Accessing more advanced functions
More advanced functions can be accessed by using instances of the EthereumWallet and its utilities.
To create an instance of these objects first make sure you import the correct utilities:
<br>
`from cloudomate import ethereum_wallet as E_wallet_util`<br>
`from cloudomate.ethereum_wallet import Wallet as EthereumWallet`
<br>

You can convert ETH to a numerous amount of other currencies including dollars see the a more user friendly price as follows:

Example getting price of 1 US dollar in ETH: <br>
`ethereum_price = E_wallet_util.get_rate("USD")`<br>
Example get the price of X ETHER in US Dollars: <br>
`E_wallet_util.get_price(amount,"USD")`<br>
<br>
You can also check what the current average transaction fee for ETH purchases is as follows:<br>
`avg_fee = E_wallet_util.get_network_fee()`<br>
The Fee returned in the above example is in Gwei (see for more info on)

You can use your own private key by giving it as aparameter when creating an EthereumWallet instance:<br>
`key = '212X123124'`<br>
`ethWallet = EthereumWallet(private_key=key)`


You can use your own access link to an ethereum node as follows:

` your_key=<key>`<br>
`your_eth_provider=<provider>`<br>
`ethWallet = EthereumWallet(private_key=your_key,eth_provider=your_eth_provider)`<br>

You can change Gas price and Gas number (100 000 by default)