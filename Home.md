# About
### This project was made as an awnser to this [this challenge](https://github.com/allmonty/django-desafio/blob/master/Multi-Credit%20Card%20Challenge.pdf)
## You can find the API running in [Heroku](https://immense-savannah-15507.herokuapp.com)

# Using the API
1. [Create a wallet](https://github.com/allmonty/django-desafio/wiki/Creating-Wallet)
2. [Get your Token](https://github.com/allmonty/django-desafio/wiki/Get-your-Token)
3. [Register one or more credit cards](https://github.com/allmonty/django-desafio/wiki/Creating-CreditCard)
4. [Define the limit of credit for your wallet](https://github.com/allmonty/django-desafio/wiki/Defining-the-limit-for-your-wallet)
5. [Make a purchase](https://github.com/allmonty/django-desafio/wiki/Make-a-purchase)

***

To retrieve informations use GET in the follow endpoints:
* 'credit-cards/'
* 'credit-cards/{{YOUR_CREDIT_CARD_NUMBER}}' _(to retrieve info of a specific card)_
* 'wallets/'
_You must have your token placed in the POST header_