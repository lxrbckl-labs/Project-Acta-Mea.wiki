## Docker Compose

*`docker-compose.yml`*
> `variable` **`required?`** `variable purpose`
```yml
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

---

### `Bootstrap Data`
*`data.json`*
> `variable` **`required?`** `variable purpose`
```json
{
  "host" : {},
  "swarm" : {}
}
```

---

## Resources
[`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-acta-mea/general)