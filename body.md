## Promotion Of New Service Version(s)

### Release Branch

* **master**

### deck-armory

- Image: `armory/deck-armory:2026.12.30.18.49.11.main`
- Service VCS: [b9df2992db3a9e6df107c063ac4ef9ee3ad5ff5b](https://github.com/armory-io/armory-extensions/commit/b9df2992db3a9e6df107c063ac4ef9ee3ad5ff5b)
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
          "imageId": "sha256:1a1a08b73cd0239ee06d2bd0e6503d4a7300540abcd9c638164e7af274286cee",
          "repository": "armory/deck-armory",
          "tag": "2026.12.30.18.49.11.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "b9df2992db3a9e6df107c063ac4ef9ee3ad5ff5b"
        }
      },
      "name": "deck-armory"
    }
  ],
  "stackFile": "stack.yml",
  "stackPath": "services"
}
```
