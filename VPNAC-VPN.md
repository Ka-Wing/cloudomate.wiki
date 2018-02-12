# VPNAC VPN

## Command line usage
After installing cloudomate you can use the following commands to purchase and install vpnac vpn.
### Purchasing
***
<b>`cloudomate vpn-purchase --provider vpnac--coin <COIN> --feemultiplier <X> --username <email> --password <password>`</b><br>
***
In order to buy vpnac vpn, the `--provider` must be set to vpnac and a username(=email) is needed and can be set with the `--username` option. The parameters `--coin`, `--feemultiplier` and `--password` are optional. If the password is omitted a standard password will be set for your account. If the `--coin` option is omitted it will be automatically set to BTC. Currently ETH is also supported, and in case of such a provider it is preferred to use ETH because of the fast transaction and the low transaction fee.

### checking your purchased subscription
You can check whether you have a vpnac purchase by using the following command:<br>
***
<b>`cloudomate vpn-subscription-status --provider vpnac`</b>
***
 
### Installing and activating
***
<b>`cloudomate vpn-turn-on --provider vpnac --country <country>`</b><br>
***
For installing vpnac vpn you need provide values for both the `--provider` and `--country` parameters in the command. and country in the command.