## Reverse proxy

### What is reverse proxy?

Proxy is an agent to let you access many servers.
Reverse proxy is an agent to let many clients to access one dedicate server.

### How reverse proxy works

#### Send request

client --> Reverse proxy --> server

Reverse proxy will perform translation when get request from client.

- check whether the request from client side is for a reverse proxy. Nginx configuration: _domain_ , _location_ .
- translate the request to the request to host. Nginx config: _proxyPass_ , _proxy_set_header_ .
- send the translated request to server

#### receive response

client <-- Reverse proxy <-- server

After the request is sent to server, the server will response to reverse proxy. Reverse proxy need to translate the response and send it to client

- links in the response need to be replaced to the link of reverse proxy. Nginx config: _sub_filter_, or enhanced _subs_filter_
- If there is redirect response from server, need to configure _proxy_redirect_

### Handle subfolder with reverse proxy

It is easy to setup a reverse proxy on a domain name or sub domain name. But to use a subfolder (<https://proxy/subfolder/>) need to handle [[relative link]] of the response.
In such case, _sub_filter_ should be used to avoid wrong link. When response is returned from server, the links should be replaced by local URL. It is not easy to find all because some of the links might via script or actions.

#### Example

The target: when visit <https://proxy_server/AAAA/> visit www.google.com

```
 location  /AAAA/ {
     proxy_pass https://www.google.com/; # the last '/' is must. otherwise the URL will become https://www.google.com/AAAA/
     proxy_set_header Host "www.google.com";
     proxy_set_header Referer $http_referer;
     proxy_set_header X-Real-IP $remote_addr;
     proxy_set_header User-Agent $http_user_agent;
     proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
     proxy_set_header X-Forwarded-Proto https;
     proxy_set_header Accept-Encoding ""; #no zip of response contents. Otherwise, sub_filter will not work
     sub_filter_types text/css text/html text/xml text/javascript;
     sub_filter '"/' '"/AAAA/'; # replace relative URL,  direct them to https://proxy_server/AAAA/
     sub_filter_once off; # replace all matched, not just once
 }
