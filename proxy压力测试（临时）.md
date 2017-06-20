3台主机：
 http-server，nginx-lb，swanproxy-lb 分别1核2G。

并调整如下参数：
### sysctl setup 
```
sysctl -w fs.file-max="9999999"
sysctl -w fs.nr_open="9999999"
sysctl -w net.core.netdev_max_backlog="4096"
sysctl -w net.core.rmem_max="16777216"
sysctl -w net.core.somaxconn="65535"
sysctl -w net.core.wmem_max="16777216"
sysctl -w net.ipv4.ip_local_port_range="1025       65535"
sysctl -w net.ipv4.tcp_fin_timeout="30"
sysctl -w net.ipv4.tcp_keepalive_time="30"
sysctl -w net.ipv4.tcp_max_syn_backlog="20480"
sysctl -w net.ipv4.tcp_max_tw_buckets="400000"
sysctl -w net.ipv4.tcp_no_metrics_save="1"
sysctl -w net.ipv4.tcp_syn_retries="2"
sysctl -w net.ipv4.tcp_synack_retries="2"
sysctl -w net.ipv4.tcp_tw_recycle="1"
sysctl -w net.ipv4.tcp_tw_reuse="1"
sysctl -w vm.min_free_kbytes="65536"
sysctl -w vm.overcommit_memory="1"
ulimit -n 9999999
```

### http-server （192.168.1.221，2G，1核）
```bash
docker run -d --name=httptest1 -p 31001:80 -p 41001:443 bbklab/httptest
docker run -d --name=httptest2 -p 31002:80 -p 41002:443 bbklab/httptest
docker run -d --name=httptest3 -p 31003:80 -p 41003:443 bbklab/httptest
docker run -d --name=httptest4 -p 31004:80 -p 41004:443 bbklab/httptest
docker run -d --name=httptest5 -p 31005:80 -p 41005:443 bbklab/httptest
```

### swan-proxy-lb  （192.168.1.222，2G，1核）
```bash
# start swan proxy
nohup ./swan agent \
        --listen-addr=:9998 \
        --dns-listen-addr=:53 \
        --gateway-listen-addr=:80 \
        --gateway-advertise-ip=192.168.1.222 \
        --gateway-tls-listen-addr=:443 \
        --gateway-tls-cert-file=certs/server.crt \
        --gateway-tls-key-file=certs/server.key \
        --log-level=debug \
        > agent.log 2>&1 &

# add upstream & backend
url="http://localhost:9998/proxy/upstreams"
curl -XPUT $url -d '{"upstream":{"name":"xxx-default-zgz-datamanmesos","alias":"g.cn","listen":":81"},"backend":{"id":"1-xxx-default-zgz-datamanmesos","ip":"192.168.1.221","port":31001,"version":"1496706111228860282","weihgt":100}}'
curl -XPUT $url -d '{"upstream":{"name":"xxx-default-zgz-datamanmesos","alias":"g.cn","listen":":81"},"backend":{"id":"2-xxx-default-zgz-datamanmesos","ip":"192.168.1.221","port":31002,"version":"1496706111228860282","weihgt":100}}'
curl -XPUT $url -d '{"upstream":{"name":"xxx-default-zgz-datamanmesos","alias":"g.cn","listen":":81"},"backend":{"id":"3-xxx-default-zgz-datamanmesos","ip":"192.168.1.221","port":31003,"version":"1496706111228860282","weihgt":100}}'
curl -XPUT $url -d '{"upstream":{"name":"xxx-default-zgz-datamanmesos","alias":"g.cn","listen":":81"},"backend":{"id":"4-xxx-default-zgz-datamanmesos","ip":"192.168.1.221","port":31004,"version":"1496706111228860282","weihgt":100}}'
curl -XPUT $url -d '{"upstream":{"name":"xxx-default-zgz-datamanmesos","alias":"g.cn","listen":":81"},"backend":{"id":"5-xxx-default-zgz-datamanmesos","ip":"192.168.1.221","port":31005,"version":"1496706111228860282","weihgt":100}}'

# test
curl http://localhost:81/hello
```

### nginx-lb  （192.168.1.223，2G，1核）

```bash
# nginx -T 
user nginx nginx;
worker_processes 8;
error_log /var/log/nginx/error_log info;

events {
	worker_connections 4096;
	use epoll;
}

http {
	upstream backend {
		server 192.168.1.221:31001 weight=100;
		server 192.168.1.221:31002 weight=100;
		server 192.168.1.221:31003 weight=100;
		server 192.168.1.221:31004 weight=100;
		server 192.168.1.221:31005 weight=100;
	}

	server {
		listen 80;
		location / {
			proxy_pass http://backend;
		}
	}

	upstream backendtls {
		server 192.168.1.221:41001 weight=100;
		server 192.168.1.221:41002 weight=100;
		server 192.168.1.221:41003 weight=100;
		server 192.168.1.221:41004 weight=100;
		server 192.168.1.221:41005 weight=100;
	}

	server {
		listen 443;
		ssl on;
		ssl_certificate  	/etc/nginx/certs/server.crt; 
		ssl_certificate_key  	/etc/nginx/certs/server.key;
		location / {
			proxy_pass https://backendtls;
		}
	}
}

# test
curl http://localhost:80/hello
```

### stress
使用 [httpstress](http://bbklab.net:81/tmp/httpstress) 进行压测

```bash
客户端为了防止过多的time wait连接导致客户端端口耗尽问题，(connect: can't assign requested address)
需要配置参数：
sysctl -w net.ipv4.tcp_timestamps＝1
sysctl -w net.ipv4.tcp_tw_recycle＝1

nginx:
./httpstress  -c 500 -d 60s -u http://192.168.1.223:80/hello
{
    "200": 31638,
    "error": 5272,
    "rate": 527,
    "succ": 31638,
    "total": 36910
}

./httpstress  -c 300 -d 300s -u http://192.168.1.223:80/hello
{
    "200": 113582,
    "error": 36267,
    "rate": 378,
    "succ": 113582,
    "total": 149848
}


swan-proxy
./httpstress  -c 500 -d 60s -u http://192.168.1.222:81/hello
{
    "200": 28467,
    "error": 5801,
    "rate": 474,
    "succ": 28467,
    "total": 34268
}

./httpstress  -c 300 -d 300s -u http://192.168.1.222:81/hello
{
    "200": 112847,
    "error": 34090,
    "rate": 376,
    "succ": 112847,
    "total": 146937
}
```