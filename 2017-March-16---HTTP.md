# Topic
[Understanding the basics of HTTP](https://egghead.io/courses/understand-the-basics-of-http) by egghead.io

* Understand what an HTTP Request is
* Understand what an HTTP Response is
* Examine HTTP Message Bodies
* Use HTTP GET &amp; HEAD Methods
* Understand 2xx HTTP Status Code Responses
* Understand HTTP 3xx Redirection Response Codes
* Understand HTTP 4xx Client Error Response Codes
* Understand 5xx Server Error Response Codes
* Use HTTP POST Method
* Use HTTP DELETE Method
* Use HTTP PATCH Method
* Use HTTP OPTIONS Method

## I already knew
I knew a a HTTP request was a way to communicate with a server. That you can get, post, delete and update data.

## I learned
* That httpie is a handy little CMD line HTTP Client.

* That it's quicker to do a quick `head` request of a website to check the headers.
* * This will come in super hand for checking the `X-Frame-Options` and 'Access-Control-Allow-Origin' to confirm if a site allows cross origin domains so I can embed the site in an `<iframe>` in CanvasLMS.

For example:

```~ $ http head https://www.google.com.au/
HTTP/1.1 200 OK
Alt-Svc: quic=":443"; ma=2592000; v="36,35,34"
Cache-Control: private, max-age=0
Content-Encoding: gzip
Content-Type: text/html; charset=ISO-8859-1
Date: Wed, 15 Mar 2017 23:06:34 GMT
Expires: -1
P3P: CP="This is not a P3P policy! See https://www.google.com/support/accounts/answer/151657?hl=en for more info."
Server: gws
Set-Cookie: NID=99=O6f9dV4q0-TDHyAW5NYld6vXjuJyCvda618PuMRpFG_ULgvP8vY-zSKqsa56Mkm8R3CQjc4Q9nE3GGS6Af9m4HP1PwxvgH8f0qWedv-7siCPqaomtDuA18Y6VS_8yeSn; expires=Thu, 14-Sep-2017 23:06:34 GMT; path=/; domain=.google.com.au; HttpOnly
Transfer-Encoding: chunked
**X-Frame-Options: SAMEORIGIN**
X-XSS-Protection: 1; mode=block```

* I learned that the server codes are not as scary as I initially thought. 

* The OPTIONS method is SUPER helpful!!!

```
~ $ http -v options https://api.github.com
OPTIONS / HTTP/1.1
Accept: */*
Accept-Encoding: gzip, deflate
Connection: keep-alive
Content-Length: 0
Host: api.github.com
User-Agent: HTTPie/0.9.8

HTTP/1.1 204 No Content
Access-Control-Allow-Headers: Authorization, Content-Type, If-Match, If-Modified-Since, If-None-Match, If-Unmodified-Since, Accept-Encoding, X-GitHub-OTP, X-Requested-With
**Access-Control-Allow-Methods: GET, POST, PATCH, PUT, DELETE**
**Access-Control-Allow-Origin: ***
Access-Control-Expose-Headers: ETag, Link, X-GitHub-OTP, X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset, X-OAuth-Scopes, X-Accepted-OAuth-Scopes, X-Poll-Interval
Access-Control-Max-Age: 86400
Content-Security-Policy: default-src 'none'; base-uri 'self'; block-all-mixed-content; child-src render.githubusercontent.com; connect-src 'self' uploads.github.com status.github.com collector.githubapp.com api.github.com www.google-analytics.com github-cloud.s3.amazonaws.com; font-src assets-cdn.github.com; form-action 'self' github.com gist.github.com; frame-ancestors 'none'; img-src 'self' data: assets-cdn.github.com media.githubusercontent.com camo.githubusercontent.com identicons.github.com collector.githubapp.com avatars0.githubusercontent.com avatars1.githubusercontent.com avatars2.githubusercontent.com avatars3.githubusercontent.com github-cloud.s3.amazonaws.com; media-src 'none'; script-src assets-cdn.github.com; style-src 'unsafe-inline' assets-cdn.github.com
Date: Wed, 15 Mar 2017 23:12:40 GMT
Public-Key-Pins: max-age=5184000; pin-sha256="WoiWRyIOVNa9ihaBciRSC7XHjliYS9VwUGOIud4PB18="; pin-sha256="RRM1dGqnDFsCJXBTHky16vi1obOlCgFFn/yOhI/y+ho="; pin-sha256="k2v657xBsOVe1PQRwOsHsw3bsGT2VzIqz5K+59sNQws="; pin-sha256="K87oWBWM9UZfyddvDfoxL+8lpNyoUB2ptGtn0fv6G2Q="; pin-sha256="IQBnNBEiFuhj+8x6X8XLgh01V9Ic5/V3IRQLNFFc7v4="; pin-sha256="iie1VXtL7HzAMF+/PVPR9xzT80kQxdZeJ+zduCB3uj0="; pin-sha256="LvRiGEjRqfzurezaWuj8Wie2gyHMrW5Q06LspMnox7A="; includeSubDomains
Server: GitHub.com
Status: 204 No Content
Strict-Transport-Security: max-age=31536000; includeSubdomains; preload
Vary: Accept-Encoding
X-Content-Type-Options: nosniff
**X-Frame-Options: deny**
X-GitHub-Request-Id: 51E5:356C:CD9E294:F4BE6AB:58C9CA68
X-Served-By: 76d9828c7e4f1d910f7ba069e90ce976
X-XSS-Protection: 1; mode=block
```

## I still want to know/do

- [ ] the syntax for posting forms
- [ ] he talks about caching HTTP requests in the browser. Find out more about this
- [ ] write a template of each method in ruby and javascript.