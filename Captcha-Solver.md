# Captcha Solver
Some of the cloudomate features are heavily dependent on its captcha-solving mechanism. Hence for this reason it comes with an up to date anti-captcha account for initial use. This account is stored in the captcha_acount.cfg file, and can be modified using the captcha account manager. When setup.y is run, a copy of this file is copied to ~/.config which is used by the captcha-account-manager. Note: Please do not modify captcha_acount.cfg directly but use the captcha-account-manager for this.

Cloudomate Features that depend on the captcha-solver:

* (optional) Ethereum wallet (uses solver for solving Google ReCaptcha on infura page to get an Ethereum node, if you don't want to use reCaptcha, you can use your own Ethereum node (local or remote) )
* Mullvad VPN pruchase (uses solver for image-captcha on mullvad account page)

## Command line usage
Use the folllowing command to view the balance of your current captcha account:

***

`cloudomate captcha-manager get-balance`

***

Use this command to view account details:

***

`cloudomate captcha-manager view-account`

***

Use the following command to reload your captcha account:

***

`cloudomate captcha-manager reload --coin <COIN> --amount <AMOUNT>`

***

Both `<COIN>` and `<AMOUNT>` are optional parameters that can be specified using the `--coin/-c` and `--amount` options. Please note that currently only BITCOIN is supported for this feature. If `--coin/-c` is omitted it will be be set to a standard value of 10 US Dollars. And `--coin/-c` is set to BTC.

## More advanced features
In order to access more advanced features such as setting/changing the anti-captcha account in your installation, you can do so by using the captcha-manager utility directly. 

## Setting the Account
In order to gain acces to an instance of the cloudomate captcha-account-manager you must first import the correct package:
</br>
`from cloudomate.util.captcha_account_manager import captchaAccountManager`
</br>
From here on instance of the cloudomate captcha-manager can be created as follows:

`#create an instance of the captcha account manager`</br>
<br>
`ca_manager = captchaAccountManager()`

`#set the api key to be used (in case API-key was changed for account)`</br>
`ca_manager.set_api_key(key)`

`#set the web-account,and account key`</br>
`ca_manager.set_captcha_api_account(self,APIKey,username,password)`

***
For more info have a look at the captcha_account_manager.py in cloudomate/util

## Solving image-captcha's 
Image- captcha's can be solved as followed when scraping a website:
First make sure you import the correct utility:
<br>
`from cloudomate.util.captchasolver import CaptchaSolver`<br>

Optionally also import the captchaAccountManager for retrieving a valid api-key<br>
`from cloudomate.util.captcha_account_manager import captchaAccountManager`
<br>
You can create an instance of the CaptchaSolver as follows:
<br>
`captcha_solver = CaptchaSolver(APIkey)`<br>
<br>
Optionally you can also do this by using the captchaAccountManager to retrieve a valid API-key:<br>
`c_manager_ = captchaAccountManager()`<br>
`captcha_solver = CaptchaSolver(c_manager_.get_api_key())`<br>
Once you have created an instance with a working APIkey, you can go ahead and solve a simple captcha image in seconds.
You can find a solution to a capthca image specifying the path to the captcha-image you wish tosolve and then feeding it to the olve_captcha_text_case_sensitive function, as follows:<br>
<br>
`solution = captcha_solver.solve_captcha_text_case_sensitive(path_to_image_file)`
<br>
## Solving google ReCaptcha's
Google ReCaptcha's can be solved as followed when scraping a website:
First make sure you import the correct utility:
<br>
`from cloudomate.util.recaptchasolver import reCaptchaSolver`<br>

Optionally also import the captchaAccountManager for retrieving a valid api-key<br>
`from cloudomate.util.captcha_account_manager import captchaAccountManager`
<br>
You can create an instance of the reCaptchaSolver, and solve a simple ReCaptcha as follows:
<br>
`captcha_solver = reCaptchaSolver(APIkey)`<br>
<br>
Optionally you can also do this by using the captchaAccountManager to retrieve a valid API-key:<br>
`c_manager_ = captchaAccountManager()`<br>
`captcha_solver = reCaptchaSolver(c_manager_.get_api_key())`<br>
Once you have created an instance with a working APIkey, you can go ahead and solve a recaptcha puzzle.
You can find a solution to a reCaptcha by using the solveGoogleReCaptcha function.<br>
`solution = captcha_solver.solveGoogleReCaptcha(website-url, datasite_key)`<br>
<br>
