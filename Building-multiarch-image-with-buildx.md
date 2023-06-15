# Building multiarch image with buildx

### Introduction to Buildx
[Buildx](https://github.com/docker/buildx#buildx) is a Docker CLI (Command-Line Interface) plugin that enhances the capabilities of the Docker build command. It is designed to facilitate the building of Docker images for multiple platforms and architectures, making it easier to create and distribute applications that can run on different hardware environments.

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
- [Using the QEMU emulation support in the kernel](https://github.com/Prajyot-Parab/multiarch-world/wiki/Building-multiarch-image-with-buildx#using-the-qemu-emulation-support-in-the-kernel)
- [Using a stage in Dockerfile to cross-compile to different architectures](https://github.com/Prajyot-Parab/multiarch-world/wiki/Building-multiarch-image-with-buildx#using-a-stage-in-dockerfile-to-cross-compile-to-different-architectures)

## Using the QEMU emulation support in the kernel
QEMU emulation support via Buildx enables the building and running of Docker images for different architectures on a local machine that doesn't natively support those architectures. By integrating with QEMU, Buildx can emulate the target architecture during the build process. This allows for the creation of multi-architecture Docker images, which can be tested locally using QEMU's emulation capabilities.

![emulation](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-emulation.png)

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
RUN CGO_ENABLED=0 go build -o multiarch-app .

# Set the command to run the executable
CMD ["/app/multiarch-app"]
```

#### Build multiarch image
This command instructs buildx to build a Docker image for multiple platforms, including `AMD64`, `ARM64`, and `PPC64LE`. Once built, the image will be pushed to the specified container image registry with the specified tag.
```
docker buildx build --platform linux/amd64,linux/arm64,linux/ppc64le --push -t quay.io/pparab/multiarch.
```

#### Verify multiarch image

![multiarch](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-2.png)

## Using a stage in Dockerfile to cross-compile to different architectures
Buildx supports cross-compilation, allowing you to build Docker images for different target architectures from a single build command.

![cross compilation](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-cc.png)

#### Preparing Dockerfile
In order to add cross-compilation to our Dockerfile, we will use [multi-stage builds](https://docs.docker.com/develop/develop-images/multistage-build/). The most common pattern to use in multi-stage builds is to define a build stage(s) where we prepare our build artifacts and a runtime stage that we export as a final image. We will use the same method here with an extra condition that we want our build stage to always run binaries for our native architecture and our runtime stage to contain binaries for the target architecture.

- Update build stage instruction to use `FROM --platform=${BUILDPLATFORM} golang:latest AS build`, the `BUILDPLATFORM` will always match to the native platform building the image. For more details, refer to [automatic-platform-args-in-the-global-scope](https://docs.docker.com/engine/reference/builder/?_gl=1*n5ufyg*_ga*ODgwODI0NjQxLjE2NjA5MzM2OTQ.*_ga_XJWPQMJYHQ*MTY4NjgxNDk3OS41Ni4xLjE2ODY4MTQ5ODEuNTguMC4w#automatic-platform-args-in-the-global-scope)
- Update the instructions to build the application binary, leverage Go cross-compilation capabilities. `TARGETOS` and `TARGETARCH` are derived from `TARGETPLATFORM` which is set through the `--platform` flag of docker buildx command.
```
ARG TARGETOS
ARG TARGETARCH
# Build the Go application
RUN CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -o multiarch-app .
```
- Add runtime stage instruction that we will export as a result of our build.
```
# Final stage to create a lightweight production image
FROM gcr.io/distroless/static:nonroot
# Copy the binary from the build stage into the final image
COPY --from=build /app/multiarch-app /multiarch-app
# Set the command to run the executable
CMD ["/multiarch-app"]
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
RUN CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -o multiarch-app .

# Final stage to create a lightweight production image
FROM gcr.io/distroless/static:nonroot
# Copy the binary from the build stage into the final image
COPY --from=build /app/multiarch-app /multiarch-app

# Set the command to run the executable
CMD ["/multiarch-app"]
```

#### Build multiarch image
This command instructs buildx to build a Docker image for multiple platforms, including `AMD64`, `ARM64`, and `PPC64LE`. Once built, the image will be pushed to the specified container image registry with the specified tag.
```
docker buildx build --platform linux/amd64,linux/arm64,linux/ppc64le --push -t quay.io/pparab/multiarch .
```

#### Verify multiarch image

![multiarch](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-2.png)
