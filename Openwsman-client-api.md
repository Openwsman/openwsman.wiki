# The Openwsman 'C' API

## Basics

There is _Client_ to describe the connection to a WS-Man server,
_Actions_ you can run (like Get, Put, Enumerate, ...) and _ClientOptions_ to pass action parameters.

### Client

The type describing the _Client_ is `WsManClient`

### ClientOptions

The type describing _ClientOption_ is `client_opt_t`

### Actions

Actions are function calls operating on `WsManClient`, `client_opt_i` and a _Resource URI_ (`char *`)

All such functions start with `wsmc_action_`.

If a wsmc_action_* function returns NULL, then the client connection failed (i.e. client not responding, authentication failure, etc.).
You can then use `wsmc_get_fault_string()`, `wsmc_get_last_error()` and `wsmc_get_response_code()` to get more details about the client state.

`wsmc_get_last_error()` gives you [a CURL error code](http://curl.haxx.se/libcurl/c/libcurl-errors.html)
while `wsmc_get_response_code()` gives [a HTTP status code]( http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)(i.e. 401 for unauthorized).

If you get a non-NULL response from wsmc_action_*, then client connection could be established. Then you still need to `wsmc_check_for_fault(WsXmlDocH response)` to check for server errors.
