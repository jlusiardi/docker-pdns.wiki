Welcome to the docker-pdns wiki!

## startup
```bash
docker run --name pdns_master2 -d --link pdns_db:db -e PROXY_DATA=server_names:${UIHOSTNAME},port:80 -e PDNS_MASTER=yes -e PDNS_SLAVE=yes -e PDNS_ALLOW_AXFR_IPS=${PETSCHGESIP} -p 53:53/tcp -p 53:53/udp docker-pdns:jl02
```