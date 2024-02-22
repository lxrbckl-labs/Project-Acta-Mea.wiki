### `Docker Compose`
```yaml
version: '3.8'

services:
  am:
    image: lxrbckl/project-acta-mea:latest
    environment:
      - owner=
      - filepath=
      - branch=
      - guildId=
      - repository=
      - applicationId=
      - tokenGitHub=
      - tokenDiscord=
```
*`What the following does; add more variables to override Dockerfile defaults`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-acta-mea/general)