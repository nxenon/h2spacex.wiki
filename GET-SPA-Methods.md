# Single Packet Attack in GET Requests
although Single Packet Attack in GET Requests is not like POST Requests, there are some methods which can help you exploit in some cases.

## Content-Length: 1 Method
Some servers `wait` when they see `Content-Length` Header in GET requests, so that you can use this method to exploit the attack.

Send Multiple Requests like this:
```
.
content-length: 1
OTHER_HEADERS
.
```

And send a DATA frame containing 1 byte for each request in a single packet.

## X-Method-Override Method

### X-Method-Override or X-HTTP-Method-Override Header
Send POST request with `x-method-override` or `x-http-method-override` headers and send 1 byte in a DATA frame for each request.

```
:method: POST
OTHER_HEADERS
x-method-override: GET
+
DATA_FRAME
.
```

### X-Method-Override or X-HTTP-Method-Override URL Parameter
Send POST request with `x-method-override` or `x-http-method-override` URL parameters and send 1 byte in a DATA frame for each request.

```
:method: POST
:path: /path?x-method-override=GET
OTHER_HEADERS
+
DATA_FRAME
.
```
