## Automate multiarch image build with GitHub Actions

### Set GitHub Actions Repository secrets and variables
1. Set container image registry secrets
   - To add the repository secrets, go to the GitHub repository and navigate to **Settings > Secrets and variables > Actions > Secrets > New repository secret** to add repository secrets.
   - **REGISTRY_USERNAME** and **REGISTRY_TOKEN** secrets contain credentials for accessing container image registry from the GitHub Actions workflow.

![Set container image registry secrets](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-3.png)

2. Set container image registry variables
   - To add the repository variables, go to the GitHub repository and navigate to **Settings > Secrets and variables > Actions > Variables > New repository variable** to add repository variables.
   - **REGISTRY**, **REPO_NAME** and **IMAGE_NAME** variables combined together form the path of the image built. eg. `quay.io/pparab/multiarch`

![Set container image registry variables](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-4.png)

---

### Cross-Compilation Approach
####  Set GitHub Actions workflow
Download other resources from [here](https://github.com/ppc64le-cloud/multiarch/tree/main/cross-complilation).

Create this file in your GitHub repository under path `.github/workflows/build.yaml`
```
name: Build Multi-Arch Image via Cross-Compilation

on: [push, workflow_dispatch]

jobs:
  build:
    name: Build Multi-Arch image via Cross-Compilation
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v2
        with:
          path: 'cross-compilation'

      - name: Set up QEMU
        uses: docker/setup-qemu-action@v2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to container registry
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}
          registry: ${{ vars.REGISTRY }}

      - name: Build and Push Image
        uses: docker/build-push-action@v3
        with:
          context: cross-compilation
          tags: ${{ vars.REGISTRY }}/${{ vars.REPO_NAME }}/${{ vars.IMAGE_NAME }}:latest
          platforms: linux/amd64,linux/arm64,linux/ppc64le
          push: true
```
For more details about Github Actions, refer to [learn-github-actions](https://docs.github.com/en/actions/learn-github-actions)

#### Run GitHub actions workflow
The GitHub Actions workflow is configured to trigger a run on each push commit in repository or you can manually trigger it from **Actions > Build Multi-Arch Image > Run workflow > Select Branch > Run workflow**.

![Run GitHub actions workflow](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-25.png)

#### Check workflow logs

![Check workflow logs](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-26.png)

#### Check Image manifest in container image registry

![Check Image manifest in container image registry](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-1.png)
---
![Check Image manifest in container image registry](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-27.png)

---

### Native Approach
1. Ensure Docker is installed and running on Native machines.
2. Set Runner secrets for **Native Builds** Only
   - To add the repository secrets, go to the GitHub repository and navigate to **Settings > Secrets and variables > Actions > Secrets > New repository secret** to add repository secrets.
   - **RUNNER_PPC64LE_SSH_KEY**, **RUNNER_PPC64LE_SSH_HOST**, **RUNNER_ARM64_SSH_KEY** and **RUNNER_ARM64_SSH_HOST** secrets contain data for accessing your native machines from the GitHub Actions workflow using buildx builder capabilities.
   - **RUNNER_PPC64LE_SSH_KEY** and **RUNNER_ARM64_SSH_KEY** - Stores SSH Private Key data to access machines.
   - **RUNNER_PPC64LE_SSH_HOST** and **RUNNER_ARM64_SSH_HOST** - Stores Host IP/Name data to connect with machine.

![Set container image registry secrets](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-23.png)

####  Set GitHub Actions workflow
Download other resources from [here](https://github.com/ppc64le-cloud/multiarch/tree/main/native).

Create this file in your GitHub repository under path `.github/workflows/build.yaml`
```
name: Build Multi-Arch Image via Native

on: [push, workflow_dispatch]

jobs:
  build:
    name: Build Multi-Arch image via Native
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Install SSH key (ppc64le)
        uses: shimataro/ssh-key-action@v2
        with:
          key: ${{ secrets.RUNNER_PPC64LE_SSH_KEY }}
          name: id_rsa_ppc64le
          known_hosts: unnecessary
          config: |
            Host runner-ppc64le
              HostName ${{ secrets.RUNNER_PPC64LE_SSH_HOST }}
              User root
              IdentityFile ~/.ssh/id_rsa_ppc64le
              StrictHostKeyChecking no

      - name: Install SSH key (arm64)
        uses: shimataro/ssh-key-action@v2
        with:
          key: ${{ secrets.RUNNER_ARM64_SSH_KEY }}
          name: id_rsa_arm64
          known_hosts: unnecessary
          config: |
            Host runner-arm64
              HostName ${{ secrets.RUNNER_ARM64_SSH_HOST }}
              User root
              IdentityFile ~/.ssh/id_rsa_arm64
              StrictHostKeyChecking no

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
        with:
          version: v0.11.0
          platforms: linux/amd64
          append: |
            - endpoint: ssh://runner-ppc64le
              platforms: linux/ppc64le
            - endpoint: ssh://runner-arm64
              platforms: linux/arm64

      - name: Login to container registry
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}
          registry: ${{ vars.REGISTRY }}

      - name: Build and Push Image
        uses: docker/build-push-action@v4
        with:
          context: ./native/
          tags: ${{ vars.REGISTRY }}/${{ vars.REPO_NAME }}/${{ vars.IMAGE_NAME }}:latest
          platforms: linux/amd64,linux/arm64,linux/ppc64le
          push: true
```
For more details about Github Actions, refer to [learn-github-actions](https://docs.github.com/en/actions/learn-github-actions)

#### Run GitHub actions workflow
The GitHub Actions workflow is configured to trigger a run on each push commit in repository or you can manually trigger it from **Actions > Build Multi-Arch Image > Run workflow > Select Branch > Run workflow**.

![Run GitHub actions workflow](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-21.png)

#### Check workflow logs

![Check workflow logs](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-22.png)

#### Check Image manifest in container image registry

![Check Image manifest in container image registry](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-1.png)
---
![Check Image manifest in container image registry](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-27.png)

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