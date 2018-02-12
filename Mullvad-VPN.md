#Mullvad VPN

## Command line usage

### Purchasing
To purchase you need an electrum wallet, the following command can then be used in order to purchase: <br>
***
<b>`cloudomate vpn-purchase --provider mullvad --feemultiplier`</b><br>
***
The parameter `--provider` would be mullvad, and the parameter `--feemultiplier` is optional. If there is no accountnumber in cloudomate.cfg, cloudomate will first create a new account in order to purchase one month mullvad vpn.

### Installing and activating
***
<b>`cloudomate vpn-turn-on --provider mullvad --country`</b><br>
***
This command can be used to install and activate the mullvad vpn. The parameter `--provider` would be mullvad and `--country` the countrycode. The last one is optional, by default it will choose a random country.