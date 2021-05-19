## Release Process

1. Change Version for Release:

    ```
    mvn versions:set -DnewVersion=1.0.0
    git add .
    git commit -m "version set to 1.0.0 for release"
    git push
    ```

1. Trigger GitHub Release Action:

    ```
    git tag v1.0.0
    git push origin v1.0.0
    ```

    > _**Note:** Check https://status.maven.org/ before triggering the release! There could be a **maintenance** going on during the build, if that's the case, usually the `Publish packages to Maven Central` step will fail with **405 Not Allowed**._

1. Change Version for Development:

    ```
    mvn versions:set -DnewVersion=2.0.0-SNAPSHOT
    git add .
    git commit -m "version set to 2.0.0-SNAPSHOT for Development"
    git push
    ```

How-to
---

Delete Tag:

```
git tag -d v1.0.0
git push --delete origin v1.0.0
```
