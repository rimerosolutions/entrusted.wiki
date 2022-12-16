Few ongoing research activities with no particular timelines, unless some of the topics contribute to a release.

# Container Security Platform

- Rationale
  - Increased security for the Live CD ISO image
- Options considered
  - [gVisor](https://gvisor.dev/)
- Current Assessments
  - This is **EXTREMELY** slow
    - By "extremely", we mean at least 5 times slower on let's say PDF documents with 100+ pages
    - This would be only valuable to very specific individuals, preferrably with very fast machines too
    - This was never tested with custom `seccomp` profiles, and that might even be "way slower"...
  - With Podman, it requires [disabling cgroups with a flag](https://github.com/google/gvisor/issues/311)
- Current Decision: Casually monitor gVisor development, not a priority at this time

# Using GitHub actions for CI/CD

Since the early days of `Entrusted` the CI/CD pipeline has been hosted on local infrastructure (Ubuntu virtual machine).
* Lack of familiarity with GitHub actions
* Outdated experience with other Open Source managed options for CI/CD (Travis CI, Circle CI, etc.)
* Desire not to spend too much time figuring out the constraints of a given platform

## CI/CD jobs

* Container image: The "sandbox" container image for both `amd64` and `arm64`.
* Main Binaries: CLI and Desktop and Web interfaces, remote Web interface client (CLI application). This is for both `amd64` and `arm64` except for Windows which is `amd64-only` (cross-compilation options...).
* Live CDs: This is for both `amd64` and `arm64`

## Current challenges
Most aspects have been figured out so far, except for the Live CD creation which is still work in progress (`amd64` and `arm64` ISO images).
- Existing shell scripts require some rethinking for parameterization
- There are couple of permission denied errors: Need to account for Github actions runner characteristics (current user, current filesystem permissions, etc.)

## Potential annoyances going forward

If GitHub deprecates support for dated operating systems versions (i.e. Mac OS) is could have immediate impacts on OS version compatibility. As of now it's easier to use Github existing Mac OS runners in place of build containers (faster builds, other technical challenges while cross-compiling on Github actions...)







