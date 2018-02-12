# Captcha Solver
Some of the cloudomate features are heavily dependent on its captcha-solving mechanism. Hence for this reason it comes with an up to date anti-captcha account for initial use. This account is stored in the captcha_acount.cfg file, and can be modified using the captcha account manager.

Cloudomate Features that depend on the captcha-solver:

* Ethereum wallet (uses solver for solving Google ReCaptcha on infura page)
* Mullvad VPN pruchase (uses solver for image-captcha on mullvad account page)

## Command line usage
Use the folllowing command to view the balance of your current captcha account:
***

`cloudomate captcha-manager get-balance`

## Using more advanced features