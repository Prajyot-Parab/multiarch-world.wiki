## Native Build Pipeline

Multiarch native build refers to the process of building software or container images directly on a specific target architecture without relying on emulation or cross-compilation. In this approach, the build process takes place on the target architecture itself, utilizing the native tools and resources available on that platform. This method enables developers to build optimized binaries or images for a specific architecture, taking advantage of its native capabilities and performance characteristics. It ensures that the resulting artifacts are tailored to the target architecture, providing the best possible execution efficiency.

![native](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-native-bp.png)

In this flow diagram, the build process starts with building images on specific target architectures such as `amd64`, `arm64`, and `ppc64le`. Each image is then pushed to a container image registry with a unique tag corresponding to the target architecture. Once the individual images are successfully built and pushed, a fat manifest is created. The manifest serves as a higher-level reference that associates the different target architecture images together. The fat manifest is then pushed to the container image registry, making it accessible to users who can now easily pull the multi-architecture image using a single tag.

## Emulation Build Pipeline

Multiarch emulation builds involve using emulation software or virtualization techniques to create a build environment that mimics the target architecture. The emulation software allows developers to run and build software as if they were on the target architecture, even though they are working on a different architecture. In a multiarch emulation build, developers set up an emulation environment on their development machine or build server that supports the target architecture they want to build for. The emulation software provides the necessary tools, libraries, and system configurations to simulate the target architecture's behavior.

![emulation](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-emulation-bp.png)

In this flow diagram, the entire build process runs on the native `amd64` architecture. Each target architecture image is then built using the QEMU emulator to mimic the respective target architecture. These architecture-specific images are combined together into a single multiarch image. After the multiarch image is built, it is pushed to the container image registry. This makes the multi-architecture image easily accessible to users, who can now pull the image using a single tag. The multiarch image contains all the necessary components to support different target architectures, thanks to the emulation build pipeline.

## Cross Compilation Build Pipeline

![cross compilation](https://github.com/ppc64le-cloud/multiarch/blob/main/assets/src-cc-bp.png)

In this flow diagram, the build process involves cross-compilation for multiple target architectures. The initial build environment runs on the native amd64 architecture. The individual images are built in two stages: the build stage and the runtime stage.
  - During the build stage, the code is compiled and built on the native amd64 architecture. This stage covers all the common instruction layers across the multiple images, ensuring a consistent foundation.
  - In the runtime stage, the build artifacts from the previous stage are used to create target architecture-specific images. This stage utilizes the QEMU emulator capabilities to simulate the target architecture's instruction set and runtime environment. By leveraging the QEMU emulator, the images can include target-specific instruction layers necessary for running on the respective architectures.

The resulting images from the runtime stage are architecture-specific and can be executed on their respective target architectures. The final step involves pushing the multiarch image to the container image registry. This enables users to conveniently pull the multi-architecture image using a single tag, regardless of their specific target architecture.