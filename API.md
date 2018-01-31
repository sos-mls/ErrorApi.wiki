# API Contents #

The examples for using the Error API assume that the server is running through vagrant locally. The endpoint for the instance should be `192.168.201.72`

## Contents ##

* [Create](API-Create)
* [Read](API-Read)
* [Solve](API-Solve)

## Errors ##

The All failed responses are generalized. Meaning that when a error result is returned it is strucutered in a similar format each time.

The initial structure is as such:

```javascript
{
  "errors": {
    "keyname": ["error repsonses here"]
  }
}
```

Where the keyname is either related to a specific key that failed (such as a rating value of less than 1) or a "general" key value.

The object associated with that key is always an array with either 1 or many strings inside of that array.