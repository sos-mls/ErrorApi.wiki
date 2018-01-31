The create end of the ErrorAPI creates errors from the `information` given. The creation process also allows a `email_address` and `user_hash_id` to be passed to send the email recipient a link to the error and to associate a user with an error.

## Sample Call Javascript ##

```javascript
// Get the Error occurred.
var information = "";
try {
  throw new Error("The error thrown");
} catch (e) {
  information += "Name: " + e.name + "\n";
  information += "Message: " + e.message + "\n";
  information += "Stack: " + e.stack + "\n";
}

// Setup the FormData
var formData = new FormData();
formData.append("information", information);
formData.append("email_address", "email@example.com");
formData.append("user_hash_id", "default_hash_id");


// Setup the HttpRequest
var xhr = new XMLHttpRequest();
xhr.open('POST', '192.168.201.72/create/error', true);

// Set a callback
xhr.onload = function () {
  if (xhr.status === 200) {
    var response           = JSON.parse(xhr.response);
    var public_url         = response.public_url;
    var error_hash_id      = response.error_hash_id;
    var information        = response.information;
    var is_solved          = response.is_solved;
    var error_count        = response.error_count;
    var last_occurrance_at = response.last_occurrance_at;
    var created_at         = response.created_at;
    var users              = response.users;
  }
};

xhr.send(formData);
```

## Sample Call Curl ##

```shell
$ curl -d "information=Name: ErrorName\nMessage: The error thrown\nStack: at <anonymous>:2:10&email_address=email@example.com&user_hash_id=default_hash_id" -X POST 192.168.201.72/create/error
```

## Sample Call Java ##

```java
import java.io.OutputStream;
import java.io.IOException;
import java.io.UnsupportedEncodingException;
import java.io.StringWriter;
import java.io.PrintWriter;
import java.io.InputStream;
import java.io.BufferedReader;
import java.io.InputStreamReader;

import java.lang.StringBuilder;

import java.net.URL;
import java.net.URLEncoder;
import java.net.URLConnection;
import java.net.HttpURLConnection;
import java.net.MalformedURLException;
import java.net.ProtocolException;

import java.nio.charset.StandardCharsets;

import java.util.StringJoiner;
import java.util.Map;
import java.util.HashMap;

import org.apache.commons.io.IOUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

/**
 * Logs an exception in a ErrorAPI endpoint.
 *
 */
public class ErrorLog {
    public static final String ERROR_ENDPOINT = "http://192.168.201.72/create/error/";
    public static final String DEFAULT_EMAIL = "my.email@domain.com";
    public static final String CONSTANT_TYPE = "application/x-www-form-urlencoded; charset=UTF-8";

    private Exception exception;
    private Map<String, String> arguments;
    private HttpURLConnection request;
    private byte[] argumentOutStream;

    private String response;

    /**
     * Defines the local exception along with the request and arguments to
     * be passed to the error API.
     * 
     * @param  e The exception to be logged.
     */
    public ErrorLog(Exception e) {
        this.exception = e;

        this.setupRequest();
        this.setupArguments();
        this.setupArgumentOutStream();
    }

    /**
     * Sends the error to the ErrorAPI.
     */
    public void sendError() {
        try {
            this.request.setFixedLengthStreamingMode(this.argumentOutStream.length);
            this.request.setRequestProperty("Content-Type", CONTENT_TYPE);
            this.request.connect();

            try(OutputStream os = this.request.getOutputStream()) {
                os.write(this.argumentOutStream);
            }

            StringWriter writer = new StringWriter();
            IOUtils.copy(this.request.getInputStream(), writer, "utf8");
            this.response = writer.toString();

        } catch (IOException iOException) { }
    }

    /**
     * Sets the http request to be made to the error API.
     */
    private void setupRequest() {
        try {
            URL endpoint = new URL(ERROR_ENDPOINT);
            URLConnection connection = endpoint.openConnection();
            this.request = (HttpURLConnection) connection;
            this.request.setRequestMethod("POST");
            this.request.setDoOutput(true);
        } catch (MalformedURLException malformedURLException) { } catch (IOException iOException) { }
    }

    /**
     * Writes the message to be sent to the error API along with defining the
     * point of contact that should receive the email notification about the
     * error.
     */
    private void setupArguments() {
        String information = "Message: " + this.exception.getMessage();
        StringWriter sw = new StringWriter();
        this.exception.printStackTrace(new PrintWriter(sw));
        String exceptionAsString = sw.toString();
        information += "\nTrace:" + exceptionAsString;

        this.arguments = new HashMap<>();
        this.arguments.put("information", information);
        this.arguments.put("email_address", DEFAULT_EMAIL);
    }

    /**
     * Defines the byte array that is passed to the error API containing all of the
     * arguments.
     */
    private void setupArgumentOutStream() {
        try {
            StringJoiner sj = new StringJoiner("&");

            for(Map.Entry<String,String> argument : this.arguments.entrySet()) {
                sj.add(URLEncoder.encode(argument.getKey(), "UTF-8") + "=" 
                     + URLEncoder.encode(argument.getValue(), "UTF-8"));
            }

            this.argumentOutStream = sj.toString().getBytes(StandardCharsets.UTF_8);
        } catch (UnsupportedEncodingException unsupportedEncodingException) { }
    }

    /**
     * 
     *
     * GET
     * 
     */

    public String getResponse() {
        return this.response;
    }
}
```

## Sample Response ##

*Successful response*

```json
{
  "public_url": "//192.168.201.72/read/error/lhZxcHJThCwIyO5TxTlHybAGMrhSlVF26WWtjUoCAlreOSBJEPz7vi_f_1tXOtR8",
  "error_hash_id": "lhZxcHJThCwIyO5TxTlHybAGMrhSlVF26WWtjUoCAlreOSBJEPz7vi_f_1tXOtR8",
  "information": "Name: ErrorName\\nMessage: The error thrown\\nStack: at <anonymous>:2:10",
  "is_solved": 0,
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
      "Not a proper http method type, please send a POST"
    ]
  }
}
```

```json
{
  "errors": {
    "general": [
      "Error cannot be created as no information was provided, please send a POST with 'information'"
    ]
  }
}
```