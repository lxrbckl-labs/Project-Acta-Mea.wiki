### `Docker Compose`
```yaml
version: '3.8'

services:
  acta-mea:
    image: lxrbckl/project-acta-mea:latest
    environment:
      - tokenGitHub=
      - tokenDiscord=
```
*`What the following does; add more variables to override Dockerfile defaults`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-acta-mea/general)