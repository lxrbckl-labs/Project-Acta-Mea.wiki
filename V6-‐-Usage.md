


## Docker Compose

*`docker-compose.yml`*
> `variable` **`required?`** `variable purpose`
```yml
version: '3.8'

services:
  am:
    image: lxrbckl/project-acta-mea:latest
    environment:
      - tokenDiscord=
      - tokenOctokit=

      - guildId=
      - channelId=
      - applicationId=

      - port=
      - branch=
      - owner=
      - host=
      - repository=
      - file=
      - serviceAliasesURL=
```

---

## Resources
[`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-acta-mea/general)