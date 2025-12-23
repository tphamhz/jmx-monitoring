# Setup
`docker compose up -d`

Grafana http://localhost:3000 (admin/password)

Prometheus http://localhost:9090

MC http://localhost:8081


## Add cluster dev2 to MC

```
docker compose exec -it management-center bash
bin/hz-mc conf cluster add --client-config=/opt/mc/clients/dev2-client.yaml
```

## WAN
Insert data to dev1 for WAN replication dev1 -> dev2

```
for i in {1..100}; do clc -c dev1.yaml  map set  --name m1 $i value-$i --quiet; done && echo OK
```

dev1.yaml
```
cluster:
  name: "dev1"
  address: "localhost:5701"
```