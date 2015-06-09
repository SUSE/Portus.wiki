# Push against the registry

The client has never been registered against portus.

## Debug output of registry

```
DEBU[0046] authorizing request                           app.id=77025f19-3966-434b-b36f-3652f34417f3 http.request.host=registry.test.lan:5000 http.request.id=9511d2d3-cd49-435c-b306-09c09378f5e6 http.request.method=GET http.request.remoteaddr=192.168.1.4:55556 http.request.uri=/v2/ http.request.useragent=docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64
ERRO[0046] error authorizing context: authorization token required  app.id=77025f19-3966-434b-b36f-3652f34417f3 http.request.host=registry.test.lan:5000 http.request.id=9511d2d3-cd49-435c-b306-09c09378f5e6 http.request.method=GET http.request.remoteaddr=192.168.1.4:55556 http.request.uri=/v2/ http.request.useragent=docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64
INFO[0046] response completed                            app.id=77025f19-3966-434b-b36f-3652f34417f3 http.request.host=registry.test.lan:5000 http.request.id=9511d2d3-cd49-435c-b306-09c09378f5e6 http.request.method=GET http.request.remoteaddr=192.168.1.4:55556 http.request.uri=/v2/ http.request.useragent=docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64 http.response.contenttype=application/json; charset=utf-8 http.response.duration=5.972206ms http.response.written=0
192.168.1.4 - - [13/Apr/2015:08:38:14 +0000] "GET /v2/ HTTP/1.1" 401 114 "" "docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64"
DEBU[0046] authorizing request                           app.id=77025f19-3966-434b-b36f-3652f34417f3 http.request.host=registry.test.lan:5000 http.request.id=11415935-b4d1-479c-9bfc-4c6de54e7d48 http.request.method=GET http.request.remoteaddr=192.168.1.4:55559 http.request.uri=/v2/ http.request.useragent=docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64
ERRO[0046] error authorizing context: authorization token required  app.id=77025f19-3966-434b-b36f-3652f34417f3 http.request.host=registry.test.lan:5000 http.request.id=11415935-b4d1-479c-9bfc-4c6de54e7d48 http.request.method=GET http.request.remoteaddr=192.168.1.4:55559 http.request.uri=/v2/ http.request.useragent=docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64
INFO[0046] response completed                            app.id=77025f19-3966-434b-b36f-3652f34417f3 http.request.host=registry.test.lan:5000 http.request.id=11415935-b4d1-479c-9bfc-4c6de54e7d48 http.request.method=GET http.request.remoteaddr=192.168.1.4:55559 http.request.uri=/v2/ http.request.useragent=docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64 http.response.contenttype=application/json; charset=utf-8 http.response.duration=6.90064ms http.response.written=0
192.168.1.4 - - [13/Apr/2015:08:38:14 +0000] "GET /v2/ HTTP/1.1" 401 114 "" "docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64"
```

## Debug on portus

```
{"scope"=>"repository:busybox:pull,push", "service"=>"registry.test.lan"}
192.168.1.4 - - [13/Apr/2015:08:40:44 +0000] "GET /v2/token?scope=repository%3Abusybox%3Apull%2Cpush&service=registry.test.lan HTTP/1.1" 200 11 0.0154
```


## Message on the client

We can ignore that, it happens because portus doesn't do anything at all.

```
vagrant@client:~> docker push registry.test.lan:5000/busybox
The push refers to a repository [registry.test.lan:5000/busybox] (len: 1)

FATA[0000] Error pushing to registry: unable to decode token response: invalid character 'h' looking for beginning of value 
```

# Login

To push data to the previous implementation of the registry users had to create an account on DockerHub. This operation was done using the `docker login` sub-command.

This is what happens when we run the following command on the client:

```
docker login -u flavio -p foo -e fcastelli@suse.com registry.test.lan:5000
FATA[0000] Error response from daemon: no successful auth challenge for http://registry.test.lan:5000/v2/ - errors: [unable to decode token response: invalid character 'h' looking for beginning of value]
```
## Debug on portus

```{"account"=>"flavio", "service"=>"registry.test.lan"}
192.168.1.4 - - [13/Apr/2015:08:45:07 +0000] "GET /v2/token?account=flavio&service=registry.test.lan HTTP/1.1" 200 11 0.0154
```

Note well: the `v2/token` endpoint is still being used. The password doesn't seem to be sent.

## Debug on registry

```
DEBU[0503] authorizing request                           app.id=77025f19-3966-434b-b36f-3652f34417f3 http.request.host=registry.test.lan:5000 http.request.id=a25a88c0-e952-41ff-a33d-8200e44511eb http.request.method=GET http.request.remoteaddr=192.168.1.4:55578 http.request.uri=/v2/ http.request.useragent=docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64
ERRO[0503] error authorizing context: authorization token required  app.id=77025f19-3966-434b-b36f-3652f34417f3 http.request.host=registry.test.lan:5000 http.request.id=a25a88c0-e952-41ff-a33d-8200e44511eb http.request.method=GET http.request.remoteaddr=192.168.1.4:55578 http.request.uri=/v2/ http.request.useragent=docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64
INFO[0503] response completed                            app.id=77025f19-3966-434b-b36f-3652f34417f3 http.request.host=registry.test.lan:5000 http.request.id=a25a88c0-e952-41ff-a33d-8200e44511eb http.request.method=GET http.request.remoteaddr=192.168.1.4:55578 http.request.uri=/v2/ http.request.useragent=docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64 http.response.contenttype=application/json; charset=utf-8 http.response.duration=6.149431ms http.response.written=0
192.168.1.4 - - [13/Apr/2015:08:45:51 +0000] "GET /v2/ HTTP/1.1" 401 114 "" "docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64"
```

## Network session

Network traffic captured on the registry (thanks to tcpdump and wireshark - note well, the registry was listening on port 80):
```
GET /v2/ HTTP/1.1
Host: registry.test.lan
User-Agent: docker/1.6.0-rc5 go/go1.4.2 git-commit/fc4825d kernel/3.16.6-2-default os/linux arch/amd64
Accept-Encoding: gzip

HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8
Docker-Distribution-Api-Version: registry/2.0
Www-Authenticate: Bearer realm="http://portus.test.lan:5000/v2/token",service="registry.test.lan"
Date: Mon, 13 Apr 2015 09:30:17 GMT
Content-Length: 114

{"errors":[{"code":"UNAUTHORIZED","message":"access to the requested resource is not authorized","detail":null}]}
```

It looks like *all* the requests sent to the registry are placed behind the authentication wall. The login request is not even initiated, everything halts as soon as the `GET /v2` request is sent.

## To do

Login/logout: allowed names, creating the admin user/normal users, etc.
