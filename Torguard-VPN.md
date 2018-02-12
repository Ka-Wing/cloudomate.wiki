# Torguard VPN

## Command line usage
After installing cloudomate you can use the following commands to purchase and install torguard vpn.
### Purchasing
***
<b>`cloudomate vpn-purchase --provider torguard --coin <COIN> --feemultiplier <X> --username <email> --password <password>`</b><br>
***
In order to buy torguard vpn, the `--provider` must be set to torguard and a username(=email) is needed and can be set with the `--username` option. The `--coin`, `--feemultiplier` and `--password` are optional. If the password is omitted a standard password will be set for your account. If the `--coin` option is omitted it will be automatically set to BTC. Currently ETH is also supported, and in case of such a provider it is preferred to use ETH because of the fast transaction and the low transaction fee.

### checking your purchased subscription
You can check wheter you have a torguard purchase by using the following command:<br>
***
<b>`cloudomate vpn-subscription-status --provider torguard`</b>
***
 
### Installing and activating
***
<b>`cloudomate vpn-turn-on --provider torguard --country <country>`</b><br>
***
For installing torguard vpn you need provide values for both the `--provider` and `--country` parameters in the command.