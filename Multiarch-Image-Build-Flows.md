# Building multi-arch image with buildx

### Introduction to Buildx
Buildx is a Docker CLI (Command-Line Interface) plugin that enhances the capabilities of the Docker build command. It is designed to facilitate the building of Docker images for multiple platforms and architectures, making it easier to create and distribute applications that can run on different hardware environments.

Buildx introduces features like parallel building, caching, and output customization, which enhance the efficiency and flexibility of the build process. It also integrates with QEMU emulation to enable building and testing of multi-architecture images on a local machine that doesn't natively support those architectures. For more details, refer to [building-with-buildx](https://github.com/docker/buildx#building-with-buildx)

### Prerequisites

The following are the prerequisites for this tutorial:

- Docker engine 19.03 or newer.
- Linux kernel >= 4.8
- Valid login credentials are required to access your image registry. In this tutorial we refer to `Quay.io`.
- Enable Docker BuildKit (`export DOCKER_BUILDKIT=1`)

### Install QEMU static binaries
QEMU static binaries can be used with Docker's Buildx integration to enable emulation support for building multi-architecture Docker images. Buildx can use these binaries during the build process to emulate the target architectures, allowing for the creation of multi-platform Docker images. For more details, refer to [building-multi-platform-images](https://github.com/docker/buildx#building-multi-platform-images)
```
docker run --rm --privileged tonistiigi/binfmt:latest --install all
```

### Create Buildx builder
Create a new instance of isolated builder. For more details, refer to [working-with-builder-instances](https://github.com/docker/buildx#working-with-builder-instances)
```
docker buildx create --use --name=multiarch
```

### Verify Buildx builder
```
docker buildx inspect --bootstrap
```

## Different methods of building
- [Using the QEMU emulation support in the kernel](https://github.com/Prajyot-Parab/multiarch-world/wiki/Draft#using-the-qemu-emulation-support-in-the-kernel)
- [Using a stage in Dockerfile to cross-compile to different architectures](https://github.com/Prajyot-Parab/multiarch-world/wiki/Draft#using-a-stage-in-dockerfile-to-cross-compile-to-different-architectures)

## Using the QEMU emulation support in the kernel
QEMU emulation support via Buildx enables the building and running of Docker images for different architectures on a local machine that doesn't natively support those architectures. By integrating with QEMU, Buildx can emulate the target architecture during the build process. This allows for the creation of multi-architecture Docker images, which can be tested locally using QEMU's emulation capabilities.

#### Dockerfile
```
# Dockerfile

# Use the official golang base image
FROM golang:latest AS build

# Set the working directory inside the container
WORKDIR /app

# Copy the Go Modules manifests
COPY go.mod go.mod
COPY go.sum go.sum

# Copy the source code into the container
COPY main.go main.go

# Build the Go application
RUN CGO_ENABLED=0 go build -o multiarch-world .

# Set the command to run the executable
CMD ["/app/multiarch-world"]
```

#### Build multi-arch image
This command instructs buildx to build a Docker image for multiple platforms, including AMD64, ARM64, and PPC64LE. Once built, the image will be pushed to the specified container image registry with the specified tag.
```
docker buildx build --platform linux/amd64,linux/arm64,linux/ppc64le --push -t quay.io/multiarch/multiarch-world .
```

## Using a stage in Dockerfile to cross-compile to different architectures
Buildx supports cross-compilation, allowing you to build Docker images for different target architectures from a single build command.

#### Preparing Dockerfile
In order to add cross-compilation to our Dockerfile, we will use [multi-stage builds](https://docs.docker.com/develop/develop-images/multistage-build/). The most common pattern to use in multi-stage builds is to define a build stage(s) where we prepare our build artifacts and a runtime stage that we export as a final image. We will use the same method here with an extra condition that we want our build stage to always run binaries for our native architecture and our runtime stage to contain binaries for the target architecture.

- Update build stage instruction to use `FROM --platform=${BUILDPLATFORM} golang:latest AS build`, the `BUILDPLATFORM` will always match to the native platform building the image.
- Update the instructions to build the application binary, leverage Go cross-compilation capabilities. `TARGETOS` and `TARGETARCH` are derived from `TARGETPLATFORM` which is set through the `--platform` flag of docker buildx command.
```
ARG TARGETOS
ARG TARGETARCH
# Build the Go application
RUN CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -o multiarch-world .
```
- Add runtime stage instruction that we will export as a result of our build.
```
# Final stage to create a lightweight production image
FROM gcr.io/distroless/static:nonroot
# Copy the binary from the build stage into the final image
COPY --from=build /app/multiarch-world /multiarch-world
# Set the command to run the executable
CMD ["/multiarch-world"]
```

#### Dockerfile
```
# Dockerfile

# Use the official golang base image
FROM --platform=${BUILDPLATFORM} golang:latest AS build

# Set the working directory inside the container
WORKDIR /app

# Copy the Go Modules manifests
COPY go.mod go.mod
COPY go.sum go.sum

# Copy the source code into the container
COPY main.go main.go

ARG TARGETOS
ARG TARGETARCH
# Build the Go application
RUN CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -o multiarch-world .

# Final stage to create a lightweight production image
FROM gcr.io/distroless/static:nonroot
# Copy the binary from the build stage into the final image
COPY --from=build /app/multiarch-world /multiarch-world

# Set the command to run the executable
CMD ["/multiarch-world"]
```

#### Build multi-arch image
This command instructs buildx to build a Docker image for multiple platforms, including AMD64, ARM64, and PPC64LE. Once built, the image will be pushed to the specified container image registry with the specified tag.
```
docker buildx build --platform linux/amd64,linux/arm64,linux/ppc64le --push -t quay.io/multiarch/multiarch-world .
```

## Automate multi-arch image build with GitHub Actions

### Set GitHub Actions Repository secrets and variables
1. Set container image registry secrets
   - To add the repository secrets, go to the GitHub repository and navigate to **Settings > Secrets and variables > Actions > Secrets > New repository secret** to add repository secrets.
   - **REGISTRY_USERNAME** and **REGISTRY_TOKEN** secrets contain credentials for accessing container image registry from the GitHub Actions workflow.

2. Set container image registry variables
   - To add the repository variables, go to the GitHub repository and navigate to **Settings > Secrets and variables > Actions > Variables > New repository variable** to add repository variables.
   - **REGISTRY**, **REPO_NAME** and **IMAGE_NAME** variables combined together form the path of the image built. eg. `quay.io/multiarch/multiarch-world`

###  Set GitHub Actions workflow
#### build.yaml
Create this file in your GitHub repository under path `.github/workflows/build.yaml`
```
name: Build Multi-Arch Image

on: [push, workflow_dispatch]

jobs:
  build:
    name: Build Multi-Arch Image
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v2

      - name: Set up QEMU
        uses: docker/setup-qemu-action@v2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to container registry
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_TOKEN }}
          registry: ${{ vars.REGISTRY }}

      - name: Build and Push Image
        uses: docker/build-push-action@v3
        with:
          tags: ${{ vars.REGISTRY }}/${{ vars.REPO_NAME }}/${{ vars.IMAGE_NAME }}:latest
          platforms: linux/amd64,linux/arm64,linux/ppc64le
          push: true
```
For more details about Github Actions, refer to [learn-github-actions](https://docs.github.com/en/actions/learn-github-actions)

### Run GitHub actions workflow
The GitHub Actions workflow is configured to trigger a run on each push commit in repository or you can manually trigger it from **Actions > Build Multi-Arch Image > Run workflow > Select Branch > Run workflow**.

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