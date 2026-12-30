## Promotion Of New Service Version(s)

### Release Branch

* **master**

### clouddriver-armory

- Image: `armory/clouddriver-armory:2026.12.30.18.06.58.main`
- Service VCS: [761be7a471f742d7262cfc49d701fed6ded6b60c](https://github.com/armory-io/armory-extensions/commit/761be7a471f742d7262cfc49d701fed6ded6b60c)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### echo-armory

- Image: `armory/echo-armory:2026.12.30.18.06.58.main`
- Service VCS: [761be7a471f742d7262cfc49d701fed6ded6b60c](https://github.com/armory-io/armory-extensions/commit/761be7a471f742d7262cfc49d701fed6ded6b60c)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### front50-armory

- Image: `armory/front50-armory:2026.12.30.18.06.58.main`
- Service VCS: [761be7a471f742d7262cfc49d701fed6ded6b60c](https://github.com/armory-io/armory-extensions/commit/761be7a471f742d7262cfc49d701fed6ded6b60c)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### gate-armory

- Image: `armory/gate-armory:2026.12.30.18.06.58.main`
- Service VCS: [761be7a471f742d7262cfc49d701fed6ded6b60c](https://github.com/armory-io/armory-extensions/commit/761be7a471f742d7262cfc49d701fed6ded6b60c)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### kayenta-armory

- Image: `armory/kayenta-armory:2026.12.30.18.06.58.main`
- Service VCS: [761be7a471f742d7262cfc49d701fed6ded6b60c](https://github.com/armory-io/armory-extensions/commit/761be7a471f742d7262cfc49d701fed6ded6b60c)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### orca-armory

- Image: `armory/orca-armory:2026.12.30.18.06.58.main`
- Service VCS: [761be7a471f742d7262cfc49d701fed6ded6b60c](https://github.com/armory-io/armory-extensions/commit/761be7a471f742d7262cfc49d701fed6ded6b60c)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### rosco-armory

- Image: `armory/rosco-armory:2026.12.30.18.06.58.main`
- Service VCS: [761be7a471f742d7262cfc49d701fed6ded6b60c](https://github.com/armory-io/armory-extensions/commit/761be7a471f742d7262cfc49d701fed6ded6b60c)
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
          "imageId": "sha256:9879ef6cf63dc81c57981f35c98ca792fbb5b64bbbed09a0a88f62bfa2022044",
          "repository": "armory/clouddriver-armory",
          "tag": "2026.12.30.18.06.58.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "761be7a471f742d7262cfc49d701fed6ded6b60c"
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
        "baseService": "echo",
        "image": {
          "imageId": "sha256:aeaa4763d1c1629970f8bbccb603cbdbddec5f5897bf1be1c27f28510dba829a",
          "repository": "armory/echo-armory",
          "tag": "2026.12.30.18.06.58.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "761be7a471f742d7262cfc49d701fed6ded6b60c"
        }
      },
      "name": "echo-armory"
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
        "baseService": "front50",
        "image": {
          "imageId": "sha256:5e314380249c522256c562f347c1d79425f7749f16033ba1b1449eccc82c9bb3",
          "repository": "armory/front50-armory",
          "tag": "2026.12.30.18.06.58.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "761be7a471f742d7262cfc49d701fed6ded6b60c"
        }
      },
      "name": "front50-armory"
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
          "imageId": "sha256:d196a9c690d0213fd9e104ac688a37fe2fb298805e9b7e9833e0fb11fcb2bf0e",
          "repository": "armory/gate-armory",
          "tag": "2026.12.30.18.06.58.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "761be7a471f742d7262cfc49d701fed6ded6b60c"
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
          "imageId": "sha256:56dae26e6b3ccd1fe88a7d43df5d92bded93080b4780596349797db1d4b7481c",
          "repository": "armory/kayenta-armory",
          "tag": "2026.12.30.18.06.58.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "761be7a471f742d7262cfc49d701fed6ded6b60c"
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
          "imageId": "sha256:dc7afeb686ca0112f6940336e9557d6228968318c10094ad3e60514afa97ea72",
          "repository": "armory/orca-armory",
          "tag": "2026.12.30.18.06.58.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "761be7a471f742d7262cfc49d701fed6ded6b60c"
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
          "imageId": "sha256:a42fc34475991f987e6a3bf660e796a7dbac30088780c42f34b4b7a531ae0e81",
          "repository": "armory/rosco-armory",
          "tag": "2026.12.30.18.06.58.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "761be7a471f742d7262cfc49d701fed6ded6b60c"
        }
      },
      "name": "rosco-armory"
    }
  ],
  "stackFile": "stack.yml",
  "stackPath": "services"
}
```
