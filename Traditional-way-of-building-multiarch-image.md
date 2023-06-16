# Traditional way of building multiarch image

### Prerequisites

The following are the prerequisites for this tutorial:

- Docker engine 20.10 or newer.
- Valid login credentials are required to access your image registry. In this tutorial we refer to Quay.io.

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

### Build, Verify and Push specific platform container image
#### Login to container image registry on all the target platforms to perform push operations
```
docker login quay.io -u <REGISTRY_USERNAME> -p <REGISTRY_PASSWORD>
```

#### `amd64` Platform
#### Build image
```
# docker build -t quay.io/pparab/multiarch:latest-amd64 .
```
#### Verify image
```
# docker inspect quay.io/pparab/multiarch:latest-amd64 |  grep Arch
          "Architecture": "amd64",
```
```
# docker run -t quay.io/pparab/multiarch:latest-amd64
Process started.
Running on linux/amd64
Process completed.
Welcome to the Multi-Arch World
```
#### Push image
```
# docker push quay.io/pparab/multiarch:latest-amd64
The push refers to repository [quay.io/pparab/multiarch]
c949350c55fb: Pushed 
b7a969d4a2b0: Pushed 
d23fb9b0328e: Pushed 
5f115893110b: Pushed 
63efcc29fed2: Pushed 
df3fc1b60d5e: Pushed 
c94b7f95102e: Pushed 
0c2da33aa520: Pushed 
964529c819bb: Pushed 
2f98f42985b1: Pushed 
332b199f36eb: Pushed 
latest-amd64: digest: sha256:5a0d51900cc0724dee8a55271f879c493f9577e9702d05fe2620a8e4f9429f21 size: 2625
```

#### `arm64` Platform
#### Build image
```
# docker build -t quay.io/pparab/multiarch:latest-arm64 .
```
#### Verify image
```
# docker inspect quay.io/pparab/multiarch:latest-arm64 |  grep Arch
          "Architecture": "arm64",
```
```
# docker run -t quay.io/pparab/multiarch:latest-arm64
Process started.
Running on linux/arm64
Process completed.
Welcome to the Multi-Arch World
```
#### Push image
```
# docker push quay.io/pparab/multiarch:latest-arm64
The push refers to repository [quay.io/pparab/multiarch]
46adacf87156: Pushed 
6727183bd2f0: Pushed 
4bac1bb950e8: Pushed 
2f280cf93248: Pushed 
73e8e757ffcf: Pushed 
807f2bdead03: Pushed 
00447871bd67: Pushed 
4aad4c4d3309: Pushed 
611bfb08f71c: Pushed 
0008bb42e2e6: Pushed 
b89248fb99be: Pushed 
latest-arm64: digest: sha256:fda2f5aa4afe1645d25bc487a790e141e85158e5d58b2e18b65b57467922faf7 size: 2623
```

#### `ppc64le` Platform
#### Build image
```
# docker build -t quay.io/pparab/multiarch:latest-ppc64le .
```
#### Verify image
```
# docker inspect quay.io/pparab/multiarch:latest-ppc64le |  grep Arch
        "Architecture": "ppc64le",
```
```
# docker run -t quay.io/pparab/multiarch:latest-ppc64le
Process started.
Running on linux/ppc64le
Process completed.
Welcome to the Multi-Arch World
```
#### Push image
```
# docker push quay.io/pparab/multiarch:latest-ppc64le
The push refers to repository [quay.io/pparab/multiarch]
6074a711fea8: Pushed 
54146204a4c3: Pushed 
f120bb2df836: Pushed 
c69e403eb8ce: Pushed 
ede11bda2308: Pushed 
9ff37309962c: Pushed 
f14dbdd36186: Pushed 
b84b2150c255: Pushed 
c90391dcee86: Pushed 
61587a363581: Pushed 
0023d86a8fb0: Pushed 
latest-ppc64le: digest: sha256:8901a52a6e0321b5d9a8f0f21b6cbd2c59097ef0c9aec9b8fc939e130e5fc872 size: 2624
```

### Create, Verify and Push multiarch manifest
#### Login to container image registry to perform push operations, we will perform these operations on `amd64` platform
```
docker login quay.io -u <REGISTRY_USERNAME> -p <REGISTRY_PASSWORD>
```
#### Create manifest
```
# docker manifest create --amend quay.io/pparab/multiarch:latest \
quay.io/pparab/multiarch:latest-amd64 quay.io/pparab/multiarch:latest-arm64 quay.io/pparab/multiarch:latest-ppc64le
Created manifest list quay.io/pparab/multiarch:latest
```
#### Verify manifest
```
# docker manifest inspect quay.io/pparab/multiarch:latest
{
   "schemaVersion": 2,
   "mediaType": "application/vnd.docker.distribution.manifest.list.v2+json",
   "manifests": [
      {
         "mediaType": "application/vnd.docker.distribution.manifest.v2+json",
         "size": 2625,
         "digest": "sha256:f0bdba9fccb92d0c9171504f4e64d4dccbd2a43626246a464ca0c91f7a5976ed",
         "platform": {
            "architecture": "amd64",
            "os": "linux"
         }
      },
      {
         "mediaType": "application/vnd.docker.distribution.manifest.v2+json",
         "size": 2623,
         "digest": "sha256:fda2f5aa4afe1645d25bc487a790e141e85158e5d58b2e18b65b57467922faf7",
         "platform": {
            "architecture": "arm64",
            "os": "linux",
            "variant": "v8"
         }
      },
      {
         "mediaType": "application/vnd.docker.distribution.manifest.v2+json",
         "size": 2624,
         "digest": "sha256:8901a52a6e0321b5d9a8f0f21b6cbd2c59097ef0c9aec9b8fc939e130e5fc872",
         "platform": {
            "architecture": "ppc64le",
            "os": "linux"
         }
      }
   ]
}
```
#### Push manifest
```
# docker manifest push quay.io/pparab/multiarch:latest
sha256:9151747d15064b8a03bdea6ad02424efb61cd44060a044a90d12cdc2fe1e8f44
```

![manifest](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-12.png)

### Verify manifest on target platforms
#### `amd64` Platform
```
# docker pull quay.io/pparab/multiarch                                                                                      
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