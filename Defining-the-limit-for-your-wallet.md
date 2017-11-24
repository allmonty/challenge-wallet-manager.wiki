# Defining the limit for your wallet:

To define it you must POST your infos to the api "^api/wallets/"

_You must have your token placed in the POST header_

> heroku link as example: https://immense-savannah-15507.herokuapp.com/api/wallets/

The JSON you must send:

```
{
        "chosen_limit": 100
}
```