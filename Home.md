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
*`What the following does`*