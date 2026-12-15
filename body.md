## Promotion Of New Service Version(s)

### Release Branch

* **master**

### terraformer

- Image: `armory/terraformer:2026.12.15.21.19.42.main`
- Service VCS: [8d0ec8adb527f6f1c95e29e0d72c789ee3278f17](https://github.com/armory-io/armory-extensions/commit/8d0ec8adb527f6f1c95e29e0d72c789ee3278f17)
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
          "imageId": "sha256:6ea2aae69fb286d5f27cc2e1dff86ab0d491592533cf6ac28d40f7ccdaa58f98",
          "repository": "armory/terraformer",
          "tag": "2026.12.15.21.19.42.main"
        },
        "vcs": {
          "repo": {
            "orgName": "armory-io",
            "repoName": "armory-extensions",
            "type": "github"
          },
          "sha": "8d0ec8adb527f6f1c95e29e0d72c789ee3278f17"
        }
      },
      "name": "terraformer"
    }
  ],
  "stackFile": "stack.yml",
  "stackPath": "services"
}
```
