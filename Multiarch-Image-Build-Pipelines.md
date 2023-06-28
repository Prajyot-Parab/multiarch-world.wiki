# Index
- Sample Project with all the resources referenced in this tutorial
  - [Multiarch Sample Project](https://github.com/ppc64le-cloud/multiarch.git)
- [Different types of Build Pipelines](https://github.com/Prajyot-Parab/multiarch-world/wiki/Different-types-of-Build-Pipelines)
  - [Native Build Pipeline](https://github.com/Prajyot-Parab/multiarch-world/wiki/Different-types-of-Build-Pipelines#native-build-pipeline)
  - [Emulation Build Pipeline](https://github.com/Prajyot-Parab/multiarch-world/wiki/Different-types-of-Build-Pipelines#emulation-build-pipeline)
  - [Cross Compilation Build Pipeline](https://github.com/Prajyot-Parab/multiarch-world/wiki/Different-types-of-Build-Pipelines#cross-compilation-build-pipeline)
- [Traditional way of building multiarch image](https://github.com/Prajyot-Parab/multiarch-world/wiki/Traditional-way-of-building-multiarch-image)
- [Building multiarch image with buildx](https://github.com/Prajyot-Parab/multiarch-world/wiki/Building-multiarch-image-with-buildx)
  - Different methods of building with buildx
    - [Using the QEMU emulation support in the kernel](https://github.com/Prajyot-Parab/multiarch-world/wiki/Using-the-QEMU-emulation-support-in-the-kernel)
    - [Using a stage in Dockerfile to cross-compile to different architectures](https://github.com/Prajyot-Parab/multiarch-world/wiki/Using-a-stage-in-Dockerfile-to-cross-compile-to-different-architectures)
- Automate the multiarch image builds
  - [Automate multiarch image build with GitHub Actions](https://github.com/Prajyot-Parab/multiarch-world/wiki/Automate-multiarch-image-build-with-GitHub-Actions)
    - [Cross-Compilation Build Workflow](https://github.com/Prajyot-Parab/multiarch-world/wiki/Automate-multiarch-image-build-with-GitHub-Actions#cross-compilation-approach)
    - [Native Build Workflow](https://github.com/Prajyot-Parab/multiarch-world/wiki/Automate-multiarch-image-build-with-GitHub-Actions#native-approach)
  - [Automate multiarch image build with Travis CI](https://github.com/Prajyot-Parab/multiarch-world/wiki/Automate-multiarch-image-build-with-Travis-CI)
    - [Cross-Compilation Build Workflow](https://github.com/Prajyot-Parab/multiarch-world/wiki/Automate-multiarch-image-build-with-Travis-CI#cross-compilation-approach)
    - [Native Build Workflow](https://github.com/Prajyot-Parab/multiarch-world/wiki/Automate-multiarch-image-build-with-Travis-CI#native-approach)


# References
- https://www.docker.com/blog/faster-multi-platform-builds-dockerfile-cross-compilation-guide/
- https://www.docker.com/blog/how-to-rapidly-build-multi-architecture-images-with-buildx/
- https://community.ibm.com/community/user/powerdeveloper/blogs/siddhesh-ghadi/2023/02/08/build-multi-arch-images-on-github-actions-with-bui