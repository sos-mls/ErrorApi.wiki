Sets the `is_solved` flag of an error to `1` showing that it is solved, and responds back with the contents of the error.

## Sample Call Javascript ##

```javascript
$.ajax({
  url: '192.168.201.72/solve/error/lhZxcHJThCwIyO5TxTlHybAGMrhSlVF26WWtjUoCAlreOSBJEPz7vi_f_1tXOtR8',
  type: 'GET',
  dataType: 'json',
  success: function(data) {
    var public_url         = data.public_url;
    var error_hash_id      = data.error_hash_id;
    var information        = data.information;
    var is_solved          = data.is_solved;
    var error_count        = data.error_count;
    var last_occurrance_at = data.last_occurrance_at;
    var created_at         = data.created_at;
    var users              = data.users;
  }
});
```

## Sample Call Curl ##

```shell
$ curl 192.168.201.72/solve/error/lhZxcHJThCwIyO5TxTlHybAGMrhSlVF26WWtjUoCAlreOSBJEPz7vi_f_1tXOtR8
```

## Sample Response ##

*Successful response*

```json
{
  "public_url": "//192.168.201.72/read/error/lhZxcHJThCwIyO5TxTlHybAGMrhSlVF26WWtjUoCAlreOSBJEPz7vi_f_1tXOtR8",
  "error_hash_id": "lhZxcHJThCwIyO5TxTlHybAGMrhSlVF26WWtjUoCAlreOSBJEPz7vi_f_1tXOtR8",
  "information": "Name: ErrorName\\nMessage: The error thrown\\nStack: at <anonymous>:2:10",
  "is_solved": 1,
  "error_count": 1,
  "last_occurrance_at": "2017-07-09T06:42:19-0400",
  "created_at": "2017-07-09T06:42:19-0400",
  "users": [
    "default_hash_id"
  ]
}
```

*Error Responses*

```json
{
  "errors": {
    "general": [
      "Please send the error_hash_id"
    ]
  }
}
```

```json
{
  "errors": {
    "general": [
      "Error not found."
    ]
  }
}
```