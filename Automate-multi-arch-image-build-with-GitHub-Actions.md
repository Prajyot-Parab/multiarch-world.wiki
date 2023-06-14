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