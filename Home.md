### `Docker Compose`
```yaml
version: '3.8'

services:
  am:
    image: lxrbckl/project-acta-mea:latest
    environment:
      - tokenOctokit=
      - tokenDiscord=

      - owner=
      - filepath=data.json
      - branch=
      - repository=

      - port=2375
      - hostIP=

      - guildId=
      - channelId=
      - applicationId=

x-global:
  pull: always
```
*`What the following does; add more variables to override Dockerfile defaults`*

### `Bootstrap Data`
```json
{
  "host" : {},
  "swarm" : {}
}
```
*` `*
---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-acta-mea/general)