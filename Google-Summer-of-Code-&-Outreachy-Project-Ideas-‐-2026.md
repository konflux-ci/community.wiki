# Google Summer of Code & Outreachy Project Ideas - 2026

Below you will find a list of proposed projects. Each idea includes essential information to help you understand the scope, required skills, and who to contact for more details.

## Important Notes for Applicants

* **Project Scope:** Some projects might be adaptable in scope to fit _GSoC_'s 175-hour or 350-hour options, or _Outreachy_'s 40-hour/week commitment. Discuss this with your mentor.
* **Skill Requirements:** While specific programming languages and technologies are listed, enthusiasm and a willingness to learn are often just as important. Don't be discouraged if you don't know every single technology listed.
* **Community Engagement:** We highly recommend engaging with our community before applying. This could involve contributing to our repositories, participating in discussions, or attending our meetings (if any).

---

## Project ideas table

* [Reproducible Builds](#reproducible-builds)
* [zstd:chunked compression](#zstd-chunked-compression)

---

## Reproducible Builds
* **Assessment level**: intermediate
* **Programming Languages:** Go, Bash
* **Technologies:** Docker, Tekton, Buildah
* **Mentors:**
    * Ralph Bean <rbean@redhat.com>

### Description

The goal of this project is to demonstrate bit-wise reproducible builds in Konflux.

Konflux is all about supply chain security, and [reproducible builds](https://reproducible-builds.org/) are a great property to have if you want to be able to verify that the build system hasn't been tampered with. For the purposes of this project, a build is "bit-wise reproducible" if you can build it twice and get a binary output with the same sha256 digest.

**Expectations:**
* Familiarize yourself with the [buildah task](https://github.com/konflux-ci/build-definitions/tree/main/task/buildah-oci-ta) used in the konflux container build pipeline, and what other tasks are used to populate its parameters. Notice how if you build a container from the same commit twice, you get a container image with a different digest each time. Not reproducible!
* Research methods used by other systems and other communities to improve the degree of their support for reproducible builds. Example: [fixing the timestamp of the build to the timestamp of the commit](https://github.com/konflux-ci/build-definitions/issues/1268).
* Propose a series of example experiments to demonstrate that different kinds of containerfiles are or are not reproducible.
* Propose a series of patches or improvements to the konflux build pipeline tasks to increase the number of your example experiments that successfully produce reproducible builds.
---

## zstd:chunked compression
* **Assessment level**: intermediate
* **Programming Languages:** Go, Bash
* **Technologies:** Docker, Tekton, Buildah
* **Mentors:**
    * Ralph Bean <rbean@redhat.com>

### Description

The goal of this project is to demonstrate building and releasing containers through Konflux with zstd:chunked compression.

Container images are normally stored and distributed with gzip compression. zstd:chunked is a more modern alternative that offers a number of performance improvements.

**Expectations:**
* Research other communities and tools that offer zstd:chunked compression.
* Research prior discussions about adopting zstd:chunked compression [in Konflux](https://github.com/konflux-ci/build-definitions/issues/1264) and [in Fedora](https://fedoraproject.org/wiki/Changes/zstd:chunked).
* Modify the build tasks in Konflux ecosystem to support producing images with zstd:chunked compression.
* Build out integration and e2e test cases that prove that images distributed with zstd:chunked compression can be successfully handled by the konflux release pipelines.
* Find and fix scenarios in the release pipelines where zstd:chunked compression is problematic.

**Return to [Home Page](Home)**
