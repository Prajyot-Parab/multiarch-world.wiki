# Traditional way to build multiarch image

### Prerequisites

The following are the prerequisites for this tutorial:

- Docker engine 20.10 or newer.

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

### Build multiarch container image
#### `amd64` Platform
```
% docker pull quay.io/pparab/multiarch                                                                                      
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
% docker inspect quay.io/pparab/multiarch |  grep Arch
          "Architecture": "amd64",
```
```
% docker run -t quay.io/pparab/multiarch
Process started.
Running on linux/amd64
Process completed.
Welcome to the Multi-Arch World
```

#### `arm64` Platform
```
% podman pull quay.io/pparab/multiarch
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
% podman inspect quay.io/pparab/multiarch |  grep Arch
          "Architecture": "arm64",
```
```
% podman run -t quay.io/pparab/multiarch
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
quay.io/pparab/multiarch:latest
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