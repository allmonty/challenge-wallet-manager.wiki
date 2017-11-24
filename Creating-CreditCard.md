# Creating Credit Card:

To create your credit card you must POST your infos to the api "^api/credit-cards/"

_You must have your token placed in the POST header_

> heroku link as example: https://immense-savannah-15507.herokuapp.com/api/credit-cards/

The JSON you must send:

```
{
	"number" : "123456789",
	"due_date" : "2017-11-24",
	"expiration_date" : "2018-11-24",
	"cvv" : "111",
	"limit" : "100",
	"available_amount": 100
}
```