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
```
Unable to find image 'tonistiigi/binfmt:latest' locally
latest: Pulling from tonistiigi/binfmt
8d4d64c318a5: Pull complete 
e9c608ddc3cb: Pull complete 
Digest: sha256:66e11bea77a5ea9d6f0fe79b57cd2b189b5d15b93a2bdb925be22949232e4e55
Status: Downloaded newer image for tonistiigi/binfmt:latest
{
  "supported": [
    "linux/amd64",
    "linux/arm64",
    "linux/riscv64",
    "linux/ppc64le",
    "linux/s390x",
    "linux/386",
    "linux/mips64le",
    "linux/mips64",
    "linux/arm/v7",
    "linux/arm/v6"
  ],
  "emulators": [
    "qemu-aarch64",
    "qemu-arm",
    "qemu-mips64",
    "qemu-mips64el",
    "qemu-ppc64le",
    "qemu-riscv64",
    "qemu-s390x"
  ]
}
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
```
[+] Building 2.6s (1/1) FINISHED                                                                                                                                                                                                                             
 => [internal] booting buildkit                                                                                                                                                                                                                         2.6s
 => => pulling image moby/buildkit:buildx-stable-1                                                                                                                                                                                                      1.0s
 => => creating container buildx_buildkit_multiarch0                                                                                                                                                                                                    1.6s
Name:          multiarch
Driver:        docker-container
Last Activity: 2023-06-15 08:37:04 +0000 UTC

Nodes:
Name:      multiarch0
Endpoint:  unix:///var/run/docker.sock
Status:    running
Buildkit:  v0.11.6
Platforms: linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
```
