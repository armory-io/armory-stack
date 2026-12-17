## Promotion Of New Service Version(s)

### Release Branch

* **release-2.42.x**

### clouddriver-armory

- Image: `armory/clouddriver-armory:2026.12.17.18.07.35.release-2.42.x`
- Service VCS: [c8970e46cd95502724485f3b746c58dd1f497220](https://github.com/armory-io/armory-extensions/commit/c8970e46cd95502724485f3b746c58dd1f497220)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### deck-armory

- Image: `armory/deck-armory:2026.12.17.18.07.35.release-2.42.x`
- Service VCS: [c8970e46cd95502724485f3b746c58dd1f497220](https://github.com/armory-io/armory-extensions/commit/c8970e46cd95502724485f3b746c58dd1f497220)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### echo-armory

- Image: `armory/echo-armory:2026.12.17.18.07.35.release-2.42.x`
- Service VCS: [c8970e46cd95502724485f3b746c58dd1f497220](https://github.com/armory-io/armory-extensions/commit/c8970e46cd95502724485f3b746c58dd1f497220)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### fiat-armory

- Image: `armory/fiat-armory:2026.12.17.18.07.35.release-2.42.x`
- Service VCS: [c8970e46cd95502724485f3b746c58dd1f497220](https://github.com/armory-io/armory-extensions/commit/c8970e46cd95502724485f3b746c58dd1f497220)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### front50-armory

- Image: `armory/front50-armory:2026.12.17.18.07.35.release-2.42.x`
- Service VCS: [c8970e46cd95502724485f3b746c58dd1f497220](https://github.com/armory-io/armory-extensions/commit/c8970e46cd95502724485f3b746c58dd1f497220)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### gate-armory

- Image: `armory/gate-armory:2026.12.17.18.07.35.release-2.42.x`
- Service VCS: [c8970e46cd95502724485f3b746c58dd1f497220](https://github.com/armory-io/armory-extensions/commit/c8970e46cd95502724485f3b746c58dd1f497220)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### igor-armory

- Image: `armory/igor-armory:2026.12.17.18.07.35.release-2.42.x`
- Service VCS: [c8970e46cd95502724485f3b746c58dd1f497220](https://github.com/armory-io/armory-extensions/commit/c8970e46cd95502724485f3b746c58dd1f497220)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### kayenta-armory

- Image: `armory/kayenta-armory:2026.12.17.18.07.35.release-2.42.x`
- Service VCS: [c8970e46cd95502724485f3b746c58dd1f497220](https://github.com/armory-io/armory-extensions/commit/c8970e46cd95502724485f3b746c58dd1f497220)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### orca-armory

- Image: `armory/orca-armory:2026.12.17.18.07.35.release-2.42.x`
- Service VCS: [c8970e46cd95502724485f3b746c58dd1f497220](https://github.com/armory-io/armory-extensions/commit/c8970e46cd95502724485f3b746c58dd1f497220)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

### rosco-armory

- Image: `armory/rosco-armory:2026.12.17.18.07.35.release-2.42.x`
- Service VCS: [c8970e46cd95502724485f3b746c58dd1f497220](https://github.com/armory-io/armory-extensions/commit/c8970e46cd95502724485f3b746c58dd1f497220)
- Base Service VCS: [](https://github.com/spinnaker/spinnaker/commit/)

Event Payload
```json
{
  "branch": "release-2.42.x",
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
          "imageId": "sha256:6176d34d46ecee314a83c5547430aa5ed197cf2d5e60fea51df0908dc3bd7e8a",
          "repository": "armory/clouddriver-armory",
          "tag": "2026.12.17.18.07.35.release-2.42.x"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "c8970e46cd95502724485f3b746c58dd1f497220"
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
        "baseService": "deck",
        "image": {
          "imageId": "sha256:abf1f2075f4a5f155a0c12e9115bec4ec2a5543133f87d03b925fd46e4ec3782",
          "repository": "armory/deck-armory",
          "tag": "2026.12.17.18.07.35.release-2.42.x"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "c8970e46cd95502724485f3b746c58dd1f497220"
        }
      },
      "name": "deck-armory"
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
          "imageId": "sha256:ebcfaccf4e6bc7fb4e740d5845d8c743e990dfdece90ff39a99b09b0f8a6a07d",
          "repository": "armory/echo-armory",
          "tag": "2026.12.17.18.07.35.release-2.42.x"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "c8970e46cd95502724485f3b746c58dd1f497220"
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
        "baseService": "fiat",
        "image": {
          "imageId": "sha256:7752ee296c20eaa308f2f0b0934b81a243f89f9f0d7cce0799e8d8c3e14d4cfd",
          "repository": "armory/fiat-armory",
          "tag": "2026.12.17.18.07.35.release-2.42.x"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "c8970e46cd95502724485f3b746c58dd1f497220"
        }
      },
      "name": "fiat-armory"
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
          "imageId": "sha256:5c763a38f88066ba4ec700dd73933d616dfc7db1e076a5a6f00f08216da77c5b",
          "repository": "armory/front50-armory",
          "tag": "2026.12.17.18.07.35.release-2.42.x"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "c8970e46cd95502724485f3b746c58dd1f497220"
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
          "imageId": "sha256:e5884cbd98634bb3ec25899a6c4bfc4ba35601b5b597457ca57af04b3b0a859a",
          "repository": "armory/gate-armory",
          "tag": "2026.12.17.18.07.35.release-2.42.x"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "c8970e46cd95502724485f3b746c58dd1f497220"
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
        "baseService": "igor",
        "image": {
          "imageId": "sha256:a53bc1772cc88da3b2dede4336a3b4e90e4dd1429e9f2f952ab0e7d73847e579",
          "repository": "armory/igor-armory",
          "tag": "2026.12.17.18.07.35.release-2.42.x"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "c8970e46cd95502724485f3b746c58dd1f497220"
        }
      },
      "name": "igor-armory"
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
          "imageId": "sha256:f157a77bfa5ff4763da3bdaf70ef5497eb7cd92ba60d994a3173be6dadc689eb",
          "repository": "armory/kayenta-armory",
          "tag": "2026.12.17.18.07.35.release-2.42.x"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "c8970e46cd95502724485f3b746c58dd1f497220"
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
          "imageId": "sha256:e6486ab50ba8b4e2ee4e6fae9c32891eb563891586ae1fb981c1bd176b63d216",
          "repository": "armory/orca-armory",
          "tag": "2026.12.17.18.07.35.release-2.42.x"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "c8970e46cd95502724485f3b746c58dd1f497220"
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
          "imageId": "sha256:cb0a2ec73c7c6f2a66475ac48bd5bd36ed9075d76a70074433968c76e16d490d",
          "repository": "armory/rosco-armory",
          "tag": "2026.12.17.18.07.35.release-2.42.x"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "c8970e46cd95502724485f3b746c58dd1f497220"
        }
      },
      "name": "rosco-armory"
    }
  ],
  "stackFile": "stack.yml",
  "stackPath": "services"
}
```
