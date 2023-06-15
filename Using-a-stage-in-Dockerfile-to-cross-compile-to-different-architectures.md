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

#### Login to container image registry to perform push operations
```
docker login quay.io -u <REGISTRY_USERNAME> -p <REGISTRY_PASSWORD>
```

#### Build multiarch image
This command instructs buildx to build a Docker image for multiple platforms, including `AMD64`, `ARM64`, and `PPC64LE`. Once built, the image will be pushed to the specified container image registry with the specified tag.
```
docker buildx build --platform linux/amd64,linux/arm64,linux/ppc64le --push -t quay.io/pparab/multiarch .
```

#### Verify multiarch image

![multiarch](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-2.png)