## Promotion Of New Service Version(s)

### Release Branch

* **master**

### deck-armory

- Image: `armory/deck-armory:2026.12.08.21.33.43.main`
- Service VCS: [ff490611bfcbea953fbfeaf78edb03efc1b21404](https://github.com/armory-io/armory-extensions/commit/ff490611bfcbea953fbfeaf78edb03efc1b21404)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

Event Payload
```json
{
  "branch": "master",
  "services": [
    {
      "baseVcs": {
        "repo": {
          "orgName": "spinnaker",
          "repoName": "spinnaker",
          "type": "github"
        },
        "sha": ""
      },
      "details": {
        "baseService": "deck",
        "image": {
          "imageId": "sha256:60d3207bfa82b5f44d2a0dfb5d5a3cf954d44fe1e81587d2ba3f300fc99f2944",
          "repository": "armory/deck-armory",
          "tag": "2026.12.08.21.33.43.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "ff490611bfcbea953fbfeaf78edb03efc1b21404"
        }
      },
      "name": "deck-armory"
    }
  ],
  "stackFile": "stack.yml",
  "stackPath": "services"
}
```
