### `Installation`
```bash
git clone https://github.com/lxRbckl/Project-Acta-Mea.git

cd Project-Acta-Mea

echo -e '#!/bin/bash\n\nnode ./hook/pre-commit.js' > .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```
*`What the following does; this installation for developer mode`*

---

### `Using Kubernetes`
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: acta-mea
spec:
  restartPolicy: Always
  containers:
    - name: acta-mea
      image: lxrbckl/project-acta-mea:latest
      env:
        - name: tokendiscord
          value: ""
        - name: tokenGitHub
          value: ""
```
*`What the following does; add more variables to override Dockerfile defaults`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-acta-mea/general)