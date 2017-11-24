# Making a purchase:

To make a purchase you must POST your infos to the api "^api/purchase/"

_You must have your token placed in the POST header_

> heroku link as example: https://immense-savannah-15507.herokuapp.com/api/purchase/

The JSON you must send the value of your purchase as:

```
{
        "value" : 300
}
```

### This API won't make real purchases.
It will only return the used cards and other infos as response to the purchase