## Basic Information
### System Parameters

| Operating System | Ubuntu Server 20.04 |
|---|---|
| CPU | 2C |
| Memory | 8G |

### Deployment Schematic
<img width="1014" alt="image" src="https://user-images.githubusercontent.com/30611190/191517756-77a5eb27-65a1-4eee-a4f7-0aae354f5eef.png">

### Network port assignment

| Components | Port | Capabilities |
|---|---|---|
| APISIX | 9080 | HTTP listen |
| APISIX | 9443 | HTTPS listen |
| APISIX  | 9091 9092 | Prometheus exporter |
| Prometheus | 9090 | Optional components |
| Grafana | 3000 | Optional components |
| APISIX Dashboard | 9000 | Dashboard（Optional components) |
| etcd | 2379 | etcd connect |
| web1 | 9081 | mock server web1 |
| web2 | 9082 | mock server web2 |

**Note**: You must ensure that these ports are not occupied by other processes. Detailed information can be found in https://github.com/apache/apisix-docker/blob/master/example/docker-compose.yml

## Steps
### 1. Install docker and docker-compose
Refer to https://docs.docker.com/engine/install/ubuntu/ install Docker

```bash
sudo apt-get update

sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
    
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

Install docker compose

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```

### 2. Deploy APISIX with docker compose
- Clone source code
```bash
sudo apt install git
git clone https://github.com/apache/apisix-docker.git
cd apisix-docker/example
```

- Start with docker compose
```bash
sudo docker-compose -p docker-apisix up -d
```

- Verify service status
```bash
sudo docker ps

CONTAINER ID   IMAGE                                 COMMAND                  CREATED              STATUS              PORTS                                                                                                                                                 NAMES
5b0782812d1d   apache/apisix:2.15.0-debian           "sh -c '/usr/bin/api…"   About a minute ago   Up About a minute   0.0.0.0:9080->9080/tcp, :::9080->9080/tcp, 0.0.0.0:9091-9092->9091-9092/tcp, :::9091-9092->9091-9092/tcp, 0.0.0.0:9443->9443/tcp, :::9443->9443/tcp   docker-apisix_apisix_1
3bd88590532b   apache/apisix-dashboard:2.13-alpine   "/usr/local/apisix-d…"   About a minute ago   Up About a minute   0.0.0.0:9000->9000/tcp, :::9000->9000/tcp                                                                                                             docker-apisix_apisix-dashboard_1
54e34c900017   bitnami/etcd:3.4.15                   "/opt/bitnami/script…"   About a minute ago   Up About a minute   0.0.0.0:2379->2379/tcp, :::2379->2379/tcp, 2380/tcp                                                                                                   docker-apisix_etcd_1
a0417d23d2df   nginx:1.19.0-alpine                   "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:9082->80/tcp, :::9082->80/tcp                                                                                                                 docker-apisix_web2_1
d98209fe41c7   prom/prometheus:v2.25.0               "/bin/prometheus --c…"   About a minute ago   Up About a minute   0.0.0.0:9090->9090/tcp, :::9090->9090/tcp                                                                                                             docker-apisix_prometheus_1
2c1385a541ac   nginx:1.19.0-alpine                   "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:9081->80/tcp, :::9081->80/tcp                                                                                                                 docker-apisix_web1_1
15eb682b9e47   grafana/grafana:7.3.7                 "/run.sh"                About a minute ago   Up About a minute   0.0.0.0:3000->3000/tcp, :::3000->3000/tcp                                                                                                             docker-apisix_grafana_1
```

### 3. Use limit-req plugin limits the number of requests
- Create a router and use docker-apisix_web1_1 as upstream, enable limit-req plugin.
Refer to https://apisix.apache.org/docs/apisix/plugins/limit-req/

```bash
curl http://127.0.0.1:9080/apisix/admin/routes/1 -H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -X PUT -d '
{
    "methods": ["GET"],
    "uri": "/",
    "plugins": {
        "limit-req": {
            "rate": 1,
            "burst": 0,
            "rejected_code": 503,
            "key_type": "var",
            "key": "remote_addr"
        }
    },
    "upstream": {
        "type": "roundrobin",
        "nodes": {
            "web1:80": 1
        }
    }
}'
```

This configuration is limited to 1 request per second, more than 1 request will be rejected, and a 503 status code will be returned.

```bash
curl http://127.0.0.1:9080/ -i

HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Content-Length: 10
Connection: keep-alive
Date: Tue, 20 Sep 2022 14:23:25 GMT
Server: APISIX/2.15.0
 
hello web1
```

```bash
for ((i=0; i<6; i++)); do
curl http://127.0.0.1:9080/ -s -o/dev/null -w 'status code: %{http_code}\n'
done

status code: 200
status code: 503
status code: 503
status code: 503
status code: 503
status code: 503
```

### 4. Use limit-count plugin limits the number of requests
- Change limit-req plugin to limit-count and send request
Refer to https://apisix.apache.org/docs/apisix/plugins/limit-count/

```bash
curl http://127.0.0.1:9080/apisix/admin/routes/1 -H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -X PUT -d '
{
    "methods": ["GET"],
    "uri": "/",
    "plugins": {
        "limit-count": {
            "count": 3,
            "time_window": 60,
            "rejected_code": 503,
            "key_type": "var",
            "key": "remote_addr"
        }
    },
    "upstream": {
        "type": "roundrobin",
        "nodes": {
            "web1:80": 1
        }
    }
}'
```

This configuration means that only 3 requests are allowed to pass within 60 seconds, any extra requests are rejected and a 503 status code is returned.

```bash
for ((i=0; i<6; i++)); do
curl http://127.0.0.1:9080/ -s -o/dev/null -w 'status code: %{http_code}\n'
done

status code: 200
status code: 200
status code: 200
status code: 503
status code: 503
status code: 503
```

### 5. Add another upstream and set Round Robin Algorithms
- Changing the routing configuration

```bash
curl http://127.0.0.1:9080/apisix/admin/routes/1 -H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -X PUT -d '
{
    "methods": ["GET"],
    "uri": "/",
    "upstream": {
        "type": "roundrobin",
        "nodes": {
            "web1:80": 1,
            "web2:80": 2
        }
    }
}'
```

We set the weight of web1 to 1 and the weight of web2 to 2.

```bash
for ((i=0; i<6; i++)); do
curl http://127.0.0.1:9080/
done

hello web2
hello web1
hello web2
hello web1
hello web2
hello web2
```

We can see that there are 2 responses from web1 and 4 responses from web2.

### 6. Verify Routing Match
Create two routes to match upstream services using absolute matching.

```bash
curl http://127.0.0.1:9080/apisix/admin/routes/2 -H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -X PUT -d '
{
    "methods": ["GET"],
    "uri": "/api/v1/web1",
    "upstream": {
        "type": "roundrobin",
        "nodes": {
            "web1:80": 1
        }
    }
}'
```

```bash
curl http://127.0.0.1:9080/apisix/admin/routes/3 -H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -X PUT -d '
{
    "methods": ["GET"],
    "uri": "/api/v1/web2",
    "upstream": {
        "type": "roundrobin",
        "nodes": {
            "web2:80": 1
        }
    }
}'
```

Now let's verify

```bash
curl http://127.0.0.1:9080/api/v1/web1 -i

HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Content-Length: 10
Connection: keep-alive
Date: Wed, 21 Sep 2022 02:33:24 GMT
Server: APISIX/2.15.0
 
hello web1
```

```bash
curl http://127.0.0.1:9080/api/v1/web2 -i

HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Content-Length: 10
Connection: keep-alive
Date: Wed, 21 Sep 2022 02:34:21 GMT
Server: APISIX/2.15.0
 
hello web2
```

You can see that different uri's are used to match the corresponding routes.

In addition to the most basic absolute matching, APISIX also supports a variety of more flexible matching methods, which can be found in:
https://apisix.apache.org/docs/apisix/admin-api/#route
https://apisix.apache.org/docs/apisix/terminology/route/
https://apisix.apache.org/docs/apisix/router-radixtree/

APISIX upstreams do not care about the specific implementation language. They only communicate through the API. In addition to creating the upstream with the route creation, you can also make the upstream in advance and bind it when creating the route.
https://apisix.apache.org/docs/apisix/terminology/upstream/
https://apisix.apache.org/docs/apisix/admin-api/#upstream

In addition, you can also use the APISIX Dashboard to manage resources, which can be opened by accessing port `127.0.0.1:9000` in your browser if you deploy it in the above way.

For concurrent request validation, APISIX is built on Nginx and Openresty, which inherently support this feature. You can refer to our benchmark test https://apisix.apache.org/docs/apisix/benchmark/

To install APISIX in EKS, you can refer to https://github.com/apache/apisix-helm-chart/issues/290#issuecomment-1241754762