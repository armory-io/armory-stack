## Promotion Of New Service Version(s)

### Release Branch

* **master**

### terraformer

- Image: `armory/terraformer:2026.12.15.21.37.12.main`
- Service VCS: [15db5cf8d5d2029f32092a42001640e406a0015b](https://github.com/armory-io/armory-extensions/commit/15db5cf8d5d2029f32092a42001640e406a0015b)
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
        "baseService": "terraformer",
        "image": {
          "imageId": "sha256:0fd32ecf80bfd7ca4a4119bb1a0e524dbe89ba69bca2db2017389ded90dc6d33",
          "repository": "armory/terraformer",
          "tag": "2026.12.15.21.37.12.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "15db5cf8d5d2029f32092a42001640e406a0015b"
        }
      },
      "name": "terraformer"
    }
  ],
  "stackFile": "stack.yml",
  "stackPath": "services"
}
```
