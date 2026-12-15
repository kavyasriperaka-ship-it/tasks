# task1.1
Request URL - https://ogs.google.com/u/0/widget/accountcc=1&dpi=89978449&eom=1&origin=https%3A%2F%2Fwww.google.com&cn=account&pid=1&spid=1
Request method - POST
Status code - 200 OK
content-type - text/html; charset=utf-8
server - ESF
cache-control - max-age=0

# task1.2
C:\Users\kavya>curl -v http://example.com
* Host example.com:80 was resolved.
* IPv6: 2606:4700:9ae5:72db:f23b:f:ef6b:ff98
* IPv4: 104.20.23.154, 172.66.147.243
*   Trying [2606:4700:9ae5:72db:f23b:f:ef6b:ff98]:80...
* Connected to example.com (2606:4700:9ae5:72db:f23b:f:ef6b:ff98) port 80
* using HTTP/1.x
> GET / HTTP/1.1
> Host: example.com
> User-Agent: curl/8.13.0
> Accept: */*
>
* Request completely sent off
< HTTP/1.1 200 OK
< Date: Tue, 15 Dec 2026 06:19:12 GMT
< Content-Type: text/html; charset=utf-8
< Transfer-Encoding: chunked
< Connection: keep-alive
< Server: cloudflare
< Last-Modified: Sat, 12 Dec 2026 13:58:34 GMT
< Allow: GET, HEAD
< Accept-Ranges: bytes
< Age: 2
< cf-cache-status: HIT
< CF-RAY: a6a355d8ab5c3689-FRA
< alt-svc: h3=":443"; ma=86400
<
<!doctype html><html lang=en><head><meta charset=utf-8><link rel=icon href=data:,><meta name=viewport content="width=device-width,initial-scale=1"><title>Example Domain</title><style>html{color-scheme:light dark;background:light-dark(#eee,#222)}body{font:16px/1.6 system-ui,sans-serif;max-width:26em;margin:auto;padding:25vh 2em 2em;text-align:center}</style></head><body><p>This domain is for use in documentation examples without needing permission. This is not a service; avoid relying on it for testing and monitoring purposes.</p><script src=/s.js></script></body></html>
* Connection #0 to host example.com left intact

C:\Users\kavya>curl -I http://example.com
HTTP/1.1 200 OK
Date: Tue, 15 Dec 2026 06:21:08 GMT
Content-Type: text/html; charset=utf-8
Connection: keep-alive
Server: cloudflare
Last-Modified: Sat, 12 Dec 2026 13:58:34 GMT
Allow: GET, HEAD
Accept-Ranges: bytes
Age: 8
cf-cache-status: HIT
CF-RAY: a6a358b05fa95d99-FRA
alt-svc: h3=":443"; ma=86400


C:\Users\kavya>curl -v -X POST -d "name=Ali" \
Note: Unnecessary use of -X or --request, POST is already inferred.
* URL rejected: Bad hostname
* closing connection #-1
curl: (3) URL rejected: Bad hostname

C:\Users\kavya>curl -v -X POST -d "name=Ali" \http://httpbin.org/post
Note: Unnecessary use of -X or --request, POST is already inferred.
* URL rejected: Port number was not a decimal number between 0 and 65535
* closing connection #-1
curl: (3) URL rejected: Port number was not a decimal number between 0 and 65535

C:\Users\kavya>curl -v -X POST -d "name=Ali" \      http://httpbin.org/post
Note: Unnecessary use of -X or --request, POST is already inferred.
* URL rejected: Bad hostname
* closing connection #-1
curl: (3) URL rejected: Bad hostname
Note: Unnecessary use of -X or --request, POST is already inferred.
* Host httpbin.org:80 was resolved.
* IPv6: 2600:1f18:2da1:d400:5c03:f07e:e0be:7edd, 2600:1f18:2da1:d402:54c2:29a8:4a48:2547, 2600:1f18:2da1:d401:3bc4:1b7d:6e3d:8acb
* IPv4: 44.209.237.184, 3.221.253.123, 54.172.45.38
*   Trying [2600:1f18:2da1:d400:5c03:f07e:e0be:7edd]:80...
*   Trying 44.209.237.184:80...
* Connected to httpbin.org (2600:1f18:2da1:d400:5c03:f07e:e0be:7edd) port 80
* using HTTP/1.x
> POST /post HTTP/1.1
> Host: httpbin.org
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Length: 8
> Content-Type: application/x-www-form-urlencoded
>
* upload completely sent off: 8 bytes
< HTTP/1.1 200 OK
< access-control-allow-credentials: true
< access-control-allow-origin: *
< access-control-expose-headers: Retry-After, RateLimit, RateLimit-Policy, WWW-Authenticate
< content-length: 392
< content-type: application/json
< x-content-type-options: nosniff
< date: Tue, 15 Dec 2026 06:24:43 GMT
<
{
  "args": {},
  "headers": {
    "Accept": "*/*",
    "Content-Length": "8",
    "Content-Type": "application/x-www-form-urlencoded",
    "Host": "httpbin.org",
    "User-Agent": "curl/8.13.0"
  },
  "method": "POST",
  "origin": "2409:408c:1e01:8d72:f03b:3eac:44a6:c93f",
  "url": "http://httpbin.org/post",
  "data": "",
  "files": {},
  "form": {
    "name": "Ali"
  },
  "json": null
}
* Connection #0 to host httpbin.org left intact

C:\Users\kavya>
