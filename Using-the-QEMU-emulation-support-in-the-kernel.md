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

#### Login to container image registry to perform push operations
```
docker login quay.io -u <REGISTRY_USERNAME> -p <REGISTRY_PASSWORD>
```

#### Build multiarch image
This command instructs buildx to build a Docker image for multiple platforms, including `AMD64`, `ARM64`, and `PPC64LE`. Once built, the image will be pushed to the specified container image registry with the specified tag.
```
docker buildx build --platform linux/amd64,linux/arm64,linux/ppc64le --push -t quay.io/pparab/multiarch.
```

#### Verify multiarch image

![multiarch](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-2.png)