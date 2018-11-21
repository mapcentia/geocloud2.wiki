## Create overlay network
`docker network create --driver overlay traefik-net`

## Create files

### gc2.env
```shell
GC2_PASSWORD=hawk2000
TIMEZONE=CET
LOCALE=en_US.UTF-8
```
## gc2.yml
```yaml
version: '3'

networks:
  traefik-net:
    external: true
  internal:
    external: false

services:

  gc2core:
    image: mapcentia/gc2core
    privileged: true
    volumes:
      - gc2core_var_www_geocloud2:/var/www/geocloud2
      - gc2core_var_log:/var/log
      - gc2core_var_lib_php_sessions:/var/lib/php/sessions    
    env_file:
      - gc2.env
    deploy:
     labels:
      - traefik.backend=swarm.gc2.io
      - traefik.frontend.rule=Host:swarm.gc2.io
      - traefik.port=80    
      - traefik.backend.loadbalancer.swarm=true
      - traefik.docker.network=traefik-net
      - traefik.frontend.passHostHeader=true
    networks:
      - internal
      - traefik-net

  mapcache:
    image: mapcentia/mapcache
    networks:
      - internal
    volumes:
      - gc2core_var_www_geocloud2:/var/www/geocloud2
      - mapcache_etc_apache2_sites-enabled:/etc/apache2/sites-enabled

volumes:
    gc2core_var_www_geocloud2:
      driver: cloudstor:aws
      driver_opts:
        backing: shared
    gc2core_var_log:
      driver: cloudstor:aws
      driver_opts:
        backing: shared
    gc2core_var_lib_php_sessions:
      driver: cloudstor:aws                         
      driver_opts:                                  
        backing: shared 

    mapcache_etc_apache2_sites-enabled:
      driver: cloudstor:aws      
      driver_opts:               
        backing: shared`
```
### traefik.toml
```toml
logLevel = "DEBUG"
defaultEntryPoints = ["http", "https"]

[web]

[entryPoints]
  [entryPoints.http]
  address = ":80"
  [entryPoints.https]
  address = ":443"
    [entryPoints.https.tls]

[acme]
  email = "mh@mapcentia.com"
  storage = "acme.json"
  entryPoint = "https"
  OnHostRule = true

[acme.httpChallenge]
  entryPoint = "http"

[docker]
  domain = "traefik"
  watch = true
  swarmmode = true

```
## traefik.yml
```yaml
version: '3.3'

networks:
  traefik-net:
    external: true

configs:
  traefik.toml:
    file: ./traefik.toml

services:

  traefik:
    image: traefik
    ports:
      - "80:80"
      - "8080:8080"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /home/docker/acme.json:/acme.json
    configs:
      - source: traefik.toml
        target: /etc/traefik/traefik.toml
    labels:
      - "traefik.enable=false"
    networks:
      - traefik-net
 
    deploy:
      replicas: 1
      placement:
        constraints: [node.role == manager]   
```
## Deploy
### Traefik
`docker deploy -c traefik.yml traefik`
### GC2
`docker deploy -c gc2.yml gc2`
## Scale services
`docker service scale gc2_gc2core=3`   
`docker service scale gc2_mapccache=3`

