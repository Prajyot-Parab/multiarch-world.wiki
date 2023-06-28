## Automate multiarch image build with Travis CI

### Enable Travis CI
1. Login to [Travis CI](https://app.travis-ci.com/signin)
2. To Integrate Travis CI with your repository, go to the your Travis CI profile **Settings > Sync account**, now your repository will be listed under repositories section.

![Sync account](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-9.png)

### Add Travis Repository Environment Variables
1. Add container image registry secrets
   - To add the environment variables, go to the your GitHub repository in Travis UI and navigate to **More options > Settings > Environment Variables > Add** to add environment variables.
   - **REGISTRY_USERNAME** and **REGISTRY_TOKEN** secrets contain credentials for accessing container image registry from the Travis CI workflow.

2. Add container image registry variables
   - To add the environment variables, go to the your GitHub repository in Travis UI and navigate to **More options > Settings > Environment Variables > Toggle (Display value in build log) button to ON > Add** to add environment variable.
   - **REGISTRY**, **REPO_NAME** and **IMAGE_NAME** variables combined together form the path of the image built. eg. `quay.io/pparab/multiarch`

![Add Travis Repository Environment Variables](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-8.png)

---

###  Cross-Compilation Approach
#### Set Travis CI workflow
Download other resources from [here](https://github.ibm.com/Prajyot-Parab2/multiarch/tree/main/cross-complilation).

Create this file in your GitHub repository `.travis.yml`
```
os: linux
dist: focal
language: shell

branches:
  only:
    - main

jobs:
  include:
    - name: Build Multi-Arch Image
      arch: amd64
      services:
        - docker
      before_install:
        - mkdir -vp ~/.docker/cli-plugins/
        - curl -sSL "https://github.com/docker/buildx/releases/download/v0.10.4/buildx-v0.10.4.linux-amd64" > ~/.docker/cli-plugins/docker-buildx
        - chmod a+x ~/.docker/cli-plugins/docker-buildx
        - docker run --rm --privileged multiarch/qemu-user-static --reset -p yes
      install:
        - docker buildx create --use --name=multiarch
      script:
        - docker login -u "$REGISTRY_USERNAME" --password "$REGISTRY_PASSWORD" $REGISTRY
        - docker buildx build --platform linux/amd64,linux/arm64,linux/ppc64le --push --tag $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest .
```
For more details about Travis CI, refer to [customizing-the-build](https://docs.travis-ci.com/user/customizing-the-build)

#### Run Travis CI workflow
The Travis CI workflow is configured to trigger a run on each push commit in repository or you can manually trigger it from **More options > Trigger build > Trigger custom build**.

![Run Travis CI workflow](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-10.png)

#### Check workflow logs

![Run GitHub actions workflow](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-11.png)

#### Check Image manifest in container image registry

![Run GitHub actions workflow](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-1.png)
---
![Run GitHub actions workflow](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-2.png)

---

### Native Approach
#### Set Travis CI workflow
Download other resources from [here](https://github.ibm.com/Prajyot-Parab2/multiarch/tree/main/native).

Create this file in your GitHub repository `.travis.yml`
```
os: linux
dist: focal
language: shell

branches:
  only:
    - main

jobs:
  include:
    - stage: Build specific target architecture images
    - name: Build Multi-Arch Image on amd64
      arch: amd64
      services:
        - docker
      script:
        - docker login -u "$REGISTRY_USERNAME" --password "$REGISTRY_PASSWORD" $REGISTRY
        - docker build -t $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest-amd64 .
        - docker push $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest-amd64

    - name: Build Multi-Arch Image on arm64
      arch: arm64
      services:
        - docker
      script:
        - docker login -u "$REGISTRY_USERNAME" --password "$REGISTRY_PASSWORD" $REGISTRY
        - docker build -t $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest-arm64 .
        - docker push $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest-arm64

    - name: Build Multi-Arch Image on ppc64le
      arch: ppc64le
      services:
        - docker
      script:
        - docker login -u "$REGISTRY_USERNAME" --password "$REGISTRY_PASSWORD" $REGISTRY
        - docker build -t $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest-ppc64le .
        - docker push $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest-ppc64le

    - stage: Create and Push Image Manifest
      services:
        - docker
      script:
        - docker login -u "$REGISTRY_USERNAME" --password "$REGISTRY_PASSWORD" $REGISTRY
        - docker manifest create --amend $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest-amd64 $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest-arm64 $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest-ppc64le
        - docker manifest push $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest
```
For more details about Travis CI, refer to [customizing-the-build](https://docs.travis-ci.com/user/customizing-the-build)

#### Run Travis CI workflow
The Travis CI workflow is configured to trigger a run on each push commit in repository or you can manually trigger it from **More options > Trigger build > Trigger custom build**.

![Run Travis CI workflow](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-14.png)

#### Check workflow logs

![Run GitHub actions workflow](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-13.png)

#### Check Image manifest in container image registry

![Run GitHub actions workflow](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-1.png)
---
![Run GitHub actions workflow](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-12.png)

---

### Verify multiarch container image
#### `amd64` Platform
```
# docker pull quay.io/pparab/multiarch                                                                                      
Trying to pull quay.io/pparab/multiarch:latest...
Getting image source signatures
Copying blob sha256:1e3d9b7d145208fa8fa3ee1c9612d0adaac7255f1bbc9ddea7e461e0b317805c
Copying blob sha256:a7ca0d9ba68fdce7e15bc0952d3e898e970548ca24d57698725836c039086639
Copying blob sha256:fe5ca62666f04366c8e7f605aa82997d71320183e99962fa76b3209fdfbb8b58
Copying blob sha256:b02a7525f878e61fc1ef8a7405a2cc17f866e8de222c1c98fd6681aff6e509db
Copying blob sha256:fcb6f6d2c9986d9cd6a2ea3cc2936e5fc613e09f1af9042329011e43057f3265
Copying blob sha256:e8c73c638ae9ec5ad70c49df7e484040d889cca6b4a9af056579c3d058ea93f0
Copying blob sha256:4aa0ea1413d37a58615488592a0b827ea4b2e48fa5a77cf707d0e35f025e613f
Copying blob sha256:7c881f9ab25e0d86562a123b5fb56aebf8aa0ddd7d48ef602faf8d1e7cf43d8c
Copying blob sha256:5627a970d25e752d971a501ec7e35d0d6fdcd4a3ce9e958715a686853024794a
Copying blob sha256:a9a15dd531ef80d83ab94795d3cccedd3b8b73315329372272f59ece18ff833d
Copying config sha256:9e353a3fa8b657a442d0bcb02732ef13ab7f932f07ea7ea4fb6ac406aa7c6456
Writing manifest to image destination
Storing signatures
9e353a3fa8b657a442d0bcb02732ef13ab7f932f07ea7ea4fb6ac406aa7c6456
```
```
# docker inspect quay.io/pparab/multiarch |  grep Arch
          "Architecture": "amd64",
```
```
# docker run -t quay.io/pparab/multiarch
Process started.
Running on linux/amd64
Process completed.
Welcome to the Multi-Arch World
```

#### `arm64` Platform
```
# docker pull quay.io/pparab/multiarch
Trying to pull quay.io/pparab/multiarch:latest...
Getting image source signatures
Copying blob sha256:1e3d9b7d145208fa8fa3ee1c9612d0adaac7255f1bbc9ddea7e461e0b317805c
Copying blob sha256:0b41f743fd4d78cb50ba86dd3b951b51458744109e1f5063a76bc5a792c3d8e7
Copying blob sha256:fe5ca62666f04366c8e7f605aa82997d71320183e99962fa76b3209fdfbb8b58
Copying blob sha256:b02a7525f878e61fc1ef8a7405a2cc17f866e8de222c1c98fd6681aff6e509db
Copying blob sha256:fcb6f6d2c9986d9cd6a2ea3cc2936e5fc613e09f1af9042329011e43057f3265
Copying blob sha256:e8c73c638ae9ec5ad70c49df7e484040d889cca6b4a9af056579c3d058ea93f0
Copying blob sha256:4aa0ea1413d37a58615488592a0b827ea4b2e48fa5a77cf707d0e35f025e613f
Copying blob sha256:7c881f9ab25e0d86562a123b5fb56aebf8aa0ddd7d48ef602faf8d1e7cf43d8c
Copying blob sha256:5627a970d25e752d971a501ec7e35d0d6fdcd4a3ce9e958715a686853024794a
Copying blob sha256:01c7b1ea6868e12640fd54a1ba330b0ef7df6aac74e5fc23b0b44d1d00875068
Copying config sha256:74ebde7279b90e961430e029546ea193c3d103dc4518857fb838b314c0e2ad1b
Writing manifest to image destination
Storing signatures
74ebde7279b90e961430e029546ea193c3d103dc4518857fb838b314c0e2ad1b
```
```
# docker inspect quay.io/pparab/multiarch |  grep Arch
          "Architecture": "arm64",
```
```
# docker run -t quay.io/pparab/multiarch
Process started.
Running on linux/arm64
Process completed.
Welcome to the Multi-Arch World
```

#### `ppc64le` Platform
```
# docker pull quay.io/pparab/multiarch
Using default tag: latest
latest: Pulling from pparab/multiarch
bf8a04663b01: Pull complete 
fe5ca62666f0: Pull complete 
b02a7525f878: Pull complete 
fcb6f6d2c998: Pull complete 
e8c73c638ae9: Pull complete 
1e3d9b7d1452: Pull complete 
4aa0ea1413d3: Pull complete 
7c881f9ab25e: Pull complete 
5627a970d25e: Pull complete 
c5f9bfc1f3ba: Pull complete 
Digest: sha256:b7b477815dd7219aa216ed30595471029f06f82e98d59e87e5bcef89b3eb50d1
Status: Downloaded newer image for quay.io/pparab/multiarch:latest
```
```
# docker inspect quay.io/pparab/multiarch |  grep Arch
        "Architecture": "ppc64le",
```
```
# docker run -t quay.io/pparab/multiarch
Process started.
Running on linux/ppc64le
Process completed.
Welcome to the Multi-Arch World
```