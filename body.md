## Promotion Of New Service Version(s)

### Release Branch

* **master**

### clouddriver-armory

- Image: `armory/clouddriver-armory:2026.12.18.18.51.48.main`
- Service VCS: [7ae2ede670bd8eb1395a43123a312c4bc629950e](https://github.com/armory-io/armory-extensions/commit/7ae2ede670bd8eb1395a43123a312c4bc629950e)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### gate-armory

- Image: `armory/gate-armory:2026.12.18.18.51.48.main`
- Service VCS: [7ae2ede670bd8eb1395a43123a312c4bc629950e](https://github.com/armory-io/armory-extensions/commit/7ae2ede670bd8eb1395a43123a312c4bc629950e)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### kayenta-armory

- Image: `armory/kayenta-armory:2026.12.18.18.51.48.main`
- Service VCS: [7ae2ede670bd8eb1395a43123a312c4bc629950e](https://github.com/armory-io/armory-extensions/commit/7ae2ede670bd8eb1395a43123a312c4bc629950e)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### orca-armory

- Image: `armory/orca-armory:2026.12.18.18.51.48.main`
- Service VCS: [7ae2ede670bd8eb1395a43123a312c4bc629950e](https://github.com/armory-io/armory-extensions/commit/7ae2ede670bd8eb1395a43123a312c4bc629950e)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### rosco-armory

- Image: `armory/rosco-armory:2026.12.18.18.51.48.main`
- Service VCS: [7ae2ede670bd8eb1395a43123a312c4bc629950e](https://github.com/armory-io/armory-extensions/commit/7ae2ede670bd8eb1395a43123a312c4bc629950e)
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
        "baseService": "clouddriver",
        "image": {
          "imageId": "sha256:05b7d6e80e6e1d763df0126310de64c5c4f8d532c5257b7028a288b18f003ccc",
          "repository": "armory/clouddriver-armory",
          "tag": "2026.12.18.18.51.48.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "7ae2ede670bd8eb1395a43123a312c4bc629950e"
        }
      },
      "name": "clouddriver-armory"
    },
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
        "baseService": "gate",
        "image": {
          "imageId": "sha256:374cdc134c188c8da5941253af35ad368f14987933aa37022f7480752df095f7",
          "repository": "armory/gate-armory",
          "tag": "2026.12.18.18.51.48.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "7ae2ede670bd8eb1395a43123a312c4bc629950e"
        }
      },
      "name": "gate-armory"
    },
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
        "baseService": "kayenta",
        "image": {
          "imageId": "sha256:90c16734b9557a9f1b94b85ce8e7019ed8c5356a12ae405a10f96581ce3902e1",
          "repository": "armory/kayenta-armory",
          "tag": "2026.12.18.18.51.48.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "7ae2ede670bd8eb1395a43123a312c4bc629950e"
        }
      },
      "name": "kayenta-armory"
    },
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
        "baseService": "orca",
        "image": {
          "imageId": "sha256:546388f133fd8c336e8f3bf4873ce484165dba6a7ec0681e62f6d15dc218ecf7",
          "repository": "armory/orca-armory",
          "tag": "2026.12.18.18.51.48.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "7ae2ede670bd8eb1395a43123a312c4bc629950e"
        }
      },
      "name": "orca-armory"
    },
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
        "baseService": "rosco",
        "image": {
          "imageId": "sha256:c643f174b1ba16a45f70bf058b3f03b95ece64197e66a1229619c35ac0d885c0",
          "repository": "armory/rosco-armory",
          "tag": "2026.12.18.18.51.48.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "7ae2ede670bd8eb1395a43123a312c4bc629950e"
        }
      },
      "name": "rosco-armory"
    }
  ],
  "stackFile": "stack.yml",
  "stackPath": "services"
}
```
