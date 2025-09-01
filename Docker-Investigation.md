# Docker Inspect jq Commands

Notes
•	Replace <container_id> with your actual container ID (e.g., 048d08e36c5b)
•	The -r flag outputs raw strings without JSON quotes
•	For arrays like ports and mounts, you may want to pipe through additional formatting
•	Some properties might be null/empty depending on your container configuration

# Individual Property Extraction

Name
```docker inspect <container_id> | jq -r '.[0].Name'```

Name (for all running containers)
```
for container in $(docker ps -q); do
  echo "Container ID: $container"
  docker inspect $container | jq -r '.[0].Name'
  echo "---"
done
```
State and StartedAt

```docker inspect <container_id> | jq -r '.[0].State | "Status: \(.Status), StartedAt: \(.StartedAt)"'```

NetworkMode and PortBindings

```docker inspect <container_id> | jq -r '.[0].HostConfig | "NetworkMode: \(.NetworkMode), PortBindings: \(.PortBindings)"'```

HostIp and HostPort from PortBindings

```docker inspect <container_id> | jq -r '.[0].HostConfig.PortBindings | to_entries[] | "\(.key): HostIp=\(.value[0].HostIp), HostPort=\```
(.value[0].HostPort)"'

Mounts
```docker inspect <container_id> | jq -r '.[0].Mounts'```

Config Hostname

```docker inspect <container_id> | jq -r '.[0].Config.Hostname'```

Config Image

```docker inspect <container_id> | jq -r '.[0].Config.Image'```

NetworkSettings Ports (all ports with HostIP and HostPort)

```docker inspect <container_id> | jq -r '.[0].NetworkSettings.Ports | to_entries[] | "\(.key): " + (.value[] | "HostIp=\(.HostIp), HostPort=\(.HostPort)")'```

NetworkSettings IPAddress

```docker inspect <container_id> | jq -r '.[0].NetworkSettings.IPAddress'```

# Combined Commands Summary

```docker inspect <container_id> | jq -r '.[0] | "Name: \(.Name), Status: \(.State.Status), StartedAt: \(.State.StartedAt), NetworkMode: \(.HostConfig.NetworkMode), Hostname: \(.Config.Hostname), Image: \(.Config.Image), IPAddress: \(.NetworkSettings.IPAddress)"'```

# Port information detailed

docker inspect <container_id> | jq -r '.[0] | "Container: \(.Name)" as $name | .NetworkSettings.Ports | to_entries[] | "\($name) - Port \(.key): " + (.value[] | "HostIp=\(.HostIp), HostPort=\(.HostPort)")'

```#!/bin/bash
for container in $(docker ps -q); do
  echo "Container ID: $container"
 docker inspect $container  | jq -r '.[0] | "Container: \(.Name)" as $name | .NetworkSettings.Ports | to_entries[] | "\($name) - Port \(.key): " + (.value[] | "HostIp=\(.HostIp), HostPort=\(.HostPort)")'
done
```

# Complete summary
```
docker inspect <container_id> | jq -r '.[0] | {
  name: .Name,
  status: .State.Status,
  startedAt: .State.StartedAt,
  networkMode: .HostConfig.NetworkMode,
  hostname: .Config.Hostname,
  image: .Config.Image,
  ipAddress: .NetworkSettings.IPAddress,
  ports: (.NetworkSettings.Ports | to_entries | map({port: .key, bindings: .value})),
  mounts: .Mounts
}'
```


