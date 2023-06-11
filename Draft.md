Welcome to the multiarch-world wiki!

## Building multi-arch image the manifest way using Docker or Podman

**Set Registry and Image names**
```
REGISTRY_NAME=docker.io/pipeline
IMAGE_NAME=multiarch-world
```

**Build and Push your docker image for `amd64`**
```
ARCH=amd64
docker build -t ${REGISTRY_NAME}/${IMAGE_NAME}-${ARCH} --build-arg ARCH=${ARCH} .
docker push ${REGISTRY_NAME}/${IMAGE_NAME}-${ARCH}
```

**Build and Push your docker image for `arm64`**
```
ARCH=arm64
docker build -t ${REGISTRY_NAME}/${IMAGE_NAME}-${ARCH} --build-arg ARCH=${ARCH} .
docker push ${REGISTRY_NAME}/${IMAGE_NAME}-${ARCH}
```

**Build and Push your docker image for `ppc64le`**
```
ARCH=ppc64le
docker build -t ${REGISTRY_NAME}/${IMAGE_NAME}-${ARCH} --build-arg ARCH=${ARCH} .
docker push ${REGISTRY_NAME}/${IMAGE_NAME}-${ARCH}
```

**Create and Push your multi-arch docker manifest**
```
docker manifest create ${REGISTRY_NAME}/${IMAGE_NAME} \
${REGISTRY_NAME}/${IMAGE_NAME}-amd64 ${REGISTRY_NAME}/${IMAGE_NAME}-arm64 ${REGISTRY_NAME}/${IMAGE_NAME}-ppc64le
```
