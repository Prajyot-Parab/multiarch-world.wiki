## Automate multi-arch image build with Travis CI

### Add Travis Repository Environment Variables
1. Add container image registry secrets
   - To add the environment variables, go to the your GitHub repository in Travis UI and navigate to **More options > Settings > Environment Variables > Add** to add environment variables.
   - **REGISTRY_USERNAME** and **REGISTRY_TOKEN** secrets contain credentials for accessing container image registry from the Travis CI workflow.

2. Add container image registry variables
   - To add the environment variables, go to the your GitHub repository in Travis UI and navigate to **More options > Settings > Environment Variables > Toggle (Display value in build log) button to ON > Add** to add environment variable.
   - **REGISTRY**, **REPO_NAME** and **IMAGE_NAME** variables combined together form the path of the image built. eg. `quay.io/multiarch/multiarch-world`

###  Set Travis CI workflow
#### .travis.yml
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
        - docker login -u "$REGISTRY_USERNAME" --password "$REGISTRY_TOKEN" $REGISTRY
        - docker buildx build --platform linux/amd64,linux/arm64,linux/ppc64le --push --tag $REGISTRY/$REPO_NAME/$IMAGE_NAME:latest .
```
For more details about Travis CI, refer to [customizing-the-build](https://docs.travis-ci.com/user/customizing-the-build)

### Run Travis CI workflow
The Travis CI workflow is configured to trigger a run on each push commit in repository or you can manually trigger it from **More options > Trigger build > Trigger custom build**.