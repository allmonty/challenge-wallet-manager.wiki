# Creating Wallet:

To create your wallet you must POST your infos to the api "^api/wallets/create/"

> heroku link as example: https://immense-savannah-15507.herokuapp.com/api/wallets/create/

The JSON you must send:

```
{
        "username" : "exampleman",
        "password" : "example123",
        "email" : "exampleman@mailinator.com",
        "first_name" : "example",
        "last_name" : "man"
}
```